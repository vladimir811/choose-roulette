<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Что выбрать? — рулетка решений</title>
<style>
  :root {
    --bg: #0b0d12;
    --panel: rgba(23, 26, 33, 0.72);
    --panel-2: #1f2430;
    --text: #e8eaed;
    --muted: #9aa3b2;
    --accent: #ff6b4a;
    --accent-2: #4ad7ff;
    --ok: #3ddc97;
    --border: rgba(255,255,255,0.08);
  }
  * { box-sizing: border-box; }
  html, body { height: 100%; }
  body {
    margin: 0;
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    color: var(--text);
    background: var(--bg);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    padding: 28px 18px 60px;
    overflow-x: hidden;
    position: relative;
  }
  .bg-orbs { position: fixed; inset: 0; z-index: -1; overflow: hidden; pointer-events: none; }
  .orb { position: absolute; border-radius: 50%; filter: blur(80px); opacity: 0.55; will-change: transform; }
  .orb.o1 { width: 520px; height: 520px; background: #ff6b4a; top: -180px; left: -140px; animation: drift1 22s ease-in-out infinite; }
  .orb.o2 { width: 460px; height: 460px; background: #4ad7ff; bottom: -200px; right: -120px; animation: drift2 26s ease-in-out infinite; }
  .orb.o3 { width: 380px; height: 380px; background: #b388ff; top: 40%; left: 55%; animation: drift3 30s ease-in-out infinite; }
  @keyframes drift1 { 0%,100% { transform: translate(0,0) scale(1); } 50% { transform: translate(80px,60px) scale(1.15); } }
  @keyframes drift2 { 0%,100% { transform: translate(0,0) scale(1); } 50% { transform: translate(-70px,-50px) scale(1.12); } }
  @keyframes drift3 { 0%,100% { transform: translate(0,0) scale(1); } 50% { transform: translate(-60px,80px) scale(0.9); } }

  .app { width: 100%; max-width: 820px; position: relative; }
  h1 {
    font-size: 1.7rem; margin: 0 0 4px; letter-spacing: -0.02em;
    background: linear-gradient(120deg, #fff 0%, #ffb38a 40%, #4ad7ff 80%);
    background-size: 200% auto;
    -webkit-background-clip: text; background-clip: text; color: transparent;
    animation: shimmer 6s linear infinite;
  }
  @keyframes shimmer { to { background-position: 200% center; } }
  .sub { color: var(--muted); margin: 0 0 22px; font-size: 0.95rem; }

  .tabs { display: flex; gap: 8px; margin-bottom: 18px; flex-wrap: wrap; }
  .tab {
    border: 1px solid var(--border); background: var(--panel); backdrop-filter: blur(12px);
    color: var(--muted); padding: 10px 18px; border-radius: 999px; cursor: pointer;
    font-size: 0.9rem; transition: color .25s, border-color .25s, transform .2s, background .3s, box-shadow .3s;
    position: relative; overflow: hidden;
  }
  .tab::after { content: ""; position: absolute; inset: 0; background: linear-gradient(135deg, var(--accent), #ff9a4a); opacity: 0; transition: opacity .3s; z-index: -1; }
  .tab:hover { color: var(--text); border-color: rgba(255,255,255,0.2); transform: translateY(-1px); }
  .tab.active { color: #1a1200; border-color: transparent; font-weight: 600; box-shadow: 0 0 40px rgba(255,107,74,0.35); }
  .tab.active::after { opacity: 1; }

  .card { background: var(--panel); backdrop-filter: blur(14px); border: 1px solid var(--border); border-radius: 20px; padding: 22px; margin-bottom: 18px; }

  .params { display: grid; gap: 16px; }
  .field { animation: fieldIn .45s cubic-bezier(.2,.8,.2,1) both; }
  .field:nth-child(1) { animation-delay: .05s; }
  .field:nth-child(2) { animation-delay: .12s; }
  @keyframes fieldIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }
  .field label { display: block; font-size: 0.78rem; color: var(--muted); margin-bottom: 8px; text-transform: uppercase; letter-spacing: 0.06em; }
  .field select {
    width: 100%; background: var(--panel-2); border: 1px solid var(--border); color: var(--text);
    padding: 12px 14px; border-radius: 12px; font-size: 0.95rem; outline: none;
    transition: border-color .25s, box-shadow .25s;
  }
  .field select:focus { border-color: var(--accent-2); box-shadow: 0 0 0 3px rgba(74,215,255,0.15); }

  .chips { display: flex; flex-wrap: wrap; gap: 8px; }
  .chip {
    padding: 8px 15px; border-radius: 999px; border: 1px solid var(--border);
    background: var(--panel-2); color: var(--muted); cursor: pointer; font-size: 0.85rem; user-select: none;
    transition: all .2s cubic-bezier(.2,.8,.2,1);
  }
  .chip:hover { color: var(--text); transform: translateY(-1px); }
  .chip:active { transform: scale(0.96); }
  .chip.on { background: rgba(74,215,255,0.16); border-color: var(--accent-2); color: var(--accent-2); box-shadow: 0 0 18px rgba(74,215,255,0.25); transform: translateY(-1px); }

  .wheel-wrap { display: flex; flex-direction: column; align-items: center; gap: 18px; }
  .wheel-box { position: relative; width: 340px; height: 340px; }
  .wheel-stage { width: 100%; height: 100%; transition: transform .6s cubic-bezier(.2,.8,.2,1); will-change: transform; }
  .wheel-stage.spinning { transform: scale(1.03); }
  .wheel {
    width: 100%; height: 100%; border-radius: 50%;
    border: 6px solid var(--panel-2);
    box-shadow: 0 0 0 1px var(--border), 0 20px 60px rgba(0,0,0,0.6), inset 0 0 40px rgba(0,0,0,0.4);
    will-change: transform;
  }
  .pointer {
    position: absolute; top: -16px; left: 50%; transform: translateX(-50%);
    width: 0; height: 0; border-left: 15px solid transparent; border-right: 15px solid transparent;
    border-top: 26px solid var(--accent); filter: drop-shadow(0 4px 10px rgba(255,107,74,0.7));
    z-index: 4; transition: transform .12s ease;
    animation: pointerPulse 2.4s ease-in-out infinite;
  }
  @keyframes pointerPulse { 0%,100% { filter: drop-shadow(0 4px 10px rgba(255,107,74,0.6)); } 50% { filter: drop-shadow(0 4px 18px rgba(255,107,74,1)); } }
  .pointer.tick { transform: translateX(-50%) translateY(3px) scale(1.08); animation: none; }
  .hub {
    position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
    width: 54px; height: 54px; border-radius: 50%;
    background: radial-gradient(circle at 35% 30%, #2b3242, #12151c);
    border: 3px solid var(--border); box-shadow: 0 0 22px rgba(0,0,0,0.7), inset 0 0 12px rgba(255,255,255,0.06);
    z-index: 3; display: flex; align-items: center; justify-content: center;
    color: var(--muted); font-size: 0.7rem; font-weight: 700;
  }

  .btn {
    border: none; cursor: pointer; font-size: 1.02rem; font-weight: 700;
    padding: 14px 32px; border-radius: 14px;
    background: linear-gradient(135deg, var(--accent), #ff9a4a); color: #1a1200;
    box-shadow: 0 8px 30px rgba(255,107,74,0.4);
    transition: transform .18s cubic-bezier(.2,.8,.2,1), box-shadow .25s, opacity .2s;
    position: relative; overflow: hidden;
  }
  .btn::before { content: ""; position: absolute; inset: 0; background: linear-gradient(120deg, transparent 30%, rgba(255,255,255,0.5) 50%, transparent 70%); transform: translateX(-100%); animation: btnShine 3.5s ease-in-out infinite; }
  @keyframes btnShine { 0%,60% { transform: translateX(-100%); } 100% { transform: translateX(100%); } }
  .btn:hover { transform: translateY(-2px) scale(1.02); box-shadow: 0 12px 40px rgba(255,107,74,0.55); }
  .btn:active { transform: translateY(0) scale(0.98); }
  .btn:disabled { opacity: 0.45; cursor: not-allowed; transform: none; box-shadow: none; }
  .btn:disabled::before { display: none; }

  .result { text-align: center; min-height: 78px; display: flex; flex-direction: column; justify-content: center; gap: 6px; }
  .result .label { font-size: 0.75rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.1em; }
  .result .value {
    font-size: 1.7rem; font-weight: 800;
    background: linear-gradient(135deg, var(--accent-2), var(--ok));
    -webkit-background-clip: text; background-clip: text; color: transparent;
    min-height: 1.3em;
  }
  .result .value.pop { animation: popIn .6s cubic-bezier(.2,1.6,.4,1); }
  @keyframes popIn {
    0% { transform: scale(0.5) rotate(-4deg); opacity: 0; filter: blur(6px); }
    60% { transform: scale(1.12) rotate(1deg); opacity: 1; filter: blur(0); }
    100% { transform: scale(1) rotate(0); }
  }

  .history h3 { font-size: 0.8rem; color: var(--muted); margin: 0 0 10px; text-transform: uppercase; letter-spacing: 0.08em; }
  .history-item {
    display: flex; justify-content: space-between; gap: 10px; padding: 10px 14px;
    background: var(--panel-2); border-radius: 10px; margin-bottom: 7px; font-size: 0.88rem;
    animation: histIn .4s cubic-bezier(.2,.8,.2,1) both; border-left: 3px solid var(--accent);
  }
  @keyframes histIn { from { opacity: 0; transform: translateX(-14px); } to { opacity: 1; transform: none; } }
  .history-item span:first-child { color: var(--muted); }
  .empty { color: var(--muted); font-size: 0.9rem; font-style: italic; }

  #confetti { position: fixed; inset: 0; pointer-events: none; z-index: 50; }
</style>
</head>
<body>
<div class="bg-orbs">
  <div class="orb o1"></div>
  <div class="orb o2"></div>
  <div class="orb o3"></div>
</div>

<canvas id="confetti"></canvas>

<div class="app">
  <h1>Что выбрать?</h1>
  <p class="sub">Задайте параметры — а рулетка решит за вас. Ссылкой можно делиться.</p>

  <div class="tabs" id="tabs">
    <button class="tab active" data-mode="food">🍽️ Еда</button>
    <button class="tab" data-mode="movie">🎬 Фильм</button>
    <button class="tab" data-mode="trip">✈️ Поездка</button>
  </div>

  <div class="card params" id="params"></div>

  <div class="card">
    <div class="wheel-wrap">
      <div class="wheel-box">
        <div class="pointer" id="pointer"></div>
        <div class="wheel-stage" id="wheelStage">
          <canvas class="wheel" id="wheel" width="680" height="680"></canvas>
        </div>
        <div class="hub">GO</div>
      </div>
      <button class="btn" id="spinBtn">Крутить рулетку</button>
      <div class="result" id="result">
        <div class="label">Результат</div>
        <div class="value" id="resultValue">—</div>
      </div>
    </div>
  </div>

  <div class="card history">
    <h3>История</h3>
    <div id="history"><div class="empty">Пока пусто</div></div>
  </div>
</div>

<script>
// ================= ДАННЫЕ =================
const DATA = {
  food: {
    title: "Что приготовить?",
    params: [
      { type: "chips", id: "mood", label: "Настроение", options: ["Быстро", "Сытное", "Лёгкое", "Праздничное"] },
      { type: "select", id: "cuisine", label: "Кухня", options: ["Любая", "Русская", "Итальянская", "Азиатская", "Грузинская", "Французская", "Мексиканская"] }
    ],
    items: [
      { name: "Паста карбонара", tags: ["Быстро", "Сытное"], cuisine: "Итальянская" },
      { name: "Борщ с пампушками", tags: ["Сытное"], cuisine: "Русская" },
      { name: "Оливье", tags: ["Праздничное"], cuisine: "Русская" },
      { name: "Ризотто с грибами", tags: ["Сытное"], cuisine: "Итальянская" },
      { name: "Том-ям", tags: ["Сытное"], cuisine: "Азиатская" },
      { name: "Салат с киноа", tags: ["Лёгкое", "Быстро"], cuisine: "Любая" },
      { name: "Хачапури по-аджарски", tags: ["Праздничное", "Сытное"], cuisine: "Грузинская" },
      { name: "Омлет с овощами", tags: ["Быстро", "Лёгкое"], cuisine: "Любая" },
      { name: "Пад Тай", tags: ["Быстро", "Сытное"], cuisine: "Азиатская" },
      { name: "Гречка с грибами", tags: ["Сытное"], cuisine: "Русская" },
      { name: "Капрезе", tags: ["Лёгкое", "Быстро"], cuisine: "Итальянская" },
      { name: "Хинкали", tags: ["Сытное", "Праздничное"], cuisine: "Грузинская" },
      { name: "Луковый суп", tags: ["Сытное"], cuisine: "Французская" },
      { name: "Киш с лососем", tags: ["Праздничное"], cuisine: "Французская" },
      { name: "Тако с говядиной", tags: ["Быстро", "Сытное"], cuisine: "Мексиканская" },
      { name: "Гуакамоле с тостами", tags: ["Быстро", "Лёгкое"], cuisine: "Мексиканская" },
      { name: "Рамен", tags: ["Сытное"], cuisine: "Азиатская" },
      { name: "Лазанья", tags: ["Сытное", "Праздничное"], cuisine: "Итальянская" },
      { name: "Щи из свежей капусты", tags: ["Сытное"], cuisine: "Русская" },
      { name: "Блины с творогом", tags: ["Быстро", "Праздничное"], cuisine: "Русская" },
      { name: "Суп-пюре из тыквы", tags: ["Лёгкое"], cuisine: "Любая" },
      { name: "Цезарь с курицей", tags: ["Быстро", "Лёгкое"], cuisine: "Любая" },
      { name: "Шакшука", tags: ["Быстро"], cuisine: "Любая" },
      { name: "Плов", tags: ["Сытное", "Праздничное"], cuisine: "Любая" },
      { name: "Крем-брюле", tags: ["Праздничное"], cuisine: "Французская" },
      { name: "Чашушули", tags: ["Сытное"], cuisine: "Грузинская" },
      { name: "Фо Бо", tags: ["Сытное"], cuisine: "Азиатская" },
      { name: "Роллы домашние", tags: ["Праздничное"], cuisine: "Азиатская" },
      { name: "Кесадилья", tags: ["Быстро"], cuisine: "Мексиканская" },
      { name: "Тирамису", tags: ["Праздничное"], cuisine: "Итальянская" }
    ]
  },
  movie: {
    title: "Какой фильм посмотреть?",
    params: [
      { type: "chips", id: "mood", label: "Настроение", options: ["Расслабиться", "Посмеяться", "Подумать", "Напряжение"] },
      { type: "select", id: "genre", label: "Жанр", options: ["Любой", "Комедия", "Драма", "Фантастика", "Триллер", "Анимация"] }
    ],
    items: [
      { name: "Начало", tags: ["Подумать", "Напряжение"], genre: "Фантастика" },
      { name: "Интерстеллар", tags: ["Подумать"], genre: "Фантастика" },
      { name: "Гранд Будапешт", tags: ["Расслабиться", "Посмеяться"], genre: "Комедия" },
      { name: "Молчание ягнят", tags: ["Напряжение"], genre: "Триллер" },
      { name: "Форрест Гамп", tags: ["Подумать", "Расслабиться"], genre: "Драма" },
      { name: "Побег из Шоушенка", tags: ["Подумать"], genre: "Драма" },
      { name: "Джентльмены", tags: ["Посмеяться", "Напряжение"], genre: "Комедия" },
      { name: "Матрица", tags: ["Напряжение", "Подумать"], genre: "Фантастика" },
      { name: "1+1", tags: ["Посмеяться", "Расслабиться"], genre: "Комедия" },
      { name: "Отель Гранд", tags: ["Расслабиться"], genre: "Драма" },
      { name: "Бегущий по лезвию 2049", tags: ["Подумать", "Напряжение"], genre: "Фантастика" },
      { name: "Достать ножи", tags: ["Посмеяться", "Напряжение"], genre: "Триллер" },
      { name: "Душа", tags: ["Расслабиться", "Подумать"], genre: "Анимация" },
      { name: "Тайна Коко", tags: ["Расслабиться", "Подумать"], genre: "Анимация" },
      { name: "Как приручить дракона", tags: ["Расслабиться"], genre: "Анимация" },
      { name: "Вверх", tags: ["Подумать", "Расслабиться"], genre: "Анимация" },
      { name: "Один дома", tags: ["Посмеяться"], genre: "Комедия" },
      { name: "Отпуск по обмену", tags: ["Расслабиться"], genre: "Комедия" },
      { name: "Игра в имитацию", tags: ["Подумать"], genre: "Драма" },
      { name: "Зелёная миля", tags: ["Подумать"], genre: "Драма" },
      { name: "Тёмный рыцарь", tags: ["Напряжение"], genre: "Триллер" },
      { name: "Остров проклятых", tags: ["Напряжение", "Подумать"], genre: "Триллер" },
      { name: "Дюна", tags: ["Подумать", "Напряжение"], genre: "Фантастика" },
      { name: "Прибытие", tags: ["Подумать"], genre: "Фантастика" },
      { name: "В поисках Немо", tags: ["Расслабиться"], genre: "Анимация" },
      { name: "Шрек", tags: ["Посмеяться"], genre: "Анимация" },
      { name: "Король говорит", tags: ["Подумать"], genre: "Драма" },
      { name: "Назад в будущее", tags: ["Расслабиться", "Посмеяться"], genre: "Фантастика" },
      { name: "Поймай меня, если сможешь", tags: ["Подумать", "Посмеяться"], genre: "Драма" },
      { name: "Бойцовский клуб", tags: ["Напряжение", "Подумать"], genre: "Триллер" }
    ]
  },
  trip: {
    title: "Куда поехать?",
    params: [
      { type: "chips", id: "mood", label: "Тип отдыха", options: ["Город", "Природа", "Море", "Горы"] },
      { type: "select", id: "budget", label: "Бюджет", options: ["Любой", "Эконом", "Средний", "Комфорт"] }
    ],
    items: [
      { name: "Санкт-Петербург", tags: ["Город"], budget: "Средний" },
      { name: "Казань", tags: ["Город"], budget: "Эконом" },
      { name: "Сочи", tags: ["Море", "Горы"], budget: "Средний" },
      { name: "Алтай", tags: ["Природа", "Горы"], budget: "Средний" },
      { name: "Калининград", tags: ["Город", "Море"], budget: "Средний" },
      { name: "Байкал", tags: ["Природа"], budget: "Комфорт" },
      { name: "Красная Поляна", tags: ["Горы"], budget: "Комфорт" },
      { name: "Мурманск", tags: ["Природа", "Город"], budget: "Средний" },
      { name: "Анапа", tags: ["Море"], budget: "Эконом" },
      { name: "Владивосток", tags: ["Город", "Море"], budget: "Комфорт" },
      { name: "Карелия", tags: ["Природа"], budget: "Эконом" },
      { name: "Екатеринбург", tags: ["Город"], budget: "Эконом" },
      { name: "Крым", tags: ["Море", "Горы"], budget: "Эконом" },
      { name: "Дагестан", tags: ["Горы", "Природа"], budget: "Эконом" },
      { name: "Суздаль", tags: ["Город"], budget: "Эконом" },
      { name: "Великий Новгород", tags: ["Город"], budget: "Эконом" },
      { name: "Нижний Новгород", tags: ["Город"], budget: "Средний" },
      { name: "Камчатка", tags: ["Природа", "Горы"], budget: "Комфорт" },
      { name: "Сахалин", tags: ["Природа", "Море"], budget: "Комфорт" },
      { name: "Геленджик", tags: ["Море"], budget: "Средний" },
      { name: "Пятигорск", tags: ["Горы", "Город"], budget: "Средний" },
      { name: "Тула", tags: ["Город"], budget: "Эконом" },
      { name: "Ярославль", tags: ["Город"], budget: "Эконом" },
      { name: "Самара", tags: ["Город", "Море"], budget: "Эконом" },
      { name: "Ладожские шхеры", tags: ["Природа"], budget: "Средний" },
      { name: "Архыз", tags: ["Горы", "Природа"], budget: "Средний" },
      { name: "Териберка", tags: ["Природа", "Море"], budget: "Средний" },
      { name: "Роза Хутор", tags: ["Горы"], budget: "Комфорт" },
      { name: "Светлогорск", tags: ["Море"], budget: "Средний" },
      { name: "Кисловодск", tags: ["Горы", "Город"], budget: "Средний" }
    ]
  }
};

// ================= СОСТОЯНИЕ =================
let mode = "food";
let selected = {};
let currentPool = [];
let history = [];
let winnerIndex = -1;
let highlight = 0;
let highlightTarget = 0;
let spinning = false;

// Единая модель вращения:
// rotation — текущий угол колеса в градусах.
// spinFrom / spinTo — углы начала и конца текущего вращения.
// spinStart / spinDuration — время начала и длительность.
// spinEase — функция плавности.
let rotation = 0;
let spinFrom = 0;
let spinTo = 0;
let spinStart = 0;
let spinDuration = 0;
let spinRaf = null;
let lastTickAngle = 0;

const $ = (id) => document.getElementById(id);
const wheelCanvas = $("wheel");
const ctx = wheelCanvas.getContext("2d");
const pointerEl = $("pointer");
const stageEl = $("wheelStage");

// ================= ЗВУК =================
let audioCtx = null;
function initAudio() {
  if (!audioCtx) {
    try { audioCtx = new (window.AudioContext || window.webkitAudioContext)(); } catch (e) {}
  }
  if (audioCtx && audioCtx.state === "suspended") audioCtx.resume();
}
function playTick(strength = 1) {
  if (!audioCtx) return;
  const now = audioCtx.currentTime;
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = "triangle";
  osc.frequency.setValueAtTime(1200 * strength + 200, now);
  osc.frequency.exponentialRampToValueAtTime(600 * strength + 100, now + 0.05);
  gain.gain.setValueAtTime(0.09 * strength, now);
  gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.06);
  osc.connect(gain); gain.connect(audioCtx.destination);
  osc.start(now); osc.stop(now + 0.07);
  pointerEl.classList.add("tick");
  setTimeout(() => pointerEl.classList.remove("tick"), 60);
}
function playWin() {
  if (!audioCtx) return;
  const now = audioCtx.currentTime;
  [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => {
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = "sine";
    osc.frequency.value = f;
    const t = now + i * 0.09;
    gain.gain.setValueAtTime(0, t);
    gain.gain.linearRampToValueAtTime(0.14, t + 0.02);
    gain.gain.exponentialRampToValueAtTime(0.0001, t + 0.5);
    osc.connect(gain); gain.connect(audioCtx.destination);
    osc.start(t); osc.stop(t + 0.55);
  });
}

// ================= ИНИЦИАЛИЗАЦИЯ =================
function initSelected() {
  for (const m in DATA) {
    selected[m] = {};
    DATA[m].params.forEach(p => { selected[m][p.id] = p.options[0]; });
  }
}
initSelected();

// ================= URL =================
function writeURL() {
  const params = new URLSearchParams();
  params.set("mode", mode);
  for (const k in selected[mode]) params.set(k, selected[mode][k]);
  history.replaceState(null, "", location.pathname + "?" + params.toString());
}
function readURL() {
  const params = new URLSearchParams(location.search);
  const m = params.get("mode");
  if (m && DATA[m]) {
    mode = m;
    for (const p of DATA[m].params) {
      const v = params.get(p.id);
      if (v && p.options.includes(v)) selected[m][p.id] = v;
    }
  }
}

// ================= ПАРАМЕТРЫ =================
function renderParams() {
  const box = $("params");
  const cfg = DATA[mode];
  box.innerHTML = "";

  cfg.params.forEach(p => {
    const field = document.createElement("div");
    field.className = "field";

    const label = document.createElement("label");
    label.textContent = p.label;
    field.appendChild(label);

    if (p.type === "chips") {
      const chips = document.createElement("div");
      chips.className = "chips";
      p.options.forEach(opt => {
        const chip = document.createElement("div");
        chip.className = "chip" + (selected[mode][p.id] === opt ? " on" : "");
        chip.textContent = opt;
        chip.onclick = () => {
          selected[mode][p.id] = opt;
          renderParams();
          updatePool();
          writeURL();
        };
        chips.appendChild(chip);
      });
      field.appendChild(chips);
    } else {
      const select = document.createElement("select");
      p.options.forEach(opt => {
        const o = document.createElement("option");
        o.value = opt; o.textContent = opt;
        if (selected[mode][p.id] === opt) o.selected = true;
        select.appendChild(o);
      });
      select.onchange = () => {
        selected[mode][p.id] = select.value;
        updatePool();
        writeURL();
      };
      field.appendChild(select);
    }
    box.appendChild(field);
  });
}

// ================= ФИЛЬТРАЦИЯ =================
function filterItems() {
  const cfg = DATA[mode];
  const sel = selected[mode];
  const [moodParam, secondParam] = cfg.params;
  const mood = sel[moodParam.id];
  const second = sel[secondParam.id];

  return cfg.items.filter(it => {
    const okMood = it.tags.includes(mood);
    let okSecond = true;
    if (secondParam.id === "cuisine") okSecond = second === "Любая" || it.cuisine === second;
    if (secondParam.id === "genre") okSecond = second === "Любой" || it.genre === second;
    if (secondParam.id === "budget") okSecond = second === "Любой" || it.budget === second;
    return okMood && okSecond;
  });
}

function updatePool() {
  currentPool = filterItems();
  winnerIndex = -1;
  highlight = 0;
  highlightTarget = 0;
  if (currentPool.length === 0) {
    $("resultValue").textContent = "Нет вариантов — ослабьте фильтры";
    $("resultValue").style.fontSize = "1rem";
    $("spinBtn").disabled = true;
  } else {
    $("resultValue").textContent = "—";
    $("resultValue").style.fontSize = "";
    $("spinBtn").disabled = false;
  }
  drawWheel();
}

// ================= ОТРИСОВКА =================
const SECTOR_COLORS = ["#ff6b4a", "#4ad7ff", "#3ddc97", "#ffd166", "#b388ff", "#ff8fab", "#5eead4", "#f97316"];

function drawWheel() {
  const W = wheelCanvas.width;
  const R = W / 2;
  ctx.clearRect(0, 0, W, W);

  if (currentPool.length === 0) {
    ctx.beginPath();
    ctx.arc(R, R, R - 8, 0, Math.PI * 2);
    ctx.fillStyle = "#1f2430";
    ctx.fill();
    ctx.fillStyle = "#9aa3b2";
    ctx.font = "bold 30px system-ui";
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillText("Нет вариантов", R, R);
    return;
  }

  const n = currentPool.length;
  const slice = (Math.PI * 2) / n;

  for (let i = 0; i < n; i++) {
    const start = i * slice - Math.PI / 2;
    const end = start + slice;
    ctx.beginPath();
    ctx.moveTo(R, R);
    ctx.arc(R, R, R - 8, start, end);
    ctx.closePath();
    ctx.fillStyle = SECTOR_COLORS[i % SECTOR_COLORS.length];
    ctx.fill();

    if (i === winnerIndex && highlight > 0.01) {
      ctx.save();
      ctx.globalAlpha = highlight * 0.55;
      ctx.beginPath();
      ctx.moveTo(R, R);
      ctx.arc(R, R, R - 8, start, end);
      ctx.closePath();
      ctx.fillStyle = "#ffffff";
      ctx.fill();
      ctx.restore();
    }

    ctx.strokeStyle = "rgba(15,17,21,0.4)";
    ctx.lineWidth = 2;
    ctx.stroke();

    ctx.save();
    ctx.translate(R, R);
    ctx.rotate(start + slice / 2);
    ctx.textAlign = "right";
    ctx.textBaseline = "middle";
    ctx.fillStyle = "#14161c";
    const label = currentPool[i].name.length > 17
      ? currentPool[i].name.slice(0, 16) + "…"
      : currentPool[i].name;
    const fontSize = Math.max(13, Math.min(28, 38 - n * 0.6));
    ctx.font = `bold ${fontSize}px system-ui`;
    ctx.fillText(label, R - 30, 0);
    ctx.restore();
  }

  ctx.beginPath();
  ctx.arc(R, R, R - 6, 0, Math.PI * 2);
  ctx.strokeStyle = "rgba(255,255,255,0.06)";
  ctx.lineWidth = 4;
  ctx.stroke();
}

// ================= СИСТЕМА ПРОКРУТКИ =================
// Ключевая идея: угол колеса = spinFrom + (spinTo - spinFrom) * ease(t).
// Указатель находится сверху (угол -90° в системе канваса).
// Сектор i занимает углы [i*slice - 90°, (i+1)*slice - 90°] в системе канваса.
// Чтобы указатель попал в центр сектора winnerIndex, нужно, чтобы
// rotation + (winnerCenter) ≡ -90° (mod 360), где winnerCenter — центр сектора
// в локальных координатах колеса (без учёта поворота).
//
// Но проще: центр сектора i в локальных координатах = i*slice + slice/2 - 90°.
// После поворота колеса на rotation этот центр окажется на угле
// (i*slice + slice/2 - 90° + rotation).
// Нам нужно, чтобы этот угол был равен -90° (верх указателя), т.е.:
//   i*slice + slice/2 - 90° + rotation ≡ -90° (mod 360)
//   rotation ≡ -(i*slice + slice/2) (mod 360)
// Значит, целевой угол колеса:
//   targetMod = ((-(winnerIndex*slice + slice/2)) % 360 + 360) % 360
// Абсолютный целевой угол = текущий оборот + нужное число оборотов + targetMod.

function easeOutQuint(t) { return 1 - Math.pow(1 - t, 5); }

// Комбинированная кривая: быстрый разгон → долгое торможение → мягкая доводка.
// Сделана как сумма: 0.85 * easeOutQuint(t) + 0.15 * easeOutCubic(t),
// что даёт чуть более плавный хвост без overshoot (чтобы не было несовпадений).
function easeOutCubic(t) { return 1 - Math.pow(1 - t, 3); }
function spinEase(t) {
  // t в [0,1]
  return 0.82 * easeOutQuint(t) + 0.18 * easeOutCubic(t);
}

function spin() {
  if (spinning || currentPool.length === 0) return;
  spinning = true;
  $("spinBtn").disabled = true;
  initAudio();
  stageEl.classList.add("spinning");
  highlightTarget = 0;

  const n = currentPool.length;
  const sliceDeg = 360 / n;

  // 1. Выбираем победителя
  winnerIndex = Math.floor(Math.random() * n);

  // 2. Вычисляем целевой угол колеса (по модулю 360)
  // Центр сектора winnerIndex в локальных координатах: winnerIndex*slice + slice/2 - 90
  // Нужно: rotation + center ≡ -90 (mod 360)
  // => rotation ≡ -90 - center = -90 - (winnerIndex*slice + slice/2 - 90) = -(winnerIndex*slice + slice/2)
  const targetMod = ((-(winnerIndex * sliceDeg + sliceDeg / 2)) % 360 + 360) % 360;

  // 3. Текущий угол по модулю
  const currentMod = ((rotation % 360) + 360) % 360;

  // 4. Сколько нужно добавить по модулю, чтобы попасть в targetMod
  let deltaMod = (targetMod - currentMod + 360) % 360;
  // Если deltaMod почти 0 — всё равно добавим полный оборот, чтобы было вращение
  if (deltaMod < 1) deltaMod += 360;

  // 5. Полное число оборотов: 6–9
  const extraTurns = 6 + Math.floor(Math.random() * 4);
  const totalDelta = extraTurns * 360 + deltaMod;

  // 6. Запускаем единую анимацию
  spinFrom = rotation;
  spinTo = rotation + totalDelta;
  spinStart = performance.now();
  spinDuration = 4200 + Math.random() * 600; // 4.2–4.8 с
  lastTickAngle = spinFrom;

  if (spinRaf) cancelAnimationFrame(spinRaf);
  spinRaf = requestAnimationFrame(animateSpin);
}

function animateSpin(now) {
  const t = Math.min(1, (now - spinStart) / spinDuration);
  const eased = spinEase(t);
  rotation = spinFrom + (spinTo - spinFrom) * eased;

  // Тики: каждый пройденный сектор
  const sliceDeg = 360 / currentPool.length;
  const traveled = rotation - lastTickAngle;
  if (traveled >= sliceDeg) {
    const ticks = Math.floor(traveled / sliceDeg);
    lastTickAngle += ticks * sliceDeg;
    // сила тика падает со временем
    const strength = Math.max(0.25, 1 - t * 0.8);
    playTick(strength);
  }

  // Применяем поворот
  wheelCanvas.style.transform = `rotate(${rotation}deg)`;

  // Подсветка (плавно)
  const dt = 1 / 60;
  highlight += (highlightTarget - highlight) * Math.min(1, dt * 6);
  drawWheel();

  if (t < 1) {
    spinRaf = requestAnimationFrame(animateSpin);
  } else {
    // Финализируем: гарантированно ставим точный угол
    rotation = spinTo;
    wheelCanvas.style.transform = `rotate(${rotation}deg)`;
    spinning = false;
    $("spinBtn").disabled = false;
    stageEl.classList.remove("spinning");
    highlightTarget = 1;

    // Проверка: указатель должен смотреть на winnerIndex
    // (можно залогировать для отладки)
    const winner = currentPool[winnerIndex];
    showResult(winner.name);
    addHistory(winner.name);
    playWin();
    burstConfetti();
    drawWheel();
    spinRaf = null;
  }
}

function showResult(name) {
  const el = $("resultValue");
  el.textContent = name;
  el.style.fontSize = "";
  el.classList.remove("pop");
  void el.offsetWidth;
  el.classList.add("pop");
}

function addHistory(name) {
  history.unshift({ mode, name, time: new Date() });
  history = history.slice(0, 8);
  renderHistory();
}

function renderHistory() {
  const box = $("history");
  if (history.length === 0) {
    box.innerHTML = '<div class="empty">Пока пусто</div>';
    return;
  }
  const modeNames = { food: "Еда", movie: "Фильм", trip: "Поездка" };
  box.innerHTML = history.map((h, i) => `
    <div class="history-item" style="animation-delay:${i * 0.04}s">
      <span>${modeNames[h.mode]}</span>
      <strong>${h.name}</strong>
    </div>
  `).join("");
}

// ================= КОНФЕТТИ =================
const confettiCanvas = $("confetti");
const cctx = confettiCanvas.getContext("2d");
let confettiParticles = [];
let confettiRaf = null;

function resizeConfetti() {
  confettiCanvas.width = window.innerWidth;
  confettiCanvas.height = window.innerHeight;
}
resizeConfetti();
window.addEventListener("resize", resizeConfetti);

function burstConfetti() {
  const cx = window.innerWidth / 2;
  const cy = window.innerHeight / 2 - 80;
  const colors = ["#ff6b4a", "#4ad7ff", "#3ddc97", "#ffd166", "#b388ff", "#ff8fab"];
  for (let i = 0; i < 90; i++) {
    const angle = Math.random() * Math.PI * 2;
    const speed = 4 + Math.random() * 9;
    confettiParticles.push({
      x: cx, y: cy,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed - 3,
      size: 4 + Math.random() * 6,
      color: colors[Math.floor(Math.random() * colors.length)],
      rot: Math.random() * Math.PI * 2,
      vr: (Math.random() - 0.5) * 0.4,
      life: 1,
      decay: 0.008 + Math.random() * 0.008,
      shape: Math.random() > 0.5 ? "rect" : "circle"
    });
  }
  if (!confettiRaf) confettiRaf = requestAnimationFrame(drawConfetti);
}

function drawConfetti() {
  cctx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
  let alive = false;
  for (const p of confettiParticles) {
    if (p.life <= 0) continue;
    alive = true;
    p.vy += 0.25;
    p.vx *= 0.99;
    p.x += p.vx;
    p.y += p.vy;
    p.rot += p.vr;
    p.life -= p.decay;

    cctx.save();
    cctx.globalAlpha = Math.max(0, p.life);
    cctx.translate(p.x, p.y);
    cctx.rotate(p.rot);
    cctx.fillStyle = p.color;
    if (p.shape === "rect") {
      cctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.6);
    } else {
      cctx.beginPath();
      cctx.arc(0, 0, p.size / 2, 0, Math.PI * 2);
      cctx.fill();
    }
    cctx.restore();
  }
  confettiParticles = confettiParticles.filter(p => p.life > 0);
  if (alive) {
    confettiRaf = requestAnimationFrame(drawConfetti);
  } else {
    confettiRaf = null;
    cctx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
  }
}

// ================= ПЕРЕКЛЮЧЕНИЕ РЕЖИМОВ =================
$("tabs").addEventListener("click", (e) => {
  const tab = e.target.closest(".tab");
  if (!tab || spinning) return;
  mode = tab.dataset.mode;
  document.querySelectorAll(".tab").forEach(t => t.classList.toggle("active", t === tab));
  rotation = 0;
  wheelCanvas.style.transform = "rotate(0deg)";
  highlight = 0; highlightTarget = 0;
  renderParams();
  updatePool();
  writeURL();
  drawWheel();
});

$("spinBtn").addEventListener("click", spin);

// ================= СТАРТ =================
readURL();
document.querySelectorAll(".tab").forEach(t => t.classList.toggle("active", t.dataset.mode === mode));
renderParams();
updatePool();
writeURL();
drawWheel();
</script>
</body>
</html>
