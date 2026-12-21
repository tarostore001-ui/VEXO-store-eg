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

    .brand { font-size: 1.25rem; font-weight: 800; letter-spacing: 1px; color: var(--gold); }
    .search-row { display: flex; gap: 8px; flex: 1; max-width: 420px; min-width: 180px; }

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

    input:focus, select:focus, textarea:focus { border-color: var(--gold); }

    .btn {
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      font-weight: 700;
      cursor: pointer;
      transition: 0.2s ease;
    }

    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-gold { background: var(--gold); color: #111; }
    .btn-green { background: var(--green); color: #fff; width: 100%; font-size: 1rem; }
    .btn-ghost { background: var(--card-2); color: var(--text); border: 1px solid var(--border); }

    .cart-toggle {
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

    .filters { max-width: 1120px; margin: 14px auto; padding: 0 16px; display: flex; gap: 8px; flex-wrap: wrap; }
    .chip { padding: 7px 14px; border-radius: 999px; border: 1px solid var(--border); background: var(--card); color: var(--text); cursor: pointer; font-size: 0.9rem; }
    .chip.active { background: var(--gold); color: #111; border-color: var(--gold); font-weight: 700; }

    .container { max-width: 1120px; margin: 16px auto 40px; padding: 0 16px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 16px; }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .card img { width: 100%; height: 230px; object-fit: cover; background: var(--card-2); }
    .card-body { padding: 14px; display: flex; flex-direction: column; gap: 8px; flex: 1; }
    .cat { color: var(--gold); font-size: 0.8rem; font-weight: 700; }
    .title { font-size: 1.05rem; font-weight: 700; }
    .price-row { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .price { font-size: 1.1rem; font-weight: 800; color: var(--gold); }
    .old-price { color: var(--muted); text-decoration: line-through; font-size: 0.92rem; }
    .sold-tag { color: var(--danger); font-size: 0.85rem; font-weight: 700; }

    .size-row { display: flex; gap: 6px; flex-wrap: wrap; }
    .size-btn { min-width: 38px; padding: 5px 8px; border-radius: 8px; border: 1px solid var(--border); background: var(--card-2); color: var(--text); cursor: pointer; font-size: 0.82rem; font-weight: 700; }
    .size-btn.active { border-color: var(--gold); background: var(--gold-soft); color: var(--gold); }

    .overlay { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.65); z-index: 60; display: none; }
    .overlay.open { display: block; }

    .drawer {
      position: fixed;
      top: 0;
      left: 0;
      width: min(410px, 100%);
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
    .drawer-head { display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid var(--border); padding-bottom: 10px; }
    .drawer-head h2 { font-size: 1.15rem; color: var(--gold); }

    .cart-item { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding: 10px 0; border-bottom: 1px solid var(--border); font-size: 0.92rem; }
    .qty-box { display: flex; align-items: center; gap: 6px; }
    .qty-box button { width: 28px; height: 28px; border-radius: 7px; border: 1px solid var(--border); background: var(--card-2); color: var(--text); cursor: pointer; }

    .summary { background: var(--card-2); border-radius: 12px; padding: 12px; display: grid; gap: 6px; font-size: 0.95rem; }
    .summary .total { font-size: 1.1rem; font-weight: 800; color: var(--gold); }
    .form-grid { display: grid; gap: 10px; }
    .promo-row { display: flex; gap: 8px; }
    .empty { color: var(--muted); text-align: center; padding: 18px 0; }

    .order-box { background: rgba(22, 163, 74, 0.14); border: 1px solid rgba(22, 163, 74, 0.45); border-radius: 12px; padding: 14px; display: none; gap: 8px; }
    .order-box.show { display: grid; }
    .order-box h3 { color: #4ade80; font-size: 1.05rem; }

    footer { max-width: 1120px; margin: 0 auto 40px; padding: 18px 16px; border-top: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; color: var(--muted); font-size: 0.9rem; }
    .wa-support { color: #4ade80; text-decoration: none; font-weight: 700; border: 1px solid rgba(74, 222, 128, 0.4); padding: 8px 14px; border-radius: 999px; }
  </style>
</head>
<body>
  <header>
    <div class="nav">
      <div class="brand">VEXO STORE</div>
      <div class="search-row">
        <input id="searchInput" type="search" placeholder="ابحث عن منتج..." />
      </div>
      <button type="button" class="cart-toggle" id="openCartBtn">
        <span>السلة</span>
        <span class="badge" id="cartCount">0</span>
      </button>
    </div>
  </header>

  <section class="hero">
    <h1>VEXO STORE</h1>
    <p>اختار مقاسك، أضف للسلة، وأكّد طلبك مباشرة من الموقع.</p>
  </section>

  <div class="filters" id="filters"></div>

  <main class="container">
    <section class="grid" id="productsGrid"></section>
  </main>

  <footer>
    <span>© VEXO STORE — الطلب يتم مباشرة من الموقع.</span>
    <a class="wa-support" href="https://wa.me/201061260225?text=%D9%85%D8%B1%D8%AD%D8%A8%D8%A7%D8%8C%20%D8%B9%D9%86%D8%AF%D9%8A%20%D9%85%D8%B4%D9%83%D9%84%D8%A9%20%D9%81%D9%8A%20%D8%A7%D9%84%D8%B7%D9%84%D8%A8%20%D9%85%D9%86%20%D8%A7%D9%84%D9%85%D9%88%D9%82%D8%B9" target="_blank" rel="noopener">
      واجهت مشكلة؟ تواصل واتساب
    </a>
  </footer>

  <div class="overlay" id="overlay"></div>
  <aside class="drawer" id="cartDrawer" aria-label="سلة الطلبات">
    <div class="drawer-head">
      <h2>سلة الطلبات</h2>
      <button type="button" class="btn btn-ghost" id="closeCartBtn">إغلاق</button>
    </div>

    <div id="cartItems"></div>

    <div class="summary">
      <div>المنتجات: <span id="subtotalText">0 جنيه</span></div>
      <div>الخصم: <span id="discountText">0 جنيه</span></div>
      <div>الشحن: <span id="shippingText">0 جنيه</span></div>
      <div class="total">الإجمالي النهائي: <span id="totalText">0 جنيه</span></div>
    </div>

    <form class="form-grid" id="orderForm">
      <div class="promo-row">
        <input id="promoInput" type="text" placeholder="كود الخصم (مثال: VEXO10)" />
        <button type="button" class="btn btn-ghost" id="applyPromoBtn">تطبيق</button>
      </div>
      <small id="promoMsg" style="color:#4ade80;"></small>

      <input id="customerName" type="text" placeholder="الاسم الكامل" required />
      <input id="customerPhone" type="tel" placeholder="رقم الموبايل" required />
      <select id="governorate">
        <option value="القاهرة|60">القاهرة (60 جنيه)</option>
        <option value="الجيزة|60">الجيزة (60 جنيه)</option>
        <option value="الإسكندرية|80">الإسكندرية (80 جنيه)</option>
        <option value="الدلتا|85">الدلتا (85 جنيه)</option>
        <option value="الصعيد|100">الصعيد (100 جنيه)</option>
      </select>
      <textarea id="address" rows="2" placeholder="العنوان بالتفصيل" required></textarea>
      <button class="btn btn-green" type="submit">تأكيد الطلب من الموقع</button>
    </form>

    <div class="order-box" id="orderBox">
      <h3>تم تسجيل طلبك بنجاح</h3>
      <div id="orderSummaryText"></div>
      <button type="button" class="btn btn-ghost" id="copyOrderBtn">نسخ تفاصيل الطلب</button>
      <a class="wa-support" id="supportWithOrder" target="_blank" rel="noopener" style="text-align:center;">
        لو فيه أي مشكلة في الطلب تواصل واتساب
      </a>
    </div>
  </aside>

  <script>
    const WHATSAPP_NUMBER = "201061260225";

    // ========= عدّل المنتجات والأسعار وحالة النفاد من هنا =========
    const PRODUCTS = [
      {
        id: 1,
        name: "هودي قطن تقيل VEXO",
        category: "هوديز",
        price: 500,
        oldPrice: 1000,
        soldOut: false,
        sizes: ["S", "M", "L", "XL", "XXL"],
        image: "https://images.unsplash.com/photo-1556821840-3a63f95609a7?auto=format&fit=crop&w=800&q=80"
      },
      {
        id: 2,
        name: "تيشيرت أوفرسايز أسود",
        category: "رجالي",
        price: 550,
        oldPrice: 700,
        soldOut: false,
        sizes: ["S", "M", "L", "XL", "XXL"],
        image: "https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=800&q=80"
      },
      {
        id: 3,
        name: "جاكيت كاجوال نسائي عصري",
        category: "نسائي",
        price: 1100,
        oldPrice: 0,
        soldOut: true,
        sizes: ["S", "M", "L", "XL"],
        image: "https://images.unsplash.com/photo-1591047139829-d91aecb6caea?auto=format&fit=crop&w=800&q=80"
      },
      {
        id: 4,
        name: "بنطلون كارجو عملي",
        category: "رجالي",
        price: 750,
        oldPrice: 900,
        soldOut: false,
        sizes: ["M", "L", "XL", "XXL"],
        image: "https://images.unsplash.com/photo-1624378439575-d8705ad7ae80?auto=format&fit=crop&w=800&q=80"
      }
    ];

    // ========= عدّل أقسام المتجر من هنا =========
    const CATEGORIES = ["الكل", "رجالي", "نسائي", "هوديز"];

    // ========= عدّل أكواد الخصم من هنا =========
    const PROMO_CODES = {
      VEXO10: { type: "percent", value: 10 },
      SAVE100: { type: "fixed", value: 100 }
    };

    let activeCategory = "الكل";
    let searchQuery = "";
    let lastOrderText = "";
    let appliedPromo = null;

    const selectedSizes = new Map(PRODUCTS.map(p => [p.id, p.sizes[1] || p.sizes[0]]));
    const cart = new Map();

    const filtersEl = document.getElementById("filters");
    const productsGridEl = document.getElementById("productsGrid");
    const cartItemsEl = document.getElementById("cartItems");
    const cartCountEl = document.getElementById("cartCount");
    const subtotalText = document.getElementById("subtotalText");
    const discountText = document.getElementById("discountText");
    const shippingText = document.getElementById("shippingText");
    const totalText = document.getElementById("totalText");
    const govSelect = document.getElementById("governorate");
    const overlay = document.getElementById("overlay");
    const cartDrawer = document.getElementById("cartDrawer");
    const orderBox = document.getElementById("orderBox");
    const orderSummaryText = document.getElementById("orderSummaryText");
    const supportWithOrder = document.getElementById("supportWithOrder");

    function openCart() { overlay.classList.add("open"); cartDrawer.classList.add("open"); }
    function closeCart() { overlay.classList.remove("open"); cartDrawer.classList.remove("open"); }

    function renderFilters() {
      filtersEl.innerHTML = CATEGORIES.map(cat =>
        `<button type="button" class="chip ${cat === activeCategory ? "active" : ""}" data-cat="${cat}">${cat}</button>`
      ).join("");
    }

    function renderProducts() {
      const list = PRODUCTS.filter(p => {
        const matchCat = activeCategory === "الكل" || p.category === activeCategory;
        const matchSearch = p.name.toLowerCase().includes(searchQuery.toLowerCase());
        return matchCat && matchSearch;
      });

      productsGridEl.innerHTML = list.map(p => {
        const chosen = selectedSizes.get(p.id) || p.sizes[0];
        return `
          <article class="card">
            <img src="${p.image}" alt="${p.name}" loading="lazy" />
            <div class="card-body">
              <span class="cat">${p.category}</span>
              <h3 class="title">${p.name}</h3>
              <div class="price-row">
                <span class="price">${p.price.toLocaleString()} جنيه</span>
                ${p.oldPrice && p.oldPrice > p.price ? `<span class="old-price">${p.oldPrice.toLocaleString()} جنيه</span>` : ""}
                ${p.soldOut ? `<span class="sold-tag">نفدت الكمية</span>` : ""}
              </div>
              <div class="size-row">
                ${p.sizes.map(size => `
                  <button type="button" class="size-btn ${size === chosen ? "active" : ""}" data-id="${p.id}" data-size="${size}" ${p.soldOut ? "disabled" : ""}>${size}</button>
                `).join("")}
              </div>
              <button type="button" class="btn btn-gold add-btn" data-id="${p.id}" ${p.soldOut ? "disabled" : ""}>
                ${p.soldOut ? "غير متوفر حاليًا" : "أضف للسلة"}
              </button>
            </div>
          </article>
        `;
      }).join("") || `<p class="empty">لا توجد منتجات مطابقة.</p>`;
    }

    function addToCart(id) {
      const item = PRODUCTS.find(p => p.id === id);
      if (!item || item.soldOut) return;
      const size = selectedSizes.get(id) || item.sizes[0];
      const key = `${id}-${size}`;
      const current = cart.get(key);
      cart.set(key, { ...item, key, size, qty: current ? current.qty + 1 : 1 });
      orderBox.classList.remove("show");
      renderCart();
    }

    function changeQty(key, delta) {
      const current = cart.get(key);
      if (!current) return;
      const nextQty = current.qty + delta;
      if (nextQty <= 0) cart.delete(key);
      else cart.set(key, { ...current, qty: nextQty });
      renderCart();
    }

    function getShipping() { return Number(govSelect.value.split("|")[1] || 60); }

    function getDiscount(subtotal) {
      if (!appliedPromo || subtotal <= 0) return 0;
      if (appliedPromo.type === "percent") return Math.round(subtotal * (appliedPromo.value / 100));
      return Math.min(appliedPromo.value, subtotal);
    }

    function renderCart() {
      const items = [...cart.values()];
      cartCountEl.textContent = items.reduce((sum, item) => sum + item.qty, 0);

      if (!items.length) {
        cartItemsEl.innerHTML = `<p class="empty">السلة فارغة حاليًا.</p>`;
      } else {
        cartItemsEl.innerHTML = items.map(item => `
          <div class="cart-item">
            <div>
              <div><strong>${item.name}</strong></div>
              <small>المقاس: ${item.size} — ${(item.price * item.qty).toLocaleString()} جنيه</small>
            </div>
            <div class="qty-box">
              <button type="button" class="qty-btn" data-key="${item.key}" data-delta="-1">-</button>
              <span>${item.qty}</span>
              <button type="button" class="qty-btn" data-key="${item.key}" data-delta="1">+</button>
            </div>
          </div>
        `).join("");
      }

      const subtotal = items.reduce((sum, item) => sum + item.price * item.qty, 0);
      const discount = items.length ? getDiscount(subtotal) : 0;
      const shipping = items.length ? getShipping() : 0;
      const total = Math.max(0, subtotal - discount) + shipping;

      subtotalText.textContent = `${subtotal.toLocaleString()} جنيه`;
      discountText.textContent = `${discount.toLocaleString()} جنيه`;
      shippingText.textContent = `${shipping.toLocaleString()} جنيه`;
      totalText.textContent = `${total.toLocaleString()} جنيه`;
    }

    document.getElementById("openCartBtn").addEventListener("click", openCart);
    document.getElementById("closeCartBtn").addEventListener("click", closeCart);
    overlay.addEventListener("click", closeCart);

    document.getElementById("applyPromoBtn").addEventListener("click", () => {
      const code = document.getElementById("promoInput").value.trim().toUpperCase();
      const msg = document.getElementById("promoMsg");
      if (PROMO_CODES[code]) {
        appliedPromo = { code, ...PROMO_CODES[code] };
        msg.style.color = "#4ade80";
        msg.textContent = `تم تطبيق كود الخصم: ${code}`;
      } else {
        appliedPromo = null;
        msg.style.color = "#ef4444";
        msg.textContent = "كود الخصم غير صحيح";
      }
      renderCart();
    });

    filtersEl.addEventListener("click", e => {
      const btn = e.target.closest(".chip");
      if (!btn) return;
      activeCategory = btn.dataset.cat;
      renderFilters();
      renderProducts();
    });

    productsGridEl.addEventListener("click", e => {
      const sizeBtn = e.target.closest(".size-btn");
      if (sizeBtn && !sizeBtn.disabled) {
        selectedSizes.set(Number(sizeBtn.dataset.id), sizeBtn.dataset.size);
        renderProducts();
        return;
      }
      const addBtn = e.target.closest(".add-btn");
      if (addBtn && !addBtn.disabled) addToCart(Number(addBtn.dataset.id));
    });

    cartItemsEl.addEventListener("click", e => {
      const btn = e.target.closest(".qty-btn");
      if (!btn) return;
      changeQty(btn.dataset.key, Number(btn.dataset.delta));
    });

    document.getElementById("searchInput").addEventListener("input", e => {
      searchQuery = e.target.value.trim();
      renderProducts();
    });

    govSelect.addEventListener("change", renderCart);

    document.getElementById("orderForm").addEventListener("submit", e => {
      e.preventDefault();
      const items = [...cart.values()];
      if (!items.length) {
        alert("أضف منتجًا واحدًا على الأقل إلى السلة أولًا.");
        return;
      }

      const name = document.getElementById("customerName").value.trim();
      const phone = document.getElementById("customerPhone").value.trim();
      const [gov, shipCost] = govSelect.value.split("|");
      const address = document.getElementById("address").value.trim();
      const subtotal = items.reduce((sum, item) => sum + item.price * item.qty, 0);
      const discount = getDiscount(subtotal);
      const shipping = Number(shipCost);
      const total = Math.max(0, subtotal - discount) + shipping;
      const orderId = `VX-${Date.now().toString().slice(-6)}`;

      const lines = items
        .map(i => `• ${i.name} (مقاس ${i.size}) × ${i.qty} = ${(i.price * i.qty).toLocaleString()} جنيه`)
        .join("\n");

      lastOrderText =
`رقم الطلب: ${orderId}
الاسم: ${name}
الموبايل: ${phone}
المحافظة: ${gov}
العنوان: ${address}

المنتجات:
${lines}

المنتجات: ${subtotal.toLocaleString()} جنيه
الخصم: ${discount.toLocaleString()} جنيه
الشحن: ${shipping.toLocaleString()} جنيه
الإجمالي النهائي: ${total.toLocaleString()} جنيه`;

      const saved = JSON.parse(localStorage.getItem("vexo_orders") || "[]");
      saved.unshift({ orderId, name, phone, gov, address, items, promo: appliedPromo?.code || null, subtotal, discount, shipping, total, date: new Date().toISOString() });
      localStorage.setItem("vexo_orders", JSON.stringify(saved));

      orderSummaryText.innerText = lastOrderText;
      supportWithOrder.href = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent("عندي مشكلة في الطلب رقم " + orderId)}`;
      orderBox.classList.add("show");

      cart.clear();
      appliedPromo = null;
      document.getElementById("promoMsg").textContent = "";
      renderCart();
      e.target.reset();
    });

    document.getElementById("copyOrderBtn").addEventListener("click", () => {
      if (!lastOrderText) return;
      navigator.clipboard.writeText(lastOrderText).then(() => alert("تم نسخ تفاصيل الطلب"));
    });

    renderFilters();
    renderProducts();
    renderCart();
  </script>
</body>
</html>
