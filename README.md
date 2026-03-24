<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Executive CRM Chatbot | MBA Assistant</title>
  <style>
    :root {
      --bg: #081120;
      --bg-soft: #0d1b31;
      --panel: rgba(255, 255, 255, 0.08);
      --panel-strong: rgba(255, 255, 255, 0.12);
      --panel-solid: #0f1f38;
      --line: rgba(255, 255, 255, 0.12);
      --line-strong: rgba(255, 255, 255, 0.18);
      --text: #eaf1ff;
      --muted: #94a9c9;
      --primary: #4f8cff;
      --primary-strong: #3b82f6;
      --accent: #55d6ff;
      --success: #2dd4bf;
      --warning: #fbbf24;
      --user: linear-gradient(135deg, #4f8cff, #2563eb);
      --bot: rgba(255, 255, 255, 0.08);
      --shadow: 0 20px 60px rgba(0, 0, 0, 0.35);
      --shadow-soft: 0 10px 30px rgba(0, 0, 0, 0.18);
      --radius-xl: 28px;
      --radius-lg: 20px;
      --radius-md: 16px;
      --radius-sm: 12px;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      font-family: Inter, Segoe UI, Arial, sans-serif;
      background:
        radial-gradient(circle at top left, rgba(79, 140, 255, 0.16), transparent 28%),
        radial-gradient(circle at top right, rgba(85, 214, 255, 0.12), transparent 24%),
        linear-gradient(180deg, #081120 0%, #091427 40%, #07101d 100%);
      color: var(--text);
      min-height: 100vh;
    }

    .shell {
      max-width: 1380px;
      margin: 0 auto;
      padding: 24px;
    }

    .topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
      padding: 16px 22px;
      border: 1px solid var(--line);
      background: rgba(255, 255, 255, 0.05);
      backdrop-filter: blur(16px);
      border-radius: 22px;
      box-shadow: var(--shadow-soft);
      position: sticky;
      top: 18px;
      z-index: 10;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .brand-logo {
      width: 48px;
      height: 48px;
      border-radius: 16px;
      display: grid;
      place-items: center;
      font-weight: 800;
      letter-spacing: 0.08em;
      color: white;
      background: linear-gradient(135deg, #4f8cff, #55d6ff);
      box-shadow: 0 12px 28px rgba(79, 140, 255, 0.35);
    }

    .brand h1 {
      margin: 0;
      font-size: 18px;
      font-weight: 700;
      letter-spacing: 0.01em;
    }

    .brand p {
      margin: 4px 0 0;
      color: var(--muted);
      font-size: 13px;
    }

    .top-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 10px 14px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid var(--line);
      color: var(--muted);
      font-size: 13px;
      font-weight: 600;
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--success);
      box-shadow: 0 0 12px rgba(45, 212, 191, 0.9);
    }

    .hero {
      margin-top: 26px;
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 24px;
    }

    .hero-card,
    .summary-card,
    .sidebar-card,
    .chat-card {
      border: 1px solid var(--line);
      background: rgba(255, 255, 255, 0.05);
      backdrop-filter: blur(16px);
      border-radius: var(--radius-xl);
      box-shadow: var(--shadow);
    }

    .hero-card {
      padding: 34px;
      position: relative;
      overflow: hidden;
    }

    .hero-card::before {
      content: "";
      position: absolute;
      inset: auto -10% -35% auto;
      width: 280px;
      height: 280px;
      background: radial-gradient(circle, rgba(85, 214, 255, 0.22), transparent 60%);
      pointer-events: none;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 10px 14px;
      border-radius: 999px;
      background: rgba(79, 140, 255, 0.14);
      border: 1px solid rgba(79, 140, 255, 0.28);
      color: #cfe0ff;
      font-size: 13px;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
    }

    .hero h2 {
      margin: 18px 0 12px;
      font-size: 46px;
      line-height: 1.06;
      letter-spacing: -0.03em;
      max-width: 760px;
    }

    .hero p {
      margin: 0;
      color: var(--muted);
      font-size: 16px;
      line-height: 1.8;
      max-width: 760px;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
      margin-top: 24px;
    }

    .metric {
      padding: 18px;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid var(--line);
    }

    .metric strong {
      display: block;
      font-size: 24px;
      color: white;
      margin-bottom: 6px;
    }

    .metric span {
      color: var(--muted);
      font-size: 13px;
      line-height: 1.5;
    }

    .summary-card {
      padding: 28px;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .summary-card h3,
    .sidebar-card h3,
    .chat-top h3 {
      margin: 0;
      font-size: 20px;
      letter-spacing: -0.01em;
    }

    .executive-list {
      display: grid;
      gap: 12px;
    }

    .executive-item {
      padding: 16px;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid var(--line);
    }

    .executive-item strong {
      display: block;
      margin-bottom: 6px;
      color: #ffffff;
      font-size: 15px;
    }

    .executive-item p {
      margin: 0;
      color: var(--muted);
      font-size: 14px;
      line-height: 1.7;
    }

    .layout {
      display: grid;
      grid-template-columns: 320px 1fr;
      gap: 24px;
      margin-top: 24px;
      align-items: start;
    }

    .sidebar-card {
      padding: 22px;
      position: sticky;
      top: 108px;
    }

    .sidebar-sub {
      margin: 8px 0 18px;
      color: var(--muted);
      font-size: 14px;
      line-height: 1.7;
    }

    .menu-block {
      display: grid;
      gap: 12px;
      margin-bottom: 18px;
    }

    .menu-item {
      padding: 14px 15px;
      border-radius: 16px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid var(--line);
      transition: 0.2s ease;
    }

    .menu-item:hover {
      transform: translateY(-2px);
      border-color: rgba(85, 214, 255, 0.32);
      box-shadow: 0 12px 26px rgba(0, 0, 0, 0.18);
    }

    .menu-item strong {
      display: block;
      color: #ffffff;
      margin-bottom: 5px;
      font-size: 14px;
    }

    .menu-item span {
      color: var(--muted);
      font-size: 13px;
      line-height: 1.6;
    }

    .chat-card {
      overflow: hidden;
      min-height: 760px;
      display: flex;
      flex-direction: column;
    }

    .chat-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 18px;
      padding: 24px 24px 18px;
      border-bottom: 1px solid var(--line);
      background: linear-gradient(180deg, rgba(255,255,255,0.07), rgba(255,255,255,0.03));
    }

    .chat-top p {
      margin: 8px 0 0;
      color: var(--muted);
      font-size: 14px;
      line-height: 1.7;
    }

    .chat-actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .ghost-btn,
    .primary-btn,
    .chip {
      border: 1px solid var(--line-strong);
      border-radius: 14px;
      background: rgba(255, 255, 255, 0.04);
      color: var(--text);
      cursor: pointer;
      transition: 0.2s ease;
      font-weight: 600;
    }

    .ghost-btn {
      padding: 10px 14px;
      color: #d9e7ff;
    }

    .ghost-btn:hover,
    .chip:hover {
      transform: translateY(-1px);
      background: rgba(255, 255, 255, 0.07);
    }

    .primary-btn {
      border: none;
      background: linear-gradient(135deg, #4f8cff, #2563eb);
      padding: 0 22px;
      box-shadow: 0 14px 28px rgba(37, 99, 235, 0.35);
    }

    .primary-btn:hover {
      transform: translateY(-1px);
      box-shadow: 0 18px 36px rgba(37, 99, 235, 0.42);
    }

    .messages {
      flex: 1;
      padding: 24px;
      overflow-y: auto;
      background:
        linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)),
        radial-gradient(circle at top, rgba(79, 140, 255, 0.05), transparent 30%);
    }

    .message {
      display: flex;
      margin-bottom: 18px;
    }

    .message.user {
      justify-content: flex-end;
    }

    .message.bot {
      justify-content: flex-start;
    }

    .bubble-wrap {
      max-width: 80%;
      display: grid;
      gap: 8px;
    }

    .message-label {
      color: var(--muted);
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 0 4px;
    }

    .bubble {
      border-radius: 20px;
      padding: 16px 18px;
      line-height: 1.75;
      font-size: 15px;
      white-space: pre-wrap;
      border: 1px solid var(--line);
      box-shadow: var(--shadow-soft);
    }

    .message.user .bubble {
      background: var(--user);
      color: white;
      border-bottom-right-radius: 6px;
      border-color: transparent;
    }

    .message.bot .bubble {
      background: var(--bot);
      color: #eaf1ff;
      border-bottom-left-radius: 6px;
    }

    .suggestions {
      padding: 0 24px 18px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      border-top: 1px solid var(--line);
      background: rgba(255, 255, 255, 0.03);
    }

    .suggestion-title {
      width: 100%;
      color: var(--muted);
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      padding-top: 16px;
    }

    .chip {
      padding: 10px 14px;
      font-size: 13px;
      color: #dbe7ff;
    }

    .composer {
      padding: 20px 24px 24px;
      border-top: 1px solid var(--line);
      background: linear-gradient(180deg, rgba(255,255,255,0.04), rgba(255,255,255,0.03));
    }

    .input-shell {
      display: flex;
      gap: 14px;
      align-items: stretch;
      padding: 14px;
      border-radius: 22px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid var(--line);
      box-shadow: inset 0 1px 0 rgba(255,255,255,0.04);
    }

    textarea {
      flex: 1;
      border: none;
      background: transparent;
      color: var(--text);
      resize: none;
      min-height: 58px;
      max-height: 160px;
      padding: 10px 8px;
      font-size: 15px;
      line-height: 1.6;
      outline: none;
      font-family: inherit;
    }

    textarea::placeholder {
      color: #7f93b4;
    }

    .composer-note {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      align-items: center;
      margin-top: 12px;
      color: var(--muted);
      font-size: 12px;
    }

    .typing {
      display: inline-flex;
      gap: 6px;
      align-items: center;
      min-height: 14px;
    }

    .typing span {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #b8cae9;
      display: inline-block;
      animation: pulse 1.1s infinite;
    }

    .typing span:nth-child(2) {
      animation-delay: 0.15s;
    }

    .typing span:nth-child(3) {
      animation-delay: 0.3s;
    }

    @keyframes pulse {
      0%, 80%, 100% { transform: scale(0.8); opacity: 0.45; }
      40% { transform: scale(1.15); opacity: 1; }
    }

    @media (max-width: 1100px) {
      .hero,
      .layout {
        grid-template-columns: 1fr;
      }

      .sidebar-card {
        position: static;
      }
    }

    @media (max-width: 760px) {
      .shell {
        padding: 14px;
      }

      .topbar,
      .hero-card,
      .summary-card,
      .sidebar-card,
      .chat-card {
        border-radius: 20px;
      }

      .topbar,
      .chat-top,
      .input-shell,
      .composer-note {
        flex-direction: column;
        align-items: stretch;
      }

      .hero h2 {
        font-size: 34px;
      }

      .hero-grid {
        grid-template-columns: 1fr;
      }

      .bubble-wrap {
        max-width: 94%;
      }

      .primary-btn {
        min-height: 54px;
      }
    }
  </style>
</head>
<body>
  <div class="shell">
    <header class="topbar">
      <div class="brand">
        <div class="brand-logo">CX</div>
        <div>
          <h1>Executive CRM Chatbot</h1>
          <p>MBA-grade customer relationship and business strategy assistant</p>
        </div>
      </div>
      <div class="top-actions">
        <div class="pill"><span class="dot"></span> Live Knowledge Base</div>
        <div class="pill">Corporate UI</div>
        <div class="pill">CRM + MBA Focus</div>
      </div>
    </header>

    <section class="hero">
      <div class="hero-card">
        <div class="eyebrow">Premium Business Interface</div>
        <h2>Professional chatbot website for CRM, customer strategy, and MBA learning</h2>
        <p>
          This upgraded version is designed to look more premium, executive, and corporate. It combines a strong visual identity,
          elegant dashboard layout, polished chat experience, and MBA-focused CRM question answering for classroom, project, and presentation use.
        </p>

        <div class="hero-grid">
          <div class="metric">
            <strong>Executive</strong>
            <span>Premium dark corporate theme with modern glassmorphism cards and clean hierarchy.</span>
          </div>
          <div class="metric">
            <strong>Focused</strong>
            <span>Answers around CRM, churn, retention, CLV, segmentation, sales, and customer value.</span>
          </div>
          <div class="metric">
            <strong>Responsive</strong>
            <span>Optimized for desktop, tablet, and mobile with smooth spacing and readable typography.</span>
          </div>
        </div>
      </div>

      <div class="summary-card">
        <h3>Why this version looks more corporate</h3>
        <div class="executive-list">
          <div class="executive-item">
            <strong>Premium visual system</strong>
            <p>Navy background, subtle gradients, depth, and restrained accents create a more serious enterprise feel.</p>
          </div>
          <div class="executive-item">
            <strong>Better information hierarchy</strong>
            <p>Important sections are separated into hero, business sidebar, and executive chat workspace.</p>
          </div>
          <div class="executive-item">
            <strong>Boardroom-ready presentation</strong>
            <p>The UI feels suitable for MBA demos, CRM assignments, startup pitches, and internal business tools.</p>
          </div>
        </div>
      </div>
    </section>

    <section class="layout">
      <aside class="sidebar-card">
        <h3>Core CRM Topics</h3>
        <p class="sidebar-sub">Use these areas for MBA study, interview preparation, classroom discussion, or CRM system demos.</p>

        <div class="menu-block">
          <div class="menu-item">
            <strong>CRM Strategy</strong>
            <span>Customer relationship building, service quality, and long-term value management.</span>
          </div>
          <div class="menu-item">
            <strong>Customer Retention</strong>
            <span>Loyalty, churn prevention, personalization, and repeat purchase improvement.</span>
          </div>
          <div class="menu-item">
            <strong>Sales Performance</strong>
            <span>Pipeline visibility, lead follow-up, conversion strategy, and revenue alignment.</span>
          </div>
          <div class="menu-item">
            <strong>Analytics & KPIs</strong>
            <span>CLV, CAC, NPS, churn rate, retention rate, and profitability insights.</span>
          </div>
        </div>

        <div class="executive-item">
          <strong>Suggested usage</strong>
          <p>Ask direct questions such as “What is CRM?”, “How do we reduce churn?”, or “Explain CLV in simple words.”</p>
        </div>
      </aside>

      <main class="chat-card">
        <div class="chat-top">
          <div>
            <h3>Executive MBA CRM Assistant</h3>
            <p>Ask about customer segmentation, retention, loyalty, CRM software, sales pipelines, service quality, and MBA business frameworks.</p>
          </div>
          <div class="chat-actions">
            <button class="ghost-btn" id="clearBtn">Clear Chat</button>
          </div>
        </div>

        <div class="messages" id="messages"></div>

        <div class="suggestions">
          <div class="suggestion-title">Suggested prompts</div>
          <button class="chip" data-question="What is CRM and why is it important?">What is CRM?</button>
          <button class="chip" data-question="Explain customer retention in simple words.">Customer retention</button>
          <button class="chip" data-question="What is CLV in CRM?">What is CLV?</button>
          <button class="chip" data-question="How does CRM improve sales performance?">CRM and sales</button>
          <button class="chip" data-question="What is the difference between CRM and ERP?">CRM vs ERP</button>
          <button class="chip" data-question="How can a company reduce customer churn?">Reduce churn</button>
        </div>

        <div class="composer">
          <div class="input-shell">
            <textarea id="userInput" placeholder="Type your MBA or CRM question here..."></textarea>
            <button class="primary-btn" id="sendBtn">Send</button>
          </div>
          <div class="composer-note">
            <span>Press Enter to send. Use Shift + Enter for a new line.</span>
            <span>Professional MBA + CRM knowledge assistant</span>
          </div>
        </div>
      </main>
    </section>
  </div>

  <script>
    const messages = document.getElementById('messages');
    const userInput = document.getElementById('userInput');
    const sendBtn = document.getElementById('sendBtn');
    const clearBtn = document.getElementById('clearBtn');
    const suggestionButtons = document.querySelectorAll('.chip');

    const knowledgeBase = [
      {
        keywords: ['what is crm', 'define crm', 'crm meaning', 'crm full form'],
        answer:
          'CRM stands for Customer Relationship Management. It is both a business strategy and a technology platform used to manage customer interactions across marketing, sales, and service. In simple terms, CRM helps companies understand customers better, improve relationships, and increase long-term value.'
      },
      {
        keywords: ['why is crm important', 'importance of crm', 'benefits of crm', 'crm advantages'],
        answer:
          'CRM is important because it improves customer understanding, supports personalized communication, increases retention, and helps management make data-driven decisions. For MBA students, CRM is valuable because it connects marketing, sales, analytics, and strategic customer value creation.'
      },
      {
        keywords: ['customer retention', 'retain customers', 'retention strategy'],
        answer:
          'Customer retention means keeping existing customers loyal and active over time. CRM helps retention by storing customer history, enabling personalized communication, improving response speed, and supporting loyalty strategies. Retention matters because keeping an existing customer is often more cost-effective than acquiring a new one.'
      },
      {
        keywords: ['clv', 'customer lifetime value', 'ltv'],
        answer:
          'Customer Lifetime Value, or CLV, is the estimated value a customer brings to a business during the full relationship period. In CRM, CLV helps managers decide how much to invest in acquisition, service quality, retention programs, and premium customer experiences.'
      },
      {
        keywords: ['crm vs erp', 'difference between crm and erp', 'crm and erp'],
        answer:
          'CRM focuses on customer-facing functions such as marketing, sales, support, and relationship management. ERP focuses on internal operations such as finance, procurement, inventory, and production. In short, CRM manages customer relationships while ERP manages internal business resources.'
      },
      {
        keywords: ['customer segmentation', 'market segmentation', 'segment customers'],
        answer:
          'Customer segmentation is the process of dividing customers into groups based on shared characteristics such as demographics, behavior, profitability, needs, or purchase history. In CRM, segmentation allows businesses to create targeted offers, more relevant communication, and better customer strategies.'
      },
      {
        keywords: ['churn', 'customer churn', 'reduce churn'],
        answer:
          'Customer churn refers to customers stopping their relationship with a company. To reduce churn, businesses should identify dissatisfied or inactive customers early, improve service response, personalize offers, strengthen follow-up, and resolve repeated customer pain points. CRM systems support this by tracking customer activity and satisfaction signals.'
      },
      {
        keywords: ['nps', 'net promoter score'],
        answer:
          'Net Promoter Score, or NPS, is a loyalty metric based on how likely customers are to recommend a company to others. Customers are grouped into promoters, passives, and detractors. A higher NPS usually suggests stronger customer satisfaction and better relationship quality.'
      },
      {
        keywords: ['crm metrics', 'crm kpis', 'important crm metrics', 'kpis'],
        answer:
          'Important CRM metrics include Customer Acquisition Cost, Customer Lifetime Value, churn rate, retention rate, conversion rate, repeat purchase rate, average response time, and Net Promoter Score. These KPIs help MBA students and managers evaluate customer profitability, operational quality, and business performance.'
      },
      {
        keywords: ['crm improve sales', 'crm and sales', 'sales performance'],
        answer:
          'CRM improves sales performance by helping teams organize leads, track conversations, automate follow-ups, identify valuable prospects, and improve pipeline visibility. This supports better forecasting, faster conversions, and stronger coordination between sales and marketing.'
      },
      {
        keywords: ['loyalty', 'customer loyalty', 'loyalty program'],
        answer:
          'Customer loyalty means customers continue to choose the same company because of trust, value, and satisfaction. CRM supports loyalty through personalization, rewards, timely service, consistent communication, and stronger emotional connection with the brand.'
      },
      {
        keywords: ['customer satisfaction', 'service quality'],
        answer:
          'Customer satisfaction reflects how well a company meets or exceeds expectations. In CRM, satisfaction improves when businesses deliver responsive service, relevant communication, product reliability, and a consistent experience across channels.'
      },
      {
        keywords: ['mba', 'mba student', 'mba use'],
        answer:
          'For MBA students, CRM is important because it links strategy, customer behavior, analytics, operations, and business growth. It is often used in case studies, project work, customer strategy assignments, and marketing performance analysis.'
      }
    ];

    function createMessage(text, sender) {
      const wrapper = document.createElement('div');
      wrapper.className = `message ${sender}`;

      const bubbleWrap = document.createElement('div');
      bubbleWrap.className = 'bubble-wrap';

      const label = document.createElement('div');
      label.className = 'message-label';
      label.textContent = sender === 'user' ? 'You' : 'CRM Assistant';

      const bubble = document.createElement('div');
      bubble.className = 'bubble';
      bubble.textContent = text;

      bubbleWrap.appendChild(label);
      bubbleWrap.appendChild(bubble);
      wrapper.appendChild(bubbleWrap);
      messages.appendChild(wrapper);
      messages.scrollTop = messages.scrollHeight;
    }

    function showTyping() {
      const wrapper = document.createElement('div');
      wrapper.className = 'message bot';
      wrapper.id = 'typingIndicator';
      wrapper.innerHTML = `
        <div class="bubble-wrap">
          <div class="message-label">CRM Assistant</div>
          <div class="bubble">
            <div class="typing"><span></span><span></span><span></span></div>
          </div>
        </div>
      `;
      messages.appendChild(wrapper);
      messages.scrollTop = messages.scrollHeight;
    }

    function removeTyping() {
      const typing = document.getElementById('typingIndicator');
      if (typing) typing.remove();
    }

    function getResponse(input) {
      const query = input.toLowerCase().trim();

      for (const item of knowledgeBase) {
        for (const keyword of item.keywords) {
          if (query.includes(keyword)) {
            return item.answer;
          }
        }
      }

      if (query.includes('hello') || query.includes('hi')) {
        return 'Hello. I am your Executive MBA CRM Assistant. You can ask me about CRM concepts, customer retention, sales performance, CLV, segmentation, churn, loyalty, or service quality.';
      }

      if (query.includes('thank')) {
        return 'You are welcome. If you want, I can next be upgraded with login, real AI API integration, database storage, analytics dashboard, and admin controls.';
      }

      return 'I can help with MBA and CRM topics such as CRM meaning, customer retention, CLV, customer segmentation, churn reduction, NPS, loyalty programs, sales performance, and service quality. Try asking a focused question like: What is customer lifetime value in CRM?';
    }

    function handleSend() {
      const text = userInput.value.trim();
      if (!text) return;

      createMessage(text, 'user');
      userInput.value = '';
      userInput.style.height = '58px';
      showTyping();

      setTimeout(() => {
        removeTyping();
        const reply = getResponse(text);
        createMessage(reply, 'bot');
      }, 650);
    }

    sendBtn.addEventListener('click', handleSend);

    clearBtn.addEventListener('click', () => {
      messages.innerHTML = '';
      createMessage(
        'Welcome to the Executive CRM Chatbot. Ask questions about CRM strategy, retention, CLV, churn, segmentation, sales performance, and MBA business topics.',
        'bot'
      );
    });

    userInput.addEventListener('keydown', (event) => {
      if (event.key === 'Enter' && !event.shiftKey) {
        event.preventDefault();
        handleSend();
      }
    });

    userInput.addEventListener('input', () => {
      userInput.style.height = '58px';
      userInput.style.height = `${Math.min(userInput.scrollHeight, 160)}px`;
    });

    suggestionButtons.forEach((button) => {
      button.addEventListener('click', () => {
        userInput.value = button.dataset.question;
        handleSend();
      });
    });

    createMessage(
      'Welcome to the Executive CRM Chatbot. Ask questions about CRM strategy, retention, CLV, churn, segmentation, sales performance, and MBA business topics.',
      'bot'
    );
  </script>
</body>
</html>
