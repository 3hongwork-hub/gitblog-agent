---
layout: post
title: "Next.js 15 Server Actions와 Vercel AI SDK 4.0을 활용한 Generative UI 기반 실시간 스트리밍 대시보드 구축"
date: 2026-11-29 09:00:00 +0900
categories: [AI, Fullstack]
tags: [Next.js, VercelAISDK, GenerativeUI, React, TypeScript]
---

현대 웹 애플리케이션 개발 패러다임은 단순한 텍스트 기반의 챗봇 인터페이스를 넘어, 사용자의 의도와 데이터 구조에 맞춰 컴포넌트가 동적으로 렌더링되는 **Generative UI(생성형 사용자 인터페이스)** 시대로 진입했습니다. 과거에는 LLM이 반환하는 JSON 페이로드를 프론트엔드에서 일일이 파싱하여 정적 컴포넌트와 매핑해야 했지만, 이제는 Vercel AI SDK 4.0과 React Server Components(RSC), 그리고 Next.js 15 Server Actions의 강력한 스트리밍 생태계를 결합하여 UI 컴포넌트 자체를 서버에서 클라이언트 실시간으로 스트리밍할 수 있습니다.

이번 포스트에서는 Next.js 15의 최신 서버 액션 아키텍처와 Vercel AI SDK의 `createStreamableUI`를 활용하여, 엔터프라이즈 데이터 분석 대시보드에서 실시간으로 차트와 위젯을 생성하고 렌더링하는 프로덕션급 Generative UI 파이프라인의 실전 구현 방법을 상세히 살펴보겠습니다.

---

### 1. Next.js 15와 Vercel AI SDK 4.0 아키텍처 이해

Vercel AI SDK 4.0은 단순히 텍스트 토큰을 스트리밍하는 것을 넘어, 서버 측에서 정의된 React 컴포넌트를 스트리밍 가능한 페이로드로 직렬화하여 클라이언트에 전달하는 혁신적인 구조를 제공합니다. 이를 지탱하는 핵심 기술은 다음과 같습니다.

* **React Server Components (RSC) 스트리밍:** 서버에서 실행되는 컴포넌트의 결과물을 청크(Chunk) 단위로 나누어 클라이언트에 점진적으로(Progressive) 전달합니다.
* **Tool Calling과 Generative UI의 융합:** LLM이 사용자의 프롬프트를 분석하여 적절한 툴(Tool)을 호출할 때, 백엔드 함수가 단순히 데이터만 리턴하는 것이 아니라 해당 데이터를 시각화할 React 컴포넌트를 리턴하도록 설계합니다.
* **Next.js 15 Server Actions:** 클라이언트와 서버 간의 안전하고 타입이 보장되는 RPC(Remote Procedure Call) 통신을 제공하여, API 라우트를 별도로 구축하지 않고도 스트리밍 세션을 초기화할 수 있습니다.

이 아키텍처를 통해 네트워크 대기 시간을 최소화하고, 사용자는 LLM의 응답과 동시에 실시간으로 렌더링되는 풍부한 인터랙티브 대시보드 위젯을 경험할 수 있습니다.

---

### 2. 백엔드 서버 액션 및 스트리밍 위젯 파이프라인 구현

먼저 Next.js 15의 Server Action 환경에서 Vercel AI SDK를 사용하여 사용자의 자연어 요청을 분석하고, 그에 맞는 동적 UI 컴포넌트를 스트리밍하는 백엔드 로직을 작성합니다.

```typescript
// app/actions.ts
'use server';

import { createStreamableUI } from 'ai/rsc';
import { openai } from '@ai-sdk/openai';
import { streamText } from 'ai';
import { ReactNode } from 'react';
import { SalesChartWidget } from '@/components/SalesChartWidget';
import { MetricCardWidget } from '@/components/MetricCardWidget';

export interface Message {
  role: 'user' | 'assistant';
  content: string;
  display?: ReactNode;
}

export async function submitUserMessage(prompt: string, history: Message[]) {
  // 클라이언트로 실시간 스트리밍될 UI 컨테이너 생성
  const uiStream = createStreamableUI();

  // 비동기 백그라운드에서 LLM 스트리밍 및 툴 매핑 실행
  (async () => {
    try {
      const result = await streamText({
        model: openai('gpt-4o'),
        system: `당신은 엔터프라이즈 비즈니스 분석 AI 에이전트입니다. 
사용자의 데이터 분석 요청에 따라 적절한 위젯(매출 차트 또는 핵심 지표 카드)을 선택하여 렌더링하세요.`,
        messages: [...history, { role: 'user', content: prompt }],
        tools: {
          renderSalesChart: {
            description: '분기별 또는 월별 매출 데이터를 막대 차트나 선 그래프 형태로 시각화합니다.',
            parameters: {
              type: 'object',
              properties: {
                period: { type: 'string', description: '분석 기간 (예: Q1, Q2, Yearly)' },
                metrics: { 
                  type: 'array', 
                  items: { type: 'number' },
                  description: '매출 데이터 수치 배열' 
                },
              },
              required: ['period', 'metrics'],
            },
            execute: async ({ period, metrics }) => {
              // 1. 임시 UI 상태로 로딩 표시
              uiStream.update(
                <div className="p-4 border rounded-xl bg-gray-50 animate-pulse text-sm text-gray-500">
                  [{period}] 매출 분석 차트를 생성하고 있습니다...
                </div>
              );

              // 2. 실제 비즈니스 로직 및 데이터 가공 시뮬레이션
              await new Promise((resolve) => setTimeout(resolve, 1000));

              // 3. 최종 완성된 React Server Component로 UI 스트림 교체
              uiStream.done(
                <SalesChartWidget period={period} data={metrics} />
              );

              return { status: 'success', period };
            },
          },
          renderMetricCard: {
            description: '핵심 성과 지표(KPI)를 단일 카드 형태로 강조하여 보여줍니다.',
            parameters: {
              type: 'object',
              properties: {
                title: { type: 'string', description: '지표 이름 (예: 전환율, 월간 활성 사용자)' },
                value: { type: 'string', description: '지표 값 (예: 14.2%, 120,400명)' },
                trend: { type: 'string', description: '증감 추세 (예: +12% YoY)' },
              },
              required: ['title', 'value', 'trend'],
            },
            execute: async ({ title, value, trend }) => {
              uiStream.done(
                <MetricCardWidget title={title} value={value} trend={trend} />
              );
              return { status: 'success', title };
            },
          },
        },
      });

      // 텍스트 응답 스트리밍 처리 완료 대기
      for await (const text of result.textStream) {
        // 텍스트와 UI가 공존하는 하이브리드 스트림 처리 가능
      }
    } catch (error) {
      console.error('Generative UI Streaming Error:', error);
      uiStream.error(new Error('UI 생성 중 오류가 발생했습니다.'));
    }
  })();

  return {
    id: Date.now().toString(),
    display: uiStream.value,
  };
}
```

---

### 3. 클라이언트 컴포넌트 및 인터랙티브 대시보드 연동

백엔드에서 스트리밍되는 UI 객체들을 받아 실시간으로 렌더링하고, 사용자와의 대화형 입력 상태를 관리하는 Next.js 15 클라이언트 컴포넌트를 구현합니다.

```tsx
// app/dashboard/page.tsx
'use client';

import { useState, useTransition, ReactNode } from 'react';
import { submitUserMessage, Message } from '@/app/actions';
import { readStreamableValue } from 'ai/rsc';

export default function GenerativeDashboard() {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const [isPending, startTransition] = useTransition();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!input.trim() || isPending) return;

    const userMessage = input;
    setInput('');

    // 낙관적 업데이트를 통한 사용자 메시지 선반영
    setMessages((current) => [
      ...current,
      { role: 'user', content: userMessage },
    ]);

    startTransition(async () => {
      try {
        const responseMessage = await submitUserMessage(userMessage, messages);
        setMessages((current) => [
          ...current,
          { role: 'assistant', content: userMessage, display: responseMessage.display },
        ]);
      } catch (err) {
        console.error('Failed to submit message:', err);
      }
    });
  };

  return (
    <div className="flex flex-col h-screen max-w-5xl mx-auto p-6 bg-white shadow-sm">
      <header className="mb-6 border-b pb-4">
        <h1 className="text-2xl font-bold tracking-tight text-gray-900">
          엔터프라이즈 Generative UI 대시보드
        </h1>
        <p className="text-sm text-gray-500">
          Vercel AI SDK 4.0과 Next.js 15 기반 실시간 위젯 생성 시스템
        </p>
      </header>

      {/* 대화 및 동적 위젯 피드 영역 */}
      <div className="flex-1 overflow-y-auto space-y-6 pr-4 mb-4">
        {messages.map((m, index) => (
          <div
            key={index}
            className={`flex flex-col ${
              m.role === 'user' ? 'items-end' : 'items-start'
            }`}
          >
            <div
              className={`max-w-xl rounded-2xl px-4 py-3 text-sm ${
                m.role === 'user'
                  ? 'bg-blue-600 text-white rounded-br-none'
                  : 'bg-gray-100 text-gray-900 w-full rounded-bl-none shadow-sm'
              }`}
            >
              {m.role === 'user' ? (
                <p>{m.content}</p>
              ) : (
                <div>
                  <div className="font-semibold text-xs text-gray-500 mb-2">AI 분석 리포트</div>
                  {m.display}
                </div>
              )}
            </div>
          </div>
        ))}
        {isPending && (
          <div className="flex items-center space-x-2 text-sm text-gray-400 italic">
            <span className="animate-spin">⏳</span> AI가 대시보드 위젯을 구성하고 있습니다...
          </div>
        )}
      </div>

      {/* 프롬프트 입력 폼 */}
      <form onSubmit={handleSubmit} className="flex gap-2 border-t pt-4">
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="예: 'Q3 매출 분석 차트 보여줘' 또는 '이번 달 전환율 KPI 카드 생성해줘'"
          className="flex-1 px-4 py-3 border rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 text-sm"
        />
        <button
          type="submit"
          disabled={isPending}
          className="px-6 py-3 bg-blue-600 text-white font-medium rounded-xl hover:bg-blue-700 disabled:opacity-50 transition-colors text-sm"
        >
          요청하기
        </button>
      </form>
    </div>
  );
}
```

---

### 결론

오늘 살펴본 Next.js 15 Server Actions와 Vercel AI SDK 4.0을 결합한 Generative UI 아키텍처는, 기존 정적 대시보드의 한계를 극복하고 사용자의 자연어 명령에 즉각 반응하여 맞춤형 컴포넌트를 조립해내는 강력한 프로덕션 솔루션입니다. 

툴 호출(Tool Calling) 결과가 단순히 백엔드 데이터에 머무르지 않고 컴포넌트 스트리밍을 통해 사용자 화면에 살아있는 인터랙티브 위젯으로 직결됨으로써, AI 애플리케이션의 사용자 경험(UX)은 극대화됩니다. 향후 이 파이프라인에 사용자 인증 권한 모델과 실시간 데이터베이스(CDC) 이벤트를 결합한다면, 완벽히 자율 진화하는 차세대 엔터프라이즈 AI 워크스페이스를 구축할 수 있을 것입니다.