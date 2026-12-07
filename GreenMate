<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>GreenMate | 워싱턴주 생활 AI 비서</title>
  
  <!-- PWA & iPhone 홈 화면 앱 설정 -->
  <meta name="theme-color" content="#1E5631" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="GreenMate" />
  <link id="apple-icon" rel="apple-touch-icon" href="" />
  <link id="dynamic-manifest" rel="manifest" href="" />

  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;600;700&display=swap');
    body {
      font-family: 'Noto Sans KR', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #F6F9F6;
      -webkit-tap-highlight-color: transparent;
    }
    .large-text { font-size: 1.15rem; }
    .large-text h1 { font-size: 1.5rem; }
    .large-text h2 { font-size: 1.3rem; }
    .large-text p, .large-text button, .large-text input { font-size: 1.1rem; }
  </style>
</head>
<body class="text-slate-800 antialiased pb-24">

  <!-- 상단 앱 헤더 -->
  <header class="sticky top-0 z-30 bg-[#1E5631] text-white shadow-md pt-safe">
    <div class="max-w-lg mx-auto px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div class="w-9 h-9 rounded-xl bg-white/15 flex items-center justify-center text-xl">🌲</div>
        <div>
          <h1 class="font-bold text-lg leading-tight tracking-tight">GreenMate</h1>
          <p id="header-sub" class="text-xs text-emerald-100">워싱턴주 맞춤 생활 비서</p>
        </div>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="toggleFontSize()" id="font-btn" class="px-2.5 py-1.5 rounded-lg bg-white/15 hover:bg-white/25 text-xs font-semibold transition">
          가+ 크게
        </button>
        <button onclick="toggleLang()" id="lang-btn" class="px-3 py-1.5 rounded-lg bg-amber-400 text-slate-900 hover:bg-amber-300 text-xs font-bold shadow-sm transition">
          English
        </button>
      </div>
    </div>
  </header>

  <!-- 홈 화면 설치 유도 배너 -->
  <div id="install-banner" class="max-w-lg mx-auto px-4 pt-3">
    <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-3.5 flex items-center justify-between gap-3 shadow-sm">
      <div class="flex items-center gap-2.5">
        <span class="text-2xl">📲</span>
        <div>
          <p id="install-title" class="text-xs font-bold text-emerald-900">iPhone 홈 화면에 앱으로 추가</p>
          <p id="install-desc" class="text-[11px] text-emerald-700">하단 공유(⬆️) → '홈 화면에 추가' 선택</p>
        </div>
      </div>
      <button onclick="document.getElementById('install-modal').classList.remove('hidden')" id="install-action-btn" class="shrink-0 px-3 py-1.5 bg-[#1E5631] text-white text-xs font-bold rounded-xl shadow">
        안내 보기
      </button>
    </div>
  </div>

  <!-- 메인 컨테이너 -->
  <main class="max-w-lg mx-auto px-4 pt-4 space-y-5">

    <!-- 카운티 선택 -->
    <section class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100">
      <div class="flex items-center justify-between mb-2">
        <label id="county-label" class="text-xs font-bold text-slate-500 uppercase tracking-wider">📍 거주 카운티 선택</label>
        <span id="county-badge" class="text-xs font-semibold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-full">King County</span>
      </div>
      <div class="grid grid-cols-3 gap-2">
        <button onclick="selectCounty('King')" data-county="King" class="county-btn py-2 px-2 rounded-xl text-xs font-bold border-2 border-[#1E5631] bg-emerald-50 text-[#1E5631]">King</button>
        <button onclick="selectCounty('Snohomish')" data-county="Snohomish" class="county-btn py-2 px-2 rounded-xl text-xs font-semibold border border-slate-200 text-slate-600">Snohomish</button>
        <button onclick="selectCounty('Pierce')" data-county="Pierce" class="county-btn py-2 px-2 rounded-xl text-xs font-semibold border border-slate-200 text-slate-600">Pierce</button>
      </div>
    </section>

    <!-- 생애주기 3단계 탭 -->
    <section>
      <p id="stage-label" class="text-xs font-bold text-slate-500 mb-2 px-1">👤 나에게 맞는 생활 단계</p>
      <div class="grid grid-cols-3 gap-2 bg-slate-200/70 p-1.5 rounded-2xl">
        <button onclick="selectStage('parents')" id="tab-parents" class="stage-tab py-2.5 px-2 rounded-xl text-xs font-bold bg-white text-[#1E5631] shadow-sm transition">
          👨‍👩‍👧‍👦 학부모
        </button>
        <button onclick="selectStage('emptynest')" id="tab-emptynest" class="stage-tab py-2.5 px-2 rounded-xl text-xs font-semibold text-slate-600 transition">
          🏡 빈둥지 부부
        </button>
        <button onclick="selectStage('senior')" id="tab-senior" class="stage-tab py-2.5 px-2 rounded-xl text-xs font-semibold text-slate-600 transition">
          🌿 시니어
        </button>
      </div>
    </section>

    <!-- 맞춤 혜택 카드 리스트 -->
    <section class="space-y-3" id="benefits-container"></section>

    <!-- AI 비서 채팅창 -->
    <section class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100 space-y-3">
      <div class="flex items-center justify-between">
        <h2 id="chat-title" class="font-bold text-sm text-slate-800 flex items-center gap-1.5">
          <span>💬</span> AI 생활 비서에게 물어보기
        </h2>
        <span class="text-[11px] text-emerald-700 font-medium bg-emerald-50 px-2 py-0.5 rounded-full">한/영 서류 해석</span>
      </div>

      <div id="quick-prompts" class="flex flex-wrap gap-1.5"></div>

      <div id="chat-box" class="bg-slate-50 rounded-xl p-3 space-y-2.5 max-h-64 overflow-y-auto text-sm">
        <div class="bg-white p-3 rounded-xl border border-slate-200/80 shadow-xs text-slate-700">
          안녕하세요! 워싱턴주 생활 혜택을 찾아드리거나, 어려운 영어 고지서·병원 안내문을 쉽게 번역해 드릴게요. 무엇이든 물어보세요!
        </div>
      </div>

      <div class="flex gap-2">
        <input type="text" id="user-input" onkeypress="if(event.key==='Enter') sendMessage()" placeholder="질문이나 영어 안내문을 붙여넣으세요..." class="flex-1 bg-slate-100 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-[#1E5631]" />
        <button onclick="sendMessage()" id="send-btn" class="bg-[#1E5631] text-white px-4 py-2.5 rounded-xl font-bold text-sm hover:bg-emerald-800 transition shrink-0">
          전송
        </button>
      </div>
    </section>
  </main>

  <!-- 설치 안내 모달 -->
  <div id="install-modal" class="hidden fixed inset-0 z-50 bg-black/50 flex items-end justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 space-y-4 shadow-xl">
      <div class="flex justify-between items-center">
        <h3 class="font-bold text-lg text-slate-900">📲 iPhone 홈 화면 앱 설치</h3>
        <button onclick="document.getElementById('install-modal').classList.add('hidden')" class="text-slate-400 text-xl font-bold">✕</button>
      </div>
      <div class="space-y-3 text-sm text-slate-600 bg-slate-50 p-4 rounded-2xl">
        <p>1. Safari 브라우저 화면 맨 아래의 <strong>공유 아이콘(⬆️)</strong>을 누릅니다.</p>
        <p>2. 메뉴를 위로 올려 <strong>'홈 화면에 추가(Add to Home Screen)'</strong>를 탭합니다.</p>
        <p>3. 오른쪽 상단 <strong>'추가(Add)'</strong>를 누르면 바탕화면에 GreenMate 앱 아이콘이 생깁니다!</p>
      </div>
      <button onclick="document.getElementById('install-modal').classList.add('hidden')" class="w-full py-3 bg-[#1E5631] text-white font-bold rounded-xl">확인</button>
    </div>
  </div>

  <script>
    // 단일 파일 내장 앱 아이콘(SVG Data URI) 및 Web Manifest 동적 생성
    const iconSvg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><rect width="512" height="512" rx="112" fill="#1E5631"/><path d="M256 96L156 236h56l-68 96h64l-52 72h200l-52-72h64l-68-96h56L256 96z" fill="#A4DE02"/><rect x="236" y="404" width="40" height="44" rx="8" fill="#E8F5E9"/></svg>`;
    const iconDataUrl = 'data:image/svg+xml;base64,' + btoa(iconSvg);
    document.getElementById('apple-icon').href = iconDataUrl;

    const manifestObj = {
      name: "GreenMate - 워싱턴주 생활 AI 비서",
      short_name: "GreenMate",
      start_url: ".",
      display: "standalone",
      background_color: "#F6F9F6",
      theme_color: "#1E5631",
      icons: [{ src: iconDataUrl, sizes: "512x512", type: "image/svg+xml" }]
    };
    const manifestBlob = new Blob([JSON.stringify(manifestObj)], { type: 'application/json' });
    document.getElementById('dynamic-manifest').href = URL.createObjectURL(manifestBlob);

    // 앱이 이미 홈 화면에서 단독 실행 중이면 설치 배너 숨기기
    if (window.navigator.standalone === true) {
      document.getElementById('install-banner').style.display = 'none';
    }

    let currentLang = 'ko';
    let currentCounty = 'King';
    let currentStage = 'parents';

    const contentData = {
      parents: {
        ko: [
          { tag: '교육·문화', title: '공공 도서관 무료 박물관 패스', desc: '카운티 도서관 카드로 시애틀 미술관, 아쿠아리움, 우드랜드 파크 동물원 무료 입장권을 예약하세요.' },
          { tag: '생활비 절감', title: '가정 유틸리티 및 인터넷 할인 (PSE/City)', desc: '가구 소득 기준 충족 시 전기·가스·수도 요금 월 최대 30~50% 감면 혜택을 받을 수 있습니다.' },
          { tag: '방과후·캠프', title: '시(City) 레크리에이션 장학 지원', desc: '각 시 커뮤니티 센터의 수영·체육·여름 캠프 등록비를 지원받는 로컬 프로그램입니다.' }
        ],
        en: [
          { tag: 'Education', title: 'Free Library Museum Passes', desc: 'Use your county library card to reserve free passes to SAM, Seattle Aquarium, and Woodland Park Zoo.' },
          { tag: 'Utilities', title: 'Utility Bill Assistance (PSE / City)', desc: 'Eligible households can receive monthly discounts on electricity, gas, and water bills.' },
          { tag: 'Youth', title: 'City Parks & Rec Scholarships', desc: 'Apply for reduced fees on swimming lessons, sports, and summer camps at local community centers.' }
        ],
        promptsKo: ['도서관 무료 박물관 패스 예약법', '여름 캠프 장학금 신청 조건', '학교 결석 사유서 영어로 써줘'],
        promptsEn: ['How to book library museum passes?', 'Summer camp scholarship info', 'Write an excuse note for school']
      },
      emptynest: {
        ko: [
          { tag: '여가·자연', title: '워싱턴 주립공원 Discover Pass 활용', desc: '연간 패스 하나로 100개 이상의 주립공원 하이킹과 무료 입장일(Free Days) 일정을 확인하세요.' },
          { tag: '평생학습', title: '커뮤니티 칼리지 청강 및 취미 강좌', desc: '벨뷰, 에드먼즈, 타코마 등 지역 칼리지의 평생교육원 원예·미술·어학 강좌 안내입니다.' },
          { tag: '주택·에너지', title: '히트펌프·단열재 주택 에너지 리베이트', desc: '노후 냉난방기 교체나 창호 단열 시 주정부 및 전력회사 리베이트를 돌려받으세요.' }
        ],
        en: [
          { tag: 'Outdoors', title: 'WA State Parks & Discover Pass', desc: 'Explore 100+ state parks and check upcoming Discover Pass Free Days across Washington.' },
          { tag: 'Learning', title: 'Community College Continuing Ed', desc: 'Discover affordable local classes in gardening, art, and languages at nearby colleges.' },
          { tag: 'Home Rebate', title: 'Home Energy & Heat Pump Rebates', desc: 'Get cash rebates from WA state and utilities when upgrading insulation or heat pumps.' }
        ],
        promptsKo: ['올해 주립공원 무료 입장일 알려줘', '히트펌프 리베이트 조건이 뭐야?', '주말에 가기 좋은 시애틀 근교 트레일'],
        promptsEn: ['When are WA State Park free days?', 'Heat pump rebate eligibility', 'Best weekend hikes near Seattle']
      },
      senior: {
        ko: [
          { tag: '세금 감면', title: '61세 이상 시니어 재산세 감면 프로그램', desc: '워싱턴주 거주 시니어(만 61세 이상) 및 일정 소득 이하 주택 소유자는 재산세를 대폭 감면받습니다.' },
          { tag: '교통 혜택', title: '시니어 ORCA 카드 할인 (RRFP)', desc: '65세 이상 시니어는 버스·경전철·페리 요금을 대폭 할인된 시니어 요금으로 이용하세요.' },
          { tag: '건강·커뮤니티', title: '한인 시니어 센터 무료 점심 & 건강 교실', desc: '가까운 시니어 센터의 주간 식사 프로그램과 혈압·당뇨 체크 일정을 안내합니다.' }
        ],
        en: [
          { tag: 'Tax Relief', title: 'Senior Citizen Property Tax Exemption', desc: 'Homeowners aged 61+ meeting income thresholds qualify for substantial property tax reductions.' },
          { tag: 'Transit', title: 'Senior Regional Reduced Fare Permit', desc: 'Riders 65+ get discounted fares on King County Metro, Sound Transit, and WA State Ferries.' },
          { tag: 'Wellness', title: 'Senior Center Meals & Fitness', desc: 'Connect with local senior centers offering nutritious lunches, exercise, and health screenings.' }
        ],
        promptsKo: ['시니어 재산세 감면 신청 방법', '65세 이상 ORCA 카드 발급처', '병원 영수증 내용 쉽게 설명해 줘'],
        promptsEn: ['How to apply for Senior Tax Exemption?', 'Where to get a Senior ORCA card?', 'Explain this medical bill simply']
      }
    };

    function renderUI() {
      const isKo = currentLang === 'ko';
      document.getElementById('header-sub').textContent = isKo ? '워싱턴주 맞춤 생활 비서' : 'WA Local Life Assistant';
      document.getElementById('lang-btn').textContent = isKo ? 'English' : '한국어';
      document.getElementById('font-btn').textContent = isKo ? '가+ 크게' : 'A+ Text';
      document.getElementById('install-title').textContent = isKo ? 'iPhone 홈 화면에 앱으로 추가' : 'Add GreenMate to Home Screen';
      document.getElementById('install-desc').textContent = isKo ? "하단 공유(⬆️) → '홈 화면에 추가' 선택" : "Tap Share (⬆️) → 'Add to Home Screen'";
      document.getElementById('install-action-btn').textContent = isKo ? '안내 보기' : 'Guide';
      document.getElementById('county-label').textContent = isKo ? '📍 거주 카운티 선택' : '📍 Select Your County';
      document.getElementById('county-badge').textContent = `${currentCounty} County`;
      document.getElementById('stage-label').textContent = isKo ? '👤 나에게 맞는 생활 단계' : '👤 Select Your Life Stage';

      document.getElementById('tab-parents').textContent = isKo ? '👨‍👩‍👧‍👦 학부모' : '👨‍👩‍👧‍👦 Parents';
      document.getElementById('tab-emptynest').textContent = isKo ? '🏡 빈둥지 부부' : '🏡 Empty Nesters';
      document.getElementById('tab-senior').textContent = isKo ? '🌿 시니어' : '🌿 Seniors';

      document.getElementById('chat-title').innerHTML = isKo ? '<span>💬</span> AI 생활 비서에게 물어보기' : '<span>💬</span> Ask GreenMate AI';
      document.getElementById('user-input').placeholder = isKo ? '질문이나 영어 안내문을 붙여넣으세요...' : 'Ask a question or paste a letter...';
      document.getElementById('send-btn').textContent = isKo ? '전송' : 'Send';

      const cards = contentData[currentStage][currentLang];
      document.getElementById('benefits-container').innerHTML = cards.map(item => `
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100 hover:border-emerald-300 transition">
          <span class="inline-block text-[11px] font-bold text-[#1E5631] bg-emerald-50 px-2.5 py-0.5 rounded-full mb-1.5">${item.tag} · ${currentCounty}</span>
          <h3 class="font-bold text-slate-900 text-base mb-1">${item.title}</h3>
          <p class="text-xs text-slate-600 leading-relaxed">${item.desc}</p>
        </div>
      `).join('');

      const prompts = isKo ? contentData[currentStage].promptsKo : contentData[currentStage].promptsEn;
      document.getElementById('quick-prompts').innerHTML = prompts.map(p => `
        <button onclick="askQuick('${p}')" class="text-xs bg-emerald-50 hover:bg-emerald-100 text-emerald-900 font-medium px-3 py-1.5 rounded-full border border-emerald-200/70 transition text-left">
          ✨ ${p}
        </button>
      `).join('');
    }

    function toggleLang() {
      currentLang = currentLang === 'ko' ? 'en' : 'ko';
      renderUI();
    }

    function toggleFontSize() {
      document.body.classList.toggle('large-text');
    }

    function selectCounty(county) {
      currentCounty = county;
      document.querySelectorAll('.county-btn').forEach(btn => {
        btn.className = btn.dataset.county === county
          ? 'county-btn py-2 px-2 rounded-xl text-xs font-bold border-2 border-[#1E5631] bg-emerald-50 text-[#1E5631]'
          : 'county-btn py-2 px-2 rounded-xl text-xs font-semibold border border-slate-200 text-slate-600';
      });
      renderUI();
    }

    function selectStage(stage) {
      currentStage = stage;
      ['parents', 'emptynest', 'senior'].forEach(s => {
        document.getElementById(`tab-${s}`).className = s === stage
          ? 'stage-tab py-2.5 px-2 rounded-xl text-xs font-bold bg-white text-[#1E5631] shadow-sm transition'
          : 'stage-tab py-2.5 px-2 rounded-xl text-xs font-semibold text-slate-600 transition';
      });
      renderUI();
    }

    function askQuick(text) {
      document.getElementById('user-input').value = text;
      sendMessage();
    }

    function sendMessage() {
      const input = document.getElementById('user-input');
      const text = input.value.trim();
      if (!text) return;

      const chatBox = document.getElementById('chat-box');
      chatBox.innerHTML += `<div class="bg-[#1E5631] text-white p-3 rounded-xl ml-8 text-right shadow-xs">${text}</div>`;
      input.value = '';

      setTimeout(() => {
        const reply = currentLang === 'ko'
          ? `[${currentCounty} County 안내] "${text}"에 대한 맞춤 정보입니다. 거주지 기준 공식 신청 포털과 필요 서류(신분증, 거주지 증명, 소득 증빙 등)를 준비하시면 온라인 또는 카운티 서비스 센터에서 바로 신청하실 수 있습니다.`
          : `[${currentCounty} County Guide] Here is tailored information for "${text}". You can apply online via the official county portal with your ID and proof of residency.`;
        chatBox.innerHTML += `<div class="bg-white p-3 rounded-xl mr-6 border border-slate-200/80 shadow-xs text-slate-700">${reply}</div>`;
        chatBox.scrollTop = chatBox.scrollHeight;
      }, 400);
    }

    renderUI();
  </script>
</body>
</html>
