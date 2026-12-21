<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VEXO STORE — متجر أزياء</title>
  <style>
    :root {
      --bg: #0c0c0f;
      --card: #15151a;
      --card-2: #1c1c24;
      --gold: #d4af37;
      --gold-soft: rgba(212, 175, 55, 0.16);
      --text: #f5f5f7;
      --muted: #a1a1aa;
      --border: rgba(255, 255, 255, 0.1);
      --green: #16a34a;
      --danger: #ef4444;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 40;
      background: rgba(12, 12, 15, 0.94);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav {
      max-width: 1120px;
      margin: auto;
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .brand {
      font-size: 1.25rem;
      font-weight: 800;
      letter-spacing: 1px;
      color: var(--gold);
    }

    .search-row {
      display: flex;
      gap: 8px;
      flex: 1;
      max-width: 420px;
      min-width: 180px;
    }

    input, select, textarea {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--card-2);
      color: var(--text);
      font-size: 0.95rem;
      outline: none;
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--gold);
    }

    .btn {
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      font-weight: 700;
      cursor: pointer;
      transition: 0.2s ease;
    }

    .btn-gold { background: var(--gold); color: #111; }
    .btn-gold:hover { opacity: 0.92; }

    .btn-green { background: var(--green); color: #fff; width: 100%; font-size: 1rem; }
    .btn-ghost {
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .cart-toggle {
      position: relative;
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--gold-soft);
      border-radius: 999px;
      padding: 9px 14px;
      font-weight: 700;
      cursor: pointer;
    }

    .badge {
      background: var(--gold);
      color: #111;
      min-width: 24px;
      height: 24px;
      padding: 0 6px;
      border-radius: 999px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 0.85rem;
      font-weight: 800;
    }

    .hero {
      max-width: 1120px;
      margin: 20px auto 10px;
      padding: 24px 20px;
      border-radius: 18px;
      background: linear-gradient(135deg, #17171f 0%, #0f0f13 100%);
      border: 1px solid var(--gold-soft);
    }

    .hero h1 { font-size: 1.65rem; color: var(--gold); margin-bottom: 6px; }
    .hero p { color: var(--muted); }

    .filters {
      max-width: 1120px;
      margin: 14px auto;
      padding: 0 16px;
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .chip {
      padding: 7px 14px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      cursor: pointer;
      font-size: 0.9rem;
    }

    .chip.active {
      background: var(--gold);
      color: #111;
      border-color: var(--gold);
      font-weight: 700;
    }

    .container {
      max-width: 1120px;
      margin: 16px auto 40px;
      padding: 0 16px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
      gap: 16px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .card img {
      width: 100%;
      height: 230px;
      object-fit: cover;
      background: var(--card-2);
    }

    .card-body {
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      flex: 1;
    }

    .cat { color: var(--gold); font-size: 0.8rem; font-weight: 700; }
    .title { font-size: 1.05rem; font-weight: 700; }
    .price { font-size: 1.1rem; font-weight: 800; color: var(--gold); }

    .size-row {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      margin-top: 2px;
    }

    .size-btn {
      min-width: 38px;
      padding: 5px 8px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--card-2);
      color: var(--text);
      cursor: pointer;
      font-size: 0.82rem;
      font-weight: 700;
    }

    .size-btn.active {
      border-color: var(--gold);
      background: var(--gold-soft);
      color: var(--gold);
    }

    /* Drawer Cart */
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.65);
      z-index: 60;
      display: none;
    }

    .overlay.open { display: block; }

    .drawer {
      position: fixed;
      top: 0;
      left: 0;
      width: min(400px, 100%);
      height: 100vh;
      background: var(--card);
      border-right: 1px solid var(--border);
      z-index: 70;
      padding: 18px;
      overflow-y: auto;
      transform: translateX(-100%);
      transition: transform 0.25s ease;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .drawer.open { transform: translateX(0); }

    .drawer-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
    }

    .drawer-head h2 { font-size: 1.15rem; color: var(--gold); }

    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      padding: 10px
