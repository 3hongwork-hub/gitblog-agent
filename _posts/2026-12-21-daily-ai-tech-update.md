---
layout: post
title: "Next.js 15와 Vercel AI SDK Core 기반의 Generative UI 구현 전략: 단순 텍스트 응답을 넘어선 인터랙티브 사용자 경험 구축"
date: 2026-12-21 09:00:00 +0900
categories: [AI, Frontend]
tags: [GenerativeUI, Nextjs15, VercelAISDK, ServerComponents, AI-UX]
---

AI 에이전트 기술이 성숙해짐에 따라, 이제 사용자들은 단순히 텍스트로 된 답변을 읽는 것에 만족하지 않습니다. 2026년 현재, 프론트엔드 엔지니어링의 핵심 화두는 LLM의 추론 결과에 따라 실시간으로 변화하는 인터페이스, 즉 **Generative UI(생성형 UI)**입니다. 이는 모델이 단순히 Markdown 텍스트를 스트리밍하는 것이 아니라, 사용자의 의도에 가장 적합한 리액트 컴포넌트를 동적으로 선택하고 실행 가능한 상태로 렌더링하는 것을 의미합니다.

오늘 포스트에서는 Next.js 15의 안정화된 Server Actions와 Vercel AI SDK Core를 활용하여, 단순한 챗봇을 넘어선 고도의 인터랙티브 AI 애플리케이션을 구축하는 아키텍처와 실전 전략을 심도 있게 다뤄보겠습니다.

### 1. Generative UI의 패러다임: 텍스트 스트리밍에서 컴포넌트 스트리밍으로

과거의 AI 인터페이스는 모델이 생성한 텍스트를 수동적으로 보여주는 방식에 그쳤습니다. 하지만 Generative UI는 LLM을 단순한 '응답기'가 아닌 'UI 오케스트레이터'로 활용합니다. 예를 들어 사용자가 "지난달 내 소비 패턴을 분석해줘"라고 요청하면, AI는 텍스트로 설명하는 대신 즉시 지출 내역을 시각화한 차트 컴포넌트와 상세 내역을 수정할 수 있는 데이터 그리드를 화면에 띄웁니다.

이러한 패러다임 전환의 핵심은 **Tool Calling(도구 호출)**과 **Server Components**의 결합입니다. 모델은 자신의 답변 중간에 특정 도구를 실행해야 함을 인지하고, 서버는 해당 도구의 실행 결과(데이터)를 바탕으로 미리 정의된 UI 컴포넌트를 렌더링하여 클라이언트로 스트리밍합니다. 사용자 입장에서는 마치 애플리케이션이 실시간으로 자신만을 위한 전용 대시보드를 구성해주는 듯한 경험을 하게 됩니다.

### 2. Next.js 15 Server Actions와 AI SDK를 활용한 에이전틱 UI 아키텍처

Next.js 15 환경에서 Generative UI를 구현할 때 가장 강력한 조합은 Vercel AI SDK의 `streamUI` 라이브러리를 활용하는 것입니다. 이 방식은 클라이언트 측에서 복잡한 상태 관리를 직접 할 필요 없이, 서버에서 UI 상태를 결정하고 이를 스트림 형태로 전달합니다.

아키텍처의 흐름은 다음과 같습니다:
1. **사용자 입력**: 클라이언트가 Server Action을 통해 사용자의 메시지를 서버로 전송합니다.
2. **모델 추론 및 도구 선택**: LLM(예: GPT-4o, Claude 3.5 Sonnet)이 입력을 분석하고 필요한 `tools`를 식별합니다.
3. **컴포넌트 렌더링**: 서버에서 해당 도구에 매핑된 React Server Component를 실행합니다. 이때 필요한 데이터 페칭(Data Fetching)도 서버에서 병렬로 이루어집니다.
4. **결과 스트리밍**: 텍스트 답변과 함께 렌더링된 컴포넌트의 바이너리 스트림이 클라이언트로 전달되어 즉시 화면에 나타납니다.

이 과정에서 Next.js 15의 **Partial Prerendering(PPR)**과 **Streaming** 기술은 첫 번째 바이트까지의 시간(TTFB)을 최소화하며, 사용자가 UI의 로딩을 기다리는 지루함을 획기적으로 줄여줍니다.

### 3. 실전 구현: 동적 주식 대시보드와 상호작용 도구 연동

아래 코드는 사용자의 질문에 따라 실시간 주가 차트와 거래 주문 폼을 Generative UI로 렌더링하는 Server Action의 핵심 로직입니다.

```tsx
// app/actions/ai-engine.tsx
'use server';

import { createAI, getMutableAIState, streamUI } from 'ai/rsc';
import { openai } from '@ai-sdk/openai';
import { ReactNode } from 'react';
import { z } from 'zod';
import { StockChart } from '@/components/finance/stock-chart';
import { OrderPanel } from '@/components/finance/order-panel';

export async function submitUserMessage(content: string) {
  const aiState = getMutableAIState<typeof AI>();

  // 사용자 메시지를 상태에 추가
  aiState.update([
    ...aiState.get(),
    { role: 'user', content }
  ]);

  const ui = await streamUI({
    model: openai('gpt-4o-2024-08-06'),
    initial: <p>분석 중입니다...</p>,
    suggestions: ['삼성전자 주가 보여줘', '현재 포트폴리오 요약해줘'],
    system: `당신은 전문 금융 비서입니다. 사용자의 요청에 따라 적절한 차트나 주문 도구를 제공하세요.`,
    messages: aiState.get(),
    tools: {
      showStockPrice: {
        description: '특정 종목의 현재 주가와 차트를 보여줍니다.',
        parameters: z.object({
          symbol: z.string().describe('주식 티커 심볼'),
          companyName: z.string().describe('회사명'),
        }),
        // 핵심: 텍스트가 아닌 리액트 컴포넌트를 반환
        generate: async function* ({ symbol, companyName }) {
          yield <p>{companyName}의 실시간 데이터를 가져오는 중...</p>;
          
          // API를 통한 데이터 페칭 시뮬레이션
          const priceData = await getStockHistory(symbol); 
          
          return (
            <div className="border rounded-lg p-4 bg-slate-50">
              <h3 className="text-lg font-bold">{companyName} ({symbol})</h3>
              <StockChart data={priceData} />
              <p className="mt-2 text-sm text-gray-500">데이터 제공: Realtime Finance API</p>
            </div>
          );
        },
      },
      buyStock: {
        description: '주식 매수 주문 폼을 띄웁니다.',
        parameters: z.object({
          symbol: z.string(),
          currentPrice: z.number(),
        }),
        generate: async function* ({ symbol, currentPrice }) {
          return <OrderPanel symbol={symbol} price={currentPrice} type="BUY" />;
        }
      }
    }
  });

  return {
    id: Date.now(),
    display: ui.value, // 스트리밍되는 UI 컴포넌트
  };
}

export const AI = createAI({
  actions: { submitUserMessage },
  initialAIState: [],
  initialUIState: [],
});
```

위 코드에서 `generate` 함수는 제너레이터(`yield`)를 사용하여 로딩 상태를 먼저 보여준 뒤, 데이터 준비가 완료되면 최종 컴포넌트를 반환합니다. 이를 통해 사용자는 AI가 "생각하고 움직이는" 과정을 시각적으로 체감할 수 있습니다.

### 4. 상태 관리와 하이브리드 UI 최적화: UX의 완성

Generative UI를 설계할 때 가장 주의해야 할 점은 **'일회성 UI'의 함정**에 빠지지 않는 것입니다. AI가 생성한 컴포넌트 내에서의 사용자 상호작용(예: 매수 버튼 클릭, 차트 기간 변경)이 다시 모델의 상태에 반영되어야 진정한 에이전틱 워크플로우가 완성됩니다.

1. **AI State와 UI State의 동기화**: `ai/rsc`의 `getMutableAIState`를 사용하면 서버 측 상태를 안전하게 관리할 수 있습니다. 사용자가 생성된 UI에서 특정 액션을 취하면, 해당 결과가 다시 `aiState`에 기록되어 다음 대화의 문맥(Context)으로 활용됩니다.
2. **Fallback UI 및 에러 핸들링**: 모델이 엉뚱한 도구를 호출하거나 API 응답이 실패할 경우를 대비하여 `ErrorBoundary`와 결합된 견고한 Fallback 컴포넌트를 설계해야 합니다.
3. **Hydration 전략**: 서버에서 렌더링된 Generative UI가 클라이언트에서 즉시 인터랙티브해질 수 있도록, 컴포넌트 내부에 필요한 최소한의 클라이언트 로직(`'use client'`)을 신중하게 배치해야 합니다.

### 결론: 인터페이스가 곧 지능인 시대

Generative UI는 단순히 예쁜 화면을 만드는 기술이 아닙니다. 이는 복잡한 데이터를 사용자가 이해하기 쉬운 형태로 즉석에서 가공하고, 다음 단계의 행동을 제안하는 **'지능형 인터페이스'**의 구현입니다. Next.js 15와 Vercel AI SDK는 이러한 복잡한 인프라를 추상화하여 엔지니어가 비즈니스 로직과 사용자 경험에만 집중할 수 있게 돕습니다.

이제 단순한 텍스트 기반 답변을 넘어, 사용자의 상황을 이해하고 최적의 도구를 실시간으로 조립해내는 Generative UI로 AI 애플리케이션의 수준을 한 단계 높여보시기 바랍니다. 프론트엔드의 미래는 고정된 레이아웃이 아니라, AI에 의해 매 순간 새롭게 정의되는 유연한 캔버스에 있습니다.