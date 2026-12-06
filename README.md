<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0B0B14">
<meta name="description" content="MLBB Message — сообщество игроков Mobile Legends">
<title>MLBB Message</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
  :root {
    --bg: #0B0B14;
    --panel: #15122B;
    --panel-2: #1C1838;
    --border: rgba(255,255,255,0.06);
    --accent: #7B2CBF;
    --accent-2: #9D4EDD;
    --accent-glow: rgba(123,44,191,0.45);
    --text: #FFFFFF;
    --text-muted: #A0A0B0;
    --success: #2ECC71;
    --warning: #F39C12;
    --radius: 16px;
    --gap: 16px;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: 'Inter', system-ui, sans-serif;
    background: radial-gradient(circle at 20% 0%, #1a0b2e 0%, var(--bg) 55%);
    color: var(--text);
    min-height: 100vh;
    padding: 20px;
  }
  a { color: inherit; text-decoration: none; }
  ul { list-style: none; }
  button { font-family: inherit; cursor: pointer; border: none; background: none; color: inherit; }

  .app {
    display: grid;
    grid-template-columns: 260px 1fr 320px;
    gap: var(--gap);
    max-width: 1440px;
    margin: 0 auto;
    align-items: start;
  }
  .panel {
    background: linear-gradient(180deg, var(--panel) 0%, var(--panel-2) 100%);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 16px;
  }
  .btn {
    display: inline-flex; align-items: center; justify-content: center; gap: 8px;
    padding: 10px 18px; border-radius: 12px; font-weight: 600; font-size: 14px; transition: 0.2s;
  }
  .btn--primary {
    background: linear-gradient(135deg, var(--accent), var(--accent-2));
    color: #fff; box-shadow: 0 6px 20px var(--accent-glow);
  }
  .btn--primary:hover { filter: brightness(1.15); transform: translateY(-1px); }
  .btn--outline { border: 1px solid var(--accent-2); color: var(--accent-2); }
  .btn--outline:hover { background: rgba(157,78,221,0.12); }
  .badge {
    display: inline-flex; align-items: center; justify-content: center;
    min-width: 20px; height: 20px; padding: 0 6px; border-radius: 10px;
    font-size: 11px; font-weight: 700; background: #E74C3C; color: #fff;
  }
  .badge--new { background: var(--accent-2); font-size: 10px; letter-spacing: 0.5px; }

  /* ===== САЙДБАР ===== */
  .sidebar {
    position: sticky; top: 20px; display: flex; flex-direction: column; gap: 20px;
    height: calc(100vh - 40px); overflow-y: auto; padding-right: 4px;
  }
  .sidebar::-webkit-scrollbar { width: 4px; }
  .sidebar::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 4px; }
  .logo { display: flex; flex-direction: column; gap: 4px; padding: 8px 4px; }
  .logo__mark {
    width: 44px; height: 44px; border-radius: 12px;
    background: linear-gradient(135deg, var(--accent), var(--accent-2));
    display: flex; align-items: center; justify-content: center;
    font-size: 22px; box-shadow: 0 4px 16px var(--accent-glow);
  }
  .logo__title { font-size: 18px; font-weight: 800; margin-top: 8px; }
  .logo__sub { font-size: 12px; color: var(--text-muted); }
  .nav { display: flex; flex-direction: column; gap: 4px; }
  .nav__item {
    display: flex; align-items: center; gap: 12px; padding: 11px 12px;
    border-radius: 12px; font-size: 14px; font-weight: 500; color: var(--text-muted);
    transition: 0.2s; cursor: pointer;
  }
  .nav__item:hover { background: rgba(255,255,255,0.05); color: #fff; }
  .nav__item--active {
    background: linear-gradient(90deg, rgba(123,44,191,0.35), rgba(157,78,221,0.1));
    color: #fff; box-shadow: inset 2px 0 0 var(--accent-2);
  }
  .nav__item .badge { margin-left: auto; }
  .promo {
    margin-top: auto; border-radius: var(--radius); padding: 16px;
    background:
      linear-gradient(180deg, rgba(123,44,191,0.15), rgba(21,18,43,0.9)),
      url('https://images.unsplash.com/photo-1542751371-adc38448a05e?w=400') center/cover;
  }
  .promo h3 { font-size: 15px; margin-bottom: 6px; }
  .promo p { font-size: 12px; color: var(--text-muted); margin-bottom: 12px; }
  .promo .btn { width: 100%; }

  /* ===== ОСНОВНАЯ ЧАСТЬ ===== */
  .main { display: flex; flex-direction: column; gap: var(--gap); }
  .page { display: none; flex-direction: column; gap: var(--gap); }
  .page--active { display: flex; }
  .placeholder { text-align: center; padding: 60px 20px; color: var(--text-muted); }
  .placeholder h2 { color: #fff; margin-bottom: 8px; font-size: 20px; }

  .hero {
    border-radius: var(--radius); padding: 28px;
    background:
      linear-gradient(90deg, rgba(11,11,20,0.95) 20%, rgba(11,11,20,0.3) 100%),
      url('https://images.unsplash.com/photo-1538481199705-c710c4e965fc?w=1200') center/cover;
    border: 1px solid var(--border);
  }
  .hero h1 { font-size: 28px; font-weight: 800; margin-bottom: 6px; }
  .hero p { color: var(--text-muted); margin-bottom: 18px; }
  .hero__features { display: flex; gap: 18px; flex-wrap: wrap; font-size: 12px; color: var(--text-muted); }
  .hero__features li { display: flex; align-items: center; gap: 6px; }
  .hero__features li::before { content: '✔'; color: var(--accent-2); }

  .cta {
    display: flex; align-items: center; justify-content: space-between; gap: 16px;
    border-radius: var(--radius); padding: 18px 22px;
    background: linear-gradient(90deg, rgba(123,44,191,0.4), rgba(157,78,221,0.15));
    border: 1px solid rgba(157,78,221,0.3);
  }
  .cta h2 { font-size: 18px; margin-bottom: 2px; }
  .cta p { font-size: 13px; color: var(--text-muted); }

  .filters { display: flex; gap: 8px; flex-wrap: wrap; }
  .filter {
    padding: 8px 16px; border-radius: 20px; font-size: 13px; font-weight: 500;
    color: var(--text-muted); border: 1px solid var(--border); transition: 0.2s;
  }
  .filter:hover { color: #fff; border-color: var(--accent-2); }
  .filter--active {
    background: linear-gradient(135deg, var(--accent), var(--accent-2));
    color: #fff; border-color: transparent;
  }

  .players { display: flex; flex-direction: column; gap: 12px; }
  .player-card {
    display: grid; grid-template-columns: 56px 1fr auto; gap: 14px; align-items: center;
    padding: 16px; border-radius: var(--radius);
    background: linear-gradient(180deg, var(--panel), var(--panel-2));
    border: 1px solid var(--border); transition: 0.2s;
  }
  .player-card:hover { border-color: rgba(157,78,221,0.5); transform: translateY(-1px); }
  .player-card__avatar {
    width: 56px; height: 56px; border-radius: 50%; object-fit: cover;
    border: 2px solid var(--accent-2); background: var(--panel-2);
  }
  .player-card__info h3 { font-size: 15px; margin-bottom: 3px; }
  .player-card__meta { font-size: 12px; color: var(--text-muted); margin-bottom: 6px; }
  .player-card__desc { font-size: 13px; margin-bottom: 3px; }
  .player-card__roles { font-size: 12px; color: var(--text-muted); }
  .player-card__side { display: flex; flex-direction: column; align-items: flex-end; gap: 8px; }
  .player-card__count {
    font-size: 12px; font-weight: 700; padding: 4px 10px; border-radius: 10px;
    background: rgba(46,204,113,0.15); color: var(--success);
  }
  .player-card__side .btn { font-size: 13px; padding: 8px 14px; }

  .insight-banner {
    display: flex; align-items: center; justify-content: space-between; gap: 16px;
    padding: 18px 22px; border-radius: var(--radius);
    background: linear-gradient(90deg, rgba(123,44,191,0.35), rgba(21,18,43,0.9));
    border: 1px solid rgba(157,78,221,0.3);
  }
  .insight-banner h3 { font-size: 16px; display: flex; align-items: center; gap: 8px; }
  .insight-banner p { font-size: 13px; color: var(--text-muted); }

  /* ===== ПРАВАЯ ПАНЕЛЬ ===== */
  .rightbar { display: flex; flex-direction: column; gap: var(--gap); position: sticky; top: 20px; }
  .profile-card { text-align: center; padding: 20px; }
  .profile-card__avatar {
    width: 88px; height: 88px; border-radius: 50%; object-fit: cover;
    border: 3px solid var(--accent-2); box-shadow: 0 0 24px var(--accent-glow);
    margin-bottom: 12px; background: var(--panel-2);
  }
  .profile-card h3 { font-size: 16px; }
  .profile-card__rank { font-size: 12px; color: var(--accent-2); margin-top: 4px; }
  .profile-card__stars { font-size: 13px; margin-top: 6px; color: #F1C40F; }

  .insight h3 { font-size: 15px; margin-bottom: 12px; }
  .radar-chart { height: 200px; margin-bottom: 12px; position: relative; }
  .insight .btn { width: 100%; margin-bottom: 16px; }
  .strengths h4, .weaknesses h4 {
    font-size: 12px; color: var(--text-muted); margin-bottom: 8px;
    text-transform: uppercase; letter-spacing: 0.5px;
  }
  .strengths ul, .weaknesses ul { display: flex; flex-direction: column; gap: 6px; font-size: 13px; }
  .strengths li::before { content: '✔ '; color: var(--success); }
  .weaknesses li::before { content: '! '; color: var(--warning); }

  .tournament {
    text-align: center; padding: 20px;
    background:
      linear-gradient(180deg, rgba(123,44,191,0.25), rgba(21,18,43,0.95)),
      url('https://images.unsplash.com/photo-1511512578047-dfb367046420?w=400') center/cover;
  }
  .tournament h3 { font-size: 16px; margin-bottom: 6px; }
  .tournament p { font-size: 12px; color: var(--text-muted); }
  .tournament__timer { margin-top: 10px; font-size: 14px; font-weight: 700; color: #F1C40F; }

  .bottom-nav { display: none; }

  @media (max-width: 1100px) {
    .app { grid-template-columns: 220px 1fr; }
    .rightbar { display: none; }
  }
  @media (max-width: 768px) {
    body { padding: 12px 12px 80px; }
    .app { grid-template-columns: 1fr; }
    .sidebar { display: none; }
    .hero { padding: 20px; }
    .hero h1 { font-size: 22px; }
    .player-card { grid-template-columns: 48px 1fr; }
    .player-card__side {
      grid-column: 1 / -1; flex-direction: row;
      justify-content: space-between; align-items: center;
    }
    .cta, .insight-banner { flex-direction: column; align-items: flex-start; }
    .cta .btn, .insight-banner .btn { width: 100%; }
    .bottom-nav {
      display: flex; position: fixed; bottom: 0; left: 0; right: 0; height: 68px;
      background: rgba(21,18,43,0.95); backdrop-filter: blur(12px);
      border-top: 1px solid var(--border); justify-content: space-around;
      align-items: center; z-index: 100;
    }
    .bottom-nav__item {
      display: flex; flex-direction: column; align-items: center; gap: 3px;
      font-size: 10px; color: var(--text-muted); padding: 6px 10px; cursor: pointer;
    }
    .bottom-nav__item--active { color: var(--accent-2); }
    .bottom-nav__item--fab {
      width: 48px; height: 48px; border-radius: 50%;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #fff; font-size: 24px; justify-content: center;
      box-shadow: 0 6px 20px var(--accent-glow); transform: translateY(-10px);
    }
  }
</style>
</head>
<body>

<div class="app">

  <!-- ЛЕВЫЙ САЙДБАР -->
  <aside class="sidebar">
    <div class="logo">
      <div class="logo__mark">⚔️</div>
      <div class="logo__title">MLBB Message</div>
      <div class="logo__sub">Play • Connect • Grow</div>
    </div>

    <nav class="nav">
      <a class="nav__item nav__item--active" data-page="home">🏠 Главная</a>
      <a class="nav__item" data-page="search">⚔️ Поиск напарников</a>
      <a class="nav__item" data-page="communities">👥 Сообщества</a>
      <a class="nav__item" data-page="chats">💬 Чаты <span class="badge">12</span></a>
      <a class="nav__item" data-page="profile">👤 Профиль</a>
      <a class="nav__item" data-page="insight">📊 Player Insight <span class="badge badge--new">NEW</span></a>
      <a class="nav__item" data-page="shop">🛍️ Магазин</a>
      <a class="nav__item" data-page="settings">⚙️ Настройки</a>
    </nav>

    <div class="promo">
      <h3>Пройди тест Player Insight!</h3>
      <p>Узнай свой стиль игры и получи советы</p>
      <button class="btn btn--primary" data-page="insight">Пройти →</button>
    </div>
  </aside>

  <!-- ЦЕНТР -->
  <main class="main">

    <!-- СТРАНИЦА: ГЛАВНАЯ -->
    <section class="page page--active" id="page-home">
      <section class="hero">
        <h1>MLBB Message</h1>
        <p>Твоё сообщество в мире Mobile Legends!</p>
        <ul class="hero__features">
          <li>Безопасно</li>
          <li>Активное сообщество</li>
          <li>Быстрый поиск команды</li>
        </ul>
      </section>

      <section class="cta">
        <div>
          <h2>Поиск напарников</h2>
          <p>Найди команду для следующего матча!</p>
        </div>
        <button class="btn btn--primary" data-page="search">Создать заявку →</button>
      </section>

      <div class="filters">
        <button class="filter filter--active" data-filter="all">Все</button>
        <button class="filter" data-filter="classic">Классика</button>
        <button class="filter" data-filter="rating">Рейтинг</button>
        <button class="filter" data-filter="fast">Быстрая игра</button>
        <button class="filter" data-filter="tournament">Турнир</button>
      </div>

      <section class="players">
        <article class="player-card" data-type="rating">
          <img class="player-card__avatar" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' fill='%237B2CBF'/%3E%3Ctext x='50' y='62' font-size='44' text-anchor='middle' fill='white' font-family='Arial'%3ESK%3C/text%3E%3C/svg%3E" alt="ShadowKiller">
          <div class="player-card__info">
            <h3>ShadowKiller 👑</h3>
            <p class="player-card__meta">Мифическая слава • 🇷🇺 Россия • 2 мин. назад</p>
            <p class="player-card__desc">Ищу команду на 2 катки</p>
            <p class="player-card__roles">Роли: Jungler / Mid • Без токсичности ♡</p>
          </div>
          <div class="player-card__side">
            <span class="player-card__count">2/5</span>
            <button class="btn btn--primary">Присоединиться</button>
          </div>
        </article>

        <article class="player-card" data-type="classic">
          <img class="player-card__avatar" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' fill='%239D4EDD'/%3E%3Ctext x='50' y='62' font-size='44' text-anchor='middle' fill='white' font-family='Arial'%3ESM%3C/text%3E%3C/svg%3E" alt="SakuraMLBB">
          <div class="player-card__info">
            <h3>SakuraMLBB</h3>
            <p class="player-card__meta">Мифическая • 🇷🇺 Россия • 3 мин. назад</p>
            <p class="player-card__desc">Собираем команду на рейтинг</p>
            <p class="player-card__roles">Роли: Gold / Roam • Rank: 100+ ⭐</p>
          </div>
          <div class="player-card__side">
            <span class="player-card__count">3/5</span>
            <button class="btn btn--primary">Присоединиться</button>
          </div>
        </article>

        <article class="player-card" data-type="fast">
          <img class="player-card__avatar" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' fill='%235B2CBF'/%3E%3Ctext x='50' y='62' font-size='44' text-anchor='middle' fill='white' font-family='Arial'%3ERQ%3C/text%3E%3C/svg%3E" alt="RageQuit">
          <div class="player-card__info">
            <h3>RageQuit</h3>
            <p class="player-card__meta">Легенда • 🇷🇺 Россия • 5 мин. назад</p>
            <p class="player-card__desc">Ищу напарника для игры в кайф 😎</p>
            <p class="player-card__roles">Роли: EXP / Jungle • 1-2 катки</p>
          </div>
          <div class="player-card__side">
            <span class="player-card__count">1/2</span>
            <button class="btn btn--primary">Присоединиться</button>
          </div>
        </article>
      </section>

      <section class="insight-banner">
        <div>
          <h3>Player Insight <span class="badge badge--new">NEW</span></h3>
          <p>Пройди тест и узнай свой игровой стиль!</p>
        </div>
        <button class="btn btn--primary" data-page="insight">Пройти тест →</button>
      </section>
    </section>

    <!-- СТРАНИЦА: ПОИСК -->
    <section class="page" id="page-search">
      <section class="cta">
        <div>
          <h2>Поиск напарников</h2>
          <p>Найди команду для следующего матча!</p>
        </div>
        <button class="btn btn--primary">Создать заявку →</button>
      </section>

      <div class="filters">
        <button class="filter filter--active" data-filter="all">Все</button>
        <button class="filter" data-filter="classic">Классика</button>
        <button class="filter" data-filter="rating">Рейтинг</button>
        <button class="filter" data-filter="fast">Быстрая игра</button>
        <button class="filter" data-filter="tournament">Турнир</button>
      </div>

      <section class="players">
        <article class="player-card" data-type="tournament">
          <img class="player-card__avatar" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' fill='%233A1A7A'/%3E%3Ctext x='50' y='62' font-size='40' text-anchor='middle' fill='white' font-family='Arial'%3EPX%3C/text%3E%3C/svg%3E" alt="ProPlayer">
          <div class="player-card__info">
            <h3>ProPlayer_X</h3>
            <p class="player-card__meta">Мифическая слава • 🇷🇺 Россия • 1 мин. назад</p>
            <p class="player-card__desc">Ищу команду на турнир</p>
            <p class="player-card__roles">Роли: Mid / Gold</p>
          </div>
          <div class="player-card__side">
            <span class="player-card__count">4/5</span>
            <button class="btn btn--primary">Присоединиться</button>
          </div>
        </article>
        <article class="player-card" data-type="rating">
          <img class="player-card__avatar" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' fill='%234B0082'/%3E%3Ctext x='50' y='62' font-size='44' text-anchor='middle' fill='white' font-family='Arial'%3ENO%3C/text%3E%3C/svg%3E" alt="NightOwl">
          <div class="player-card__info">
            <h3>NightOwl</h3>
            <p class="player-card__meta">Легенда • 🇷🇺 Россия • 6 мин. назад</p>
            <p class="player-card__desc">Ищу команду на рейтинг</p>
            <p class="player-card__roles">Роли: Roam / EXP</p>
          </div>
          <div class="player-card__side">
            <span class="player-card__count">2/5</span>
            <button class="btn btn--primary">Присоединиться</button>
          </div>
        </article>
      </section>
    </section>

    <!-- ЗАГЛУШКИ -->
    <section class="page" id="page-communities">
      <div class="placeholder"><h2>👥 Сообщества</h2><p>Здесь будут сообщества и группы игроков.</p></div>
    </section>
    <section class="page" id="page-chats">
      <div class="placeholder"><h2>💬 Чаты</h2><p>Здесь будут ваши переписки.</p></div>
    </section>
    <section class="page" id="page-profile">
      <div class="placeholder"><h2>👤 Профиль</h2><p>Здесь будет ваш профиль и статистика.</p></div>
    </section>
    <section class="page" id="page-insight">
      <div class="placeholder"><h2>📊 Player Insight</h2><p>Пройдите тест, чтобы узнать свой стиль игры.</p></div>
    </section>
    <section class="page" id="page-shop">
      <div class="placeholder"><h2>🛍️ Магазин</h2><p>Здесь будут товары и услуги.</p></div>
    </section>
    <section class="page" id="page-settings">
      <div class="placeholder"><h2>⚙️ Настройки</h2><p>Здесь будут настройки аккаунта.</p></div>
    </section>

  </main>

  <!-- ПРАВАЯ ПАНЕЛЬ -->
  <aside class="rightbar">
    <div class="panel profile-card">
      <img class="profile-card__avatar" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' fill='%237B2CBF'/%3E%3Ctext x='50' y='62' font-size='40' text-anchor='middle' fill='white' font-family='Arial'%3EHB%3C/text%3E%3C/svg%3E" alt="HEBIDS">
      <h3>HEBIDS 👑</h3>
      <p class="profile-card__rank">Мифическая слава</p>
      <p class="profile-card__stars">⭐ 102</p>
    </div>

    <div class="panel insight">
      <h3>📊 Player Insight</h3>
      <div class="radar-chart">
        <canvas id="radarChart"></canvas>
      </div>
      <button class="btn btn--outline" data-page="insight">Подробнее →</button>

      <div class="strengths">
        <h4>Твои сильные стороны</h4>
        <ul>
          <li>Инициативность</li>
          <li>Адаптация</li>
          <li>Командное мышление</li>
        </ul>
      </div>

      <div class="weaknesses">
        <h4>Тебе стоит поработать</h4>
        <ul>
          <li>Рискованные решения</li>
          <li>Контроль темпа</li>
        </ul>
      </div>
    </div>

    <div class="panel tournament">
      <h3>MLBB Турнир</h3>
      <p>Присоединяйся и выигрывай!</p>
      <p class="tournament__timer">До начала: 2д 14ч 42м</p>
    </div>
  </aside>

</div>

<!-- НИЖНЯЯ НАВИГАЦИЯ -->
<nav class="bottom-nav">
  <a class="bottom-nav__item bottom-nav__item--active" data-page="home">🏠<span>Главная</span></a>
  <a class="bottom-nav__item" data-page="communities">👥<span>Сообщества</span></a>
  <a class="bottom-nav__item bottom-nav__item--fab" data-page="search">+</a>
  <a class="bottom-nav__item" data-page="chats">🔔<span>Уведомления</span></a>
  <a class="bottom-nav__item" data-page="profile">👤<span>Профиль</span></a>
</nav>

<script>
  // ===== ПЕРЕКЛЮЧЕНИЕ СТРАНИЦ =====
  const pages = document.querySelectorAll('.page');
  const navItems = document.querySelectorAll('[data-page]');

  function showPage(name) {
    pages.forEach(p => p.classList.remove('page--active'));
    const target = document.getElementById('page-' + name);
    if (target) target.classList.add('page--active');

    document.querySelectorAll('.nav__item, .bottom-nav__item').forEach(el => {
      el.classList.toggle('nav__item--active', el.dataset.page === name);
      el.classList.toggle('bottom-nav__item--active', el.dataset.page === name);
    });

    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  navItems.forEach(item => {
    item.addEventListener('click', (e) => {
      e.preventDefault();
      const page = item.dataset.page;
      if (page) showPage(page);
    });
  });

  // ===== ФИЛЬТРЫ =====
  document.querySelectorAll('.filters').forEach(group => {
    group.addEventListener('click', (e) => {
      const btn = e.target.closest('.filter');
      if (!btn) return;

      group.querySelectorAll('.filter').forEach(f => f.classList.remove('filter--active'));
      btn.classList.add('filter--active');

      const type = btn.dataset.filter;
      const page = btn.closest('.page');
      const cards = page.querySelectorAll('.player-card');

      cards.forEach(card => {
        const show = type === 'all' || card.dataset.type === type;
        card.style.display = show ? '' : 'none';
      });
    });
  });

  // ===== ГРАФИК (с защитой от отсутствия Chart.js) =====
  (function initChart() {
    const canvas = document.getElementById('radarChart');
    if (!canvas) return;

    if (typeof Chart === 'undefined') {
      // Chart.js не загрузился — показываем заглушку
      canvas.parentElement.innerHTML =
        '<div style="display:flex;align-items:center;justify-content:center;height:100%;color:#A0A0B0;font-size:12px;text-align:center;padding:10px;">График недоступен<br>(нет подключения к интернету)</div>';
      return;
    }

    const ctx = canvas.getContext('2d');
    new Chart(ctx, {
      type: 'radar',
      data: {
        labels: ['Фарм', 'Агрессия', 'Адаптация', 'Командная игра', 'Стратегия'],
        datasets: [{
          label: 'Player Insight',
          data: [75, 85, 80, 90, 70],
          backgroundColor: 'rgba(157, 78, 221, 0.25)',
          borderColor: '#9D4EDD',
          borderWidth: 2,
          pointBackgroundColor: '#9D4EDD',
          pointBorderColor: '#fff',
          pointRadius: 3
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: { legend: { display: false } },
        scales: {
          r: {
            angleLines: { color: 'rgba(255,255,255,0.08)' },
            grid: { color: 'rgba(255,255,255,0.08)' },
            pointLabels: { color: '#A0A0B0', font: { size: 10 } },
            ticks: { display: false },
            suggestedMin: 0,
            suggestedMax: 100
          }
        }
      }
    });
  })();
</script>
</body>
</html>
