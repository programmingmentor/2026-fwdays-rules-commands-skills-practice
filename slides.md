---
theme: default
title: "Agentic IDE: Еволюція Розробки 2026"
info: "Глибоке занурення в автономні ШІ-агенти та MCP"
layout: cover
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: slide-left
mdc: true
---

<div class="grid grid-cols-2 gap-4 items-center h-full">
  <div class="text-left">
    <h1 class="!text-6xl font-black text-gradient bg-gradient-to-r from-blue-400 to-emerald-400">Agentic IDE</h1>
    <h2 class="opacity-80 text-2xl">Від підказок до автономного виконання</h2>
    <div class="pt-8 text-blue-300 font-bold border-t border-white/10 mt-6 text-lg">
      2026: Ера ШІ-напарників та MCP
    </div>
  </div>
  <div class="flex justify-center">
    <img src="https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&q=80&w=400" class="rounded-3xl shadow-2xl border border-white/20 rotate-3 hover:rotate-0 transition-all duration-700" />
  </div>
</div>

<div class="abs-br m-6 flex gap-2">
  <button @click="$slidev.nav.next" class="px-6 py-3 bg-blue-600 hover:bg-blue-500 rounded-full text-white font-bold shadow-lg transition-all active:scale-95">
    Розпочати 🚀
  </button>
</div>

---
layout: default
---

# 📋 План занурення

<div class="grid grid-cols-2 gap-8 pt-6">
<div class="space-y-4">

- **01. Еволюція**: Від Copilot до Agent 🚀
- **02. Анатомія**: Код, Термінал та Веб �
- **03. Контекст**: Як працює RAG & Memory 🧠
- **04. MCP**: Універсальна екосистема 🔌

</div>
<div class="space-y-4 border-l border-white/10 pl-8">

- **05. Workflow**: Життєвий цикл задачі 🔄
- **06. Правила гри**: Безпека та HITL ⚖️
- **07. Анти-патерни**: Чого уникати ⚠️
- **08. Майбутнє**: Augmented Engineering 🔮

</div>
</div>

---
layout: section
---

# 01. Еволюція AI Coding 🧬

---
layout: default
---

# 🚀 Від підказки до Дії

<div class="grid grid-cols-3 gap-4 pt-6 text-sm">

<div class="v-click bg-gray-800/50 p-4 rounded-xl border border-white/10 text-center">
  <div class="text-2xl mb-2 text-blue-400 font-bold">Auto-complete</div>
  <div class="text-[12px] opacity-80 italic">"Що я маю надрукувати далі?"</div>
  <div class="mt-2 font-bold">IntelliSense / LSP</div>
</div>

<div class="v-click bg-blue-900/30 p-4 rounded-xl border border-blue-400/30 text-center scale-105 shadow-xl">
  <div class="text-2xl mb-2 text-blue-300 font-bold">Copilot</div>
  <div class="text-[12px] opacity-80 italic">"Ось цілий блок коду для тебе."</div>
  <div class="mt-2 font-bold text-blue-200 underline">Static Suggestions</div>
</div>

<div class="v-click bg-emerald-900/30 p-4 rounded-xl border border-emerald-400/30 text-center">
  <div class="text-2xl mb-2 text-emerald-400 font-bold">Agent</div>
  <div class="text-[12px] opacity-80 italic">"Я все зроблю сам."</div>
  <div class="mt-2 font-bold text-emerald-200">Autonomous Execution</div>
</div>

</div>

<div class="mt-8 text-center text-lg font-medium text-gray-400 v-after">
  <i>Агент не просто радить — він <b>виконує</b> задачі в терміналі.</i>
</div>

---
layout: section
---

# 02. Анатомія Агента �

---
layout: default
---

# 🛠️ Інструменти (Tools)

<div class="grid grid-cols-2 gap-10 items-center">
<div class="space-y-4">

Агент має доступ до повного оточення розробника:

- **Filesystem**: Читання та запис будь-яких файлів проекту.
- **Terminal**: Запуск білдів, тестів та докера.
- **Web Search**: Пошук документації та вирішення помилок.
- **Debugger**: Аналіз стану виконання та логів.

</div>
<div class="relative">
  <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&q=80&w=500" class="rounded-2xl shadow-2xl border border-white/10" />
  <div class="absolute -bottom-4 -left-4 bg-gray-900 p-4 rounded-xl border border-blue-500 shadow-xl text-sm font-mono text-blue-400">
    $ agent install "auth" --with-tests
  </div>
</div>
</div>

---
layout: section
---

# 03. Контекст та RAG 🧠

---
layout: default
---

# 🧠 Як "думає" Агент?

<div class="grid grid-cols-2 gap-10">
<div class="space-y-4">

### Retrieval-Augmented Generation (RAG)
Агент індексує весь ваш проект:
- Створює **векторну базу** ваших файлів.
- Знаходить **релевантний код** за лічені мілісекунди.
- Бачить зв'язки між модулями, про які ви могли забути.

> Контекст — це паливо для ШІ. Чим краще описана структура, тим менше "галюцинацій".

</div>
<div class="bg-gray-800/50 p-6 rounded-2xl border border-white/10 flex flex-col justify-center">
  <div class="font-bold text-blue-400 mb-2">🔍 Semantic Search</div>
  <div class="text-sm opacity-80 italic mb-4">"Find where the payment logic is handled"</div>
  <div class="space-y-2">
    <div class="h-2 bg-blue-500/50 rounded w-full"></div>
    <div class="h-2 bg-blue-500/30 rounded w-5/6"></div>
    <div class="h-2 bg-blue-500/10 rounded w-4/6"></div>
  </div>
</div>
</div>

---
layout: section
---

# 04. MCP: Model Context Protocol 🔌

---
layout: default
---

# 🔌 Універсальний конектор

<div class="grid grid-cols-2 gap-8 items-center text-sm">
<div class="space-y-2">

**Model Context Protocol** — стандарт від Anthropic (2024) для підключення ШІ до будь-яких джерел даних.

- 🧩 **No Custom Code**: Один сервер для всіх агентів.
- 👋 **Universal Interface**: Slack, GitHub, Drive, SQL.
- 🛠️ **On-demand Tools**: ШІ сам вибирає потрібний софт.
- 🤝 **Ecosystem**: OpenAI, Google, Microsoft, Anthropic.

</div>
<div class="bg-gray-800/80 p-6 rounded-xl border border-white/20 font-mono text-xs text-emerald-400">
  <div class="opacity-50 mb-2 border-b border-white/10 pb-2">// MCP Server Profile</div>
  {<br/>
  &nbsp;&nbsp;"name": "GitHub-Connector",<br/>
  &nbsp;&nbsp;"tools": ["fetch_issue", "create_pr"],<br/>
  &nbsp;&nbsp;"resources": ["repo_structure"]<br/>
  }
</div>
</div>

---
layout: section
---

# 05. Workflow та Життєвий Цикл �

---
layout: default
---

# 🔄 Життєвий цикл задачі

<div class="mt-12 flex justify-center transform scale-[2.1] origin-top mb-48">

```mermaid
graph LR
  A((Req)) --> B[Plan]
  B --> C{Approve?}
  C -- No --> B
  C -- Yes --> D((Agent Loop))
  
  subgraph "Autonomous execution"
    D --> E[Read] --> F[Edit] --> G[Test] --> D
  end
  
  G -- Pass --> H((Done))

  linkStyle default stroke:#64748b,stroke-width:2px,transition:stroke 0.5s;
  style A fill:#3b82f6,stroke:#8fb3ff,color:#fff,stroke-width:2px
  style B fill:#1e293b,stroke:#3b82f6,color:#fff,stroke-width:2px
  style C fill:#f59e0b,stroke:#ffeb3b,color:#000,stroke-width:4px
  style D fill:#10b98133,stroke:#10b981,color:#10b981,stroke-width:3px
  style E fill:#1e293b,stroke:#94a3b8,color:#fff
  style F fill:#1e293b,stroke:#34d399,color:#fff,stroke-width:2px
  style G fill:#1e293b,stroke:#94a3b8,color:#fff
  style H fill:#10b981,stroke:#a7f3d0,color:#fff,stroke-width:3px
  
  %% Custom Neon Glow for the loop
  linkStyle 3,4,5,6 stroke:#10b981,stroke-width:3px,stroke-dasharray: 5 5;
  linkStyle 7 stroke:#f59e0b,stroke-width:2px,stroke-dasharray: 3 3;
```

</div>

<div class="mt-4 p-4 bg-blue-900/30 rounded-xl border border-blue-500/30 text-sm text-center">
  <b>Професійна звичка:</b> Завжди перевіряй План (Step 2) перед початком циклу.
</div>

---
layout: section
---

# 06. Правила та Безпека ⚖️

---
layout: default
---

# ⚖️ HITL (Human-in-the-Loop)

<div class="grid grid-cols-2 gap-8">
<div class="bg-blue-900/40 p-6 rounded-2xl border border-blue-500/50">

### � Ви — Стратег
- Визначаєте **мету** та пріоритети.
- Затверджуєте **план** реалізації.
- Перевіряєте **критичні** зміни.

</div>
<div class="bg-emerald-900/40 p-6 rounded-2xl border border-emerald-400/50">

### 🤖 Агент — Виконавець
- Копається в **документації**.
- Пише **boilertplate** та рутину.
- Запускає **тести** до позеленіння.

</div>
</div>

<div class="mt-6 p-4 bg-yellow-900/40 border-l-4 border-yellow-500 rounded text-yellow-100 flex items-center gap-4 text-sm">
  <div class="text-2xl">⚠️</div>
  <div><b>Правило #1:</b> Ви несете відповідальність за код у Production. Не підписуйте те, чого не розумієте.</div>
</div>

---
layout: section
---

# 07. Анти-патерни ⚠️

---
layout: default
---

# ⚠️ Чого уникати?

<div class="grid grid-cols-2 gap-6 text-sm">
<div class="text-red-500 font-bold dark:text-red-400 space-y-4">

### 🔴 "Magic" request
*"Просто зроби щоб працювало"* без контексту — веде до галюцинацій та брудного коду.

### 🔴 Ghost changes
Правки у критичних файлах, які ви не перевірили ретельно перед мерджем.

</div>
<div class="text-orange-500 font-bold dark:text-orange-400 space-y-4">

### 🔴 Blind Trust
Сліпа довіра до тестів агента. Агент може випадково "замокати" проблему замість її вирішення.

### 🔴 Information Overload
Відправка гігабайт логів без фільтрації — ШІ втрачає фокус у "шумі".

</div>
</div>

---
layout: section
---

# 08. Майбутнє: Augmented Engineering 🔮

---
layout: default
---

# 🔮 Тренди 2026

<div class="grid grid-cols-2 gap-10 items-start">
<div class="space-y-6">

### 👯 Multi-Agent Orchestration
Команди агентів (Dev, QA, Security), що взаємодіють між собою автономно.

### 📝 Spec-Driven Development
Написання коду через наміри. ШІ бере на себе 80% рутинної реалізації проекту.

### 💂 AI Orchestrator Role
Ваша нова робота. Ви — архітектор, що керує роєм спеціалізованих агентів.

</div>
<div class="relative flex justify-center items-center">
  <img src="https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&q=80&w=400" class="rounded-full w-64 h-64 object-cover border-8 border-emerald-500/50 shadow-2xl" />
  <div class="absolute inset-0 flex items-center justify-center text-4xl font-black text-white drop-shadow-lg text-center leading-tight">
    AGENTIC<br/>TEAMS
  </div>
</div>
</div>

---
layout: default
---

# ✅ Чеклист для Agentic-Pro

<div class="space-y-4 pt-4 text-lg">

- [ ] **Контекст** надано? (README, Structure) 📖
- [ ] **План** перевірено та затверджено? 🗺️
- [ ] **Відповідальність**: Я розумію цей код? �
- [ ] **Тести**: Чи вони справді перевіряють логіку? �
- [ ] **Безпека**: Секрети та ключі не витекли? 🔐

</div>

---
layout: center
class: text-center
---

# Дякую за увагу! 🙏
## Майбутнє вже у вашому IDE. Використовуйте його розумно.

<div class="flex justify-center my-8">
  <img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&q=80&w=400" class="rounded-full w-40 h-40 object-cover border-4 border-blue-500 shadow-xl" />
</div>

<div class="mt-4 flex flex-col items-center gap-2">
  <a href="https://github.com/maslybs" target="_blank" class="text-blue-400 hover:text-blue-300 transition-colors text-2xl font-bold">
    <carbon:logo-github class="inline-block" /> maslybs
  </a>
  <div class="opacity-50 text-sm">Agentic IDE Masterclass 2026</div>
</div>
