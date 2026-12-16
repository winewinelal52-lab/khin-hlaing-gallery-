# khin-hlaing-gallery-[Uploading code_artifact (1).html…]()
<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ခင်လှိုင်တို့အဖွဲ့ - ဖျော်ဖြေရေးနှင့် ပွဲငှားရမ်းမှု</title>
  <style>
    :root {
      --bg: #0c0d12;
      --card: #161822;
      --card-2: #1d202e;
      --accent: #f5b700;
      --accent-2: #e63946;
      --success: #2ec4b6;
      --text: #f8f9fa;
      --muted: #a0a6b8;
      --border: rgba(255, 255, 255, 0.1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Inter", system-ui, -apple-system, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
      overflow-x: hidden;
    }

    header {
      background: linear-gradient(135deg, #1b1528, #11131d);
      border-bottom: 1px solid var(--border);
      padding: 16px 24px;
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 50;
    }

    .brand h1 {
      font-size: 1.25rem;
      color: var(--accent);
    }

    .brand p {
      font-size: 0.86rem;
      color: var(--muted);
    }

    .header-actions {
      display: flex;
      gap: 10px;
      align-items: center;
      flex-wrap: wrap;
    }

    .btn {
      padding: 9px 15px;
      border-radius: 8px;
      border: none;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9rem;
      transition: 0.2s;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
    }

    .btn-gold {
      background: var(--accent);
      color: #111;
    }

    .btn-gold:hover {
      filter: brightness(1.08);
    }

    .btn-outline {
      background: transparent;
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-outline:hover {
      background: rgba(255, 255, 255, 0.06);
    }

    .btn-danger {
      background: var(--accent-2);
      color: #fff;
    }

    .btn-sm {
      padding: 6px 10px;
      font-size: 0.8rem;
    }

    .container {
      max-width: 1200px;
      margin: 24px auto;
      padding: 0 20px;
    }

    .nav-tabs {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 20px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 12px;
    }

    .tab-btn {
      padding: 10px 18px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--muted);
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
    }

    .tab-btn.active {
      background: var(--accent);
      color: #111;
      border-color: var(--accent);
    }

    .toast-msg {
      display: none;
      background: rgba(46, 196, 182, 0.14);
      border: 1px solid var(--success);
      color: #c7fff9;
      padding: 12px 16px;
      border-radius: 10px;
      margin-bottom: 18px;
      font-size: 0.9rem;
    }

    .toast-msg.show {
      display: block;
    }

    .filters {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 20px;
    }

    .chip {
      padding: 7px 14px;
      border-radius: 999px;
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--muted);
      cursor: pointer;
      font-size: 0.85rem;
    }

    .chip.active {
      background: var(--accent);
      color: #111;
      font-weight: 700;
      border-color: var(--accent);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 18px;
    }

    .photo-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .photo-card img {
      width: 100%;
      aspect-ratio: 16 / 9;
      object-fit: cover;
      cursor: pointer;
      display: block;
      background: #10121a;
    }

    .photo-meta {
      padding: 12px 14px;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
    }

    .photo-title {
      font-weight: 600;
      font-size: 0.95rem;
    }

    .photo-cat {
      font-size: 0.78rem;
      color: var(--accent);
    }

    .admin-controls {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      margin-top: 6px;
    }

    /* Booking Section */
    .booking-layout {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 22px;
      align-items: start;
    }

    .panel-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
    }

    .panel-card h2 {
      font-size: 1.15rem;
      color: var(--accent);
      margin-bottom: 10px;
    }

    .pkg-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
      margin-top: 14px;
    }

    .pkg-item {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px;
    }

    .pkg-item h3 {
      font-size: 0.98rem;
      color: #fff;
      margin-bottom: 4px;
    }

    .pkg-item p {
      font-size: 0.85rem;
      color: var(--muted);
    }

    .form-grid {
      display: grid;
      gap: 12px;
      margin-top: 12px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .field label {
      font-size: 0.85rem;
      color: var(--muted);
    }

    .field input,
    .field select,
    .field textarea {
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #0c0d12;
      color: var(--text);
      font-size: 0.9rem;
    }

    .booking-summary {
      display: none;
      margin-top: 16px;
      padding: 14px;
      border-radius: 10px;
      background: rgba(245, 183, 0, 0.1);
      border: 1px solid rgba(245, 183, 0, 0.45);
      font-size: 0.88rem;
    }

    .booking-summary.show {
      display: block;
    }

    /* Admin Panel */
    .admin-panel {
      display: none;
      background: #131622;
      border: 1px solid var(--accent);
      border-radius: 14px;
      padding: 20px;
      margin-bottom: 24px;
    }

    .admin-panel.open {
      display: block;
    }

    .admin-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 16px;
      margin-top: 14px;
    }

    .inquiries-box {
      margin-top: 20px;
      border-top: 1px solid var(--border);
      padding-top: 16px;
    }

    .inquiry-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px 14px;
      margin-top: 10px;
      font-size: 0.86rem;
      display: flex;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    /* Lightbox */
    .modal {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.88);
      z-index: 100;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .modal.open {
      display: flex;
    }

    .modal-box {
      max-width: 900px;
      width: 100%;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
    }

    .modal-box img {
      width: 100%;
      max-height: 75vh;
      object-fit: contain;
      background: #000;
      display: block;
    }

    .modal-bar {
      padding: 14px 18px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    footer {
      text-align: center;
      padding: 28px 16px;
      color: var(--muted);
      font-size: 0.9rem;
      border-top: 1px solid var(--border);
      margin-top: 40px;
    }

    footer a {
      color: var(--accent);
      text-decoration: none;
      font-weight: 600;
    }
  </style>
</head>
<body>

  <header>
    <div class="brand">
      <h1 id="siteTitle">ခင်လှိုင်တို့အဖွဲ့ - ဖျော်ဖြေရေးနှင့် ပွဲငှားရမ်းမှု</h1>
      <p>ဆက်သွယ်ရန် ဖုန်းနံပါတ်: <strong id="headerPhone">751790683</strong></p>
    </div>
    <div class="header-actions">
      <a id="callLink" href="tel:751790683" class="btn btn-gold">📞 ဖုန်းခေါ်ရန်</a>
      <button id="toggleAdminBtn" class="btn btn-outline">🔐 Admin ထိန်းချုပ်ရန်</button>
    </div>
  </header>

  <div class="container">
    <!-- Navigation Tabs -->
    <div class="nav-tabs">
      <button id="tabGalleryBtn" class="tab-btn active" onclick="switchTab('gallery')">🖼️ ပုံရိပ်များ</button>
      <button id="tabBookingBtn" class="tab-btn" onclick="switchTab('booking')">🎪 ပွဲငှားရမ်းရန်</button>
    </div>

    <!-- Non-blocking Status / Notification Message Box -->
    <div id="toastMsg" class="toast-msg" role="status"></div>

    <!-- Admin Panel -->
    <section id="adminPanel" class="admin-panel">
      <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px;">
        <h2>Admin Panel (ပုံအတင်အချ၊ ဖုန်းနံပါတ် နှင့် ပွဲငှားစာရင်း စီမံခန့်ခွဲမှု)</h2>
        <button id="resetDemoBtn" class="btn btn-outline btn-sm">မူလပုံများ ပြန်တင်ရန်</button>
      </div>

      <div class="admin-grid">
        <div class="field">
          <label>ဆက်သွယ်ရန် ဖုန်းနံပါတ်</label>
          <div style="display:flex; gap:8px;">
            <input type="text" id="phoneInput" value="751790683" />
            <button id="savePhoneBtn" class="btn btn-gold btn-sm">သိမ်းမည်</button>
          </div>
        </div>

        <div class="field">
          <label>ပုံအသစ် ထည့်ရန် (Image File)</label>
          <input type="file" id="fileInput" accept="image/*" multiple />
        </div>

        <div class="field">
          <label>ပုံခေါင်းစဉ် / အမျိုးအစား</label>
          <div style="display:flex; gap:8px;">
            <input type="text" id="titleInput" placeholder="ဥပမာ - စင်မြင့်ဖျော်ဖြေပွဲ" />
            <select id="catInput">
              <option value="ပိုစတာ">ပိုစတာ</option>
              <option value="သရုပ်ဆောင်">သရုပ်ဆောင်</option>
              <option value="စင်မြင့်">စင်မြင့်</option>
            </select>
          </div>
        </div>
      </div>

      <div style="margin-top:14px;">
        <button id="addPhotoBtn" class="btn btn-gold">➕ ပုံတင်မည်</button>
      </div>

      <!-- Submitted Booking Inquiries inside Admin -->
      <div class="inquiries-box">
        <h3 style="font-size:1rem; color:var(--accent);">📋 ပွဲငှားရမ်းရန် ပေးပို့ထားသော စာရင်းများ</h3>
        <div id="adminInquiriesList"></div>
      </div>
    </section>

    <!-- Gallery View -->
    <section id="gallerySection">
      <div class="filters" id="filterBar"></div>
      <div class="grid" id="photoGrid"></div>
    </section>

    <!-- Event Booking View ('ပွဲငှားရမ်းလို့ရမဲ့နေရာ') -->
    <section id="bookingSection" style="display:none;">
      <div class="booking-layout">
        <div class="panel-card">
          <h2>ပွဲငှားရမ်းလို့ရမဲ့နေရာ နှင့် ဖျော်ဖြေရေး အစီအစဉ်များ</h2>
          <p style="color:var(--muted); font-size:0.9rem;">
            ရန်ကုန်၊ တွံတေးအပါအဝင် မြို့နယ်နှင့် ကျေးရွာအသီးသီးရှိ ပဒေသာပွဲကြီးများ၊ နှစ်သစ်ကူးပွဲများနှင့် အထူးဖျော်ဖြေရေးပွဲများအတွက် ကြိုတင်ဆက်သွယ် ငှားရမ်းနိုင်ပါသည်။
          </p>

          <div class="pkg-list">
            <div class="pkg-item">
              <h3>🎭 နှစ်သစ်ကူး / ပဒေသာပွဲကြီး အစီအစဉ်</h3>
              <p>ဟာသတင်ဆက်မှု၊ တေးဂီတနှင့် သရုပ်ဆောင်များစုံလင်စွာ ပါဝင်သည့် အဓိကစင်မြင့် ဖျော်ဖြေရေးအစီအစဉ်။</p>
            </div>
            <div class="pkg-item">
              <h3>🏘️ မြို့နယ် / ကျေးရွာ ဘုရားပွဲနှင့် ပွဲတော်များ</h3>
              <p>ဒေသခံပရိသတ်များအတွက် စုံလင်သော ဖျော်ဖြေမှုနှင့် ကြေညာအစီအစဉ်များဖြင့် တင်ဆက်ပေးသည့် ဝန်ဆောင်မှု။</p>
            </div>
            <div class="pkg-item">
              <h3>✨ အထူးဖျော်ဖြေရေး နှင့် ကုမ္ပဏီပွဲများ</h3>
              <p>အထူးပွဲတော်များ၊ မိတ်ဆက်ပွဲများနှင့် သီးသန့်ဖျော်ဖြေရေးပွဲများအတွက် ညှိနှိုင်းတင်ဆက်ပေးခြင်း။</p>
            </div>
          </div>

          <div style="margin-top:16px; padding:12px; border-radius:10px; background:var(--card-2); font-size:0.88rem;">
            တိုက်ရိုက်ဆက်သွယ်ရန် ဖုန်းနံပါတ်: <strong id="bookingPhoneDisplay" style="color:var(--accent);">751790683</strong>
          </div>
        </div>

        <div class="panel-card">
          <h2>ပွဲငှားရမ်းရန် အချက်အလက် ပေးပို့ရန်</h2>
          <form id="bookingForm" class="form-grid">
            <div class="field">
              <label for="eventType">ပွဲအမျိုးအစား</label>
              <select id="eventType" required>
                <option value="နှစ်သစ်ကူး / ပဒေသာပွဲကြီး">နှစ်သစ်ကူး / ပဒေသာပွဲကြီး</option>
                <option value="မြို့နယ် / ကျေးရွာ ပွဲတော်">မြို့နယ် / ကျေးရွာ ပွဲတော်</option>
                <option value="အထူးဖျော်ဖြေရေးပွဲ">အထူးဖျော်ဖြေရေးပွဲ</option>
              </select>
            </div>

            <div class="field">
              <label for="eventDate">ကျင်းပမည့် ရက်စွဲ</label>
              <input type="date" id="eventDate" required />
            </div>

            <div class="field">
              <label for="eventLocation">ပွဲကျင်းပမည့် နေရာ / မြို့နယ်</label>
              <input type="text" id="eventLocation" placeholder="ဥပမာ - တွံတေးမြို့နယ်၊ ကုရင်ကျေးရွာ" required />
            </div>

            <div class="field">
              <label for="customerPhone">ဆက်သွယ်ရန် ဖုန်းနံပါတ်</label>
              <input type="tel" id="customerPhone" placeholder="ဥပမာ - 09xxxxxxxxx" required />
            </div>

            <div class="field">
              <label for="eventNote">မှတ်ချက် (အချိန်၊ အစီအစဉ် အသေးစိတ်)</label>
              <textarea id="eventNote" rows="3" placeholder="ပွဲအချိန် (ဥပမာ - ည ၈ နာရီ) သို့မဟုတ် လိုအပ်ချက်များ ရေးသားပါ"></textarea>
            </div>

            <div style="display:flex; gap:10px; flex-wrap:wrap; margin-top:4px;">
              <button type="submit" class="btn btn-gold">📩 ပွဲငှားရမ်းမှု မှတ်တမ်းတင်မည်</button>
              <a id="bookingCallBtn" href="tel:751790683" class="btn btn-outline">📞 751790683 သို့ ဖုန်းခေါ်မည်</a>
            </div>
          </form>

          <div id="bookingSummary" class="booking-summary"></div>
        </div>
      </div>
    </section>
  </div>

  <!-- Lightbox Modal -->
  <div class="modal" id="lightboxModal">
    <div class="modal-box">
      <img id="modalImg" src="" alt="" />
      <div class="modal-bar">
        <div>
          <div id="modalTitle" style="font-weight:700;"></div>
          <div id="modalCat" style="font-size:0.82rem; color:var(--accent);"></div>
        </div>
        <button class="btn btn-outline btn-sm" id="closeModalBtn">ပိတ်မည်</button>
      </div>
    </div>
  </div>

  <footer>
    ဆက်သွယ်မှာယူ / ပုံပို့ / ပွဲငှားရမ်းရန် ဖုန်းနံပါတ် - <a id="footerPhone" href="tel:751790683">751790683</a>
  </footer>

  <script>
    const ADMIN_PIN = "1234";
    let isAdmin = false;
    let activeCategory = "အားလုံး";
    let activeTab = "gallery";

    // မူလ ဖျော်ဖြေရေးပုံများ စာရင်း
    const defaultPhotos = [
      { id: "1", title: "ပဒေသာကပွဲကြီး ပိုစတာ", category: "ပိုစတာ", src: "KH Comedy  (1).jpg" },
      { id: "2", title: "ဟာသမင်းသား ခင်လှိုင်", category: "သရုပ်ဆောင်", src: "1.jpg" },
      { id: "3", title: "သရုပ်ဆောင် နေရဲ", category: "သရုပ်ဆောင်", src: "3.jpg" },
      { id: "4", title: "ဟာသမင်းသား ဝိုင်းဝိုင်းလည်", category: "သရုပ်ဆောင်", src: "4.jpg" },
      { id: "5", title: "သရုပ်ဆောင် အေးနေရဲ", category: "သရုပ်ဆောင်", src: "7.jpg" },
      { id: "6", title: "စင်မြင့်ဖျော်ဖြေပွဲ (၁)", category: "စင်မြင့်", src: "8.jpg" },
      { id: "7", title: "စင်မြင့်ဖျော်ဖြေပွဲ (၂)", category: "စင်မြင့်", src: "9.jpg" },
      { id: "8", title: "စင်မြင့်ဖျော်ဖြေပွဲ (၃)", category: "စင်မြင့်", src: "10.jpg" },
      { id: "9", title: "အဖွဲ့လိုက် ဖျော်ဖြေမှု (၁)", category: "စင်မြင့်", src: "13.jpg" },
      { id: "10", title: "အဖွဲ့လိုက် ဖျော်ဖြေမှု (၂)", category: "စင်မြင့်", src: "15.jpg" }
    ];

    let photos = JSON.parse(localStorage.getItem("kh_photos") || "null") || defaultPhotos;
    let phone = localStorage.getItem("kh_phone") || "751790683";
    let bookings = JSON.parse(localStorage.getItem("kh_bookings") || "[]");

    const photoGrid = document.getElementById("photoGrid");
    const filterBar = document.getElementById("filterBar");
    const adminPanel = document.getElementById("adminPanel");
    const toggleAdminBtn = document.getElementById("toggleAdminBtn");
    const phoneInput = document.getElementById("phoneInput");
    const toastMsg = document.getElementById("toastMsg");

    function showNotice(message) {
      toastMsg.textContent = message;
      toastMsg.classList.add("show");
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        toastMsg.classList.remove("show");
      }, 3600);
    }

    function applyPhone() {
      document.getElementById("headerPhone").textContent = phone;
      document.getElementById("footerPhone").textContent = phone;
      document.getElementById("bookingPhoneDisplay").textContent = phone;
      document.getElementById("callLink").href = `tel:${phone}`;
      document.getElementById("footerPhone").href = `tel:${phone}`;
      document.getElementById("bookingCallBtn").href = `tel:${phone}`;
      document.getElementById("bookingCallBtn").textContent = `📞 ${phone} သို့ ဖုန်းခေါ်မည်`;
      phoneInput.value = phone;
      localStorage.setItem("kh_phone", phone);
    }

    function savePhotos() {
      try {
        localStorage.setItem("kh_photos", JSON.stringify(photos));
      } catch (e) {
        showNotice("Browser သိုလှောင်မှု ပြည့်သွားပါသည်။ ပုံအရေအတွက် အနည်းငယ် လျှော့တင်ပါ။");
      }
    }

    function saveBookings() {
      localStorage.setItem("kh_bookings", JSON.stringify(bookings));
    }

    window.switchTab = function(tabName) {
      activeTab = tabName;
      const isGallery = tabName === "gallery";
      document.getElementById("tabGalleryBtn").classList.toggle("active", isGallery);
      document.getElementById("tabBookingBtn").classList.toggle("active", !isGallery);
      document.getElementById("gallerySection").style.display = isGallery ? "block" : "none";
      document.getElementById("bookingSection").style.display = isGallery ? "none" : "block";
    };

    function renderFilters() {
      const cats = ["အားလုံး", "ပိုစတာ", "သရုပ်ဆောင်", "စင်မြင့်"];
      filterBar.innerHTML = cats.map(c =>
        `<button class="chip ${activeCategory === c ? "active" : ""}" onclick="setCategory('${c}')">${c}</button>`
      ).join("");
    }

    window.setCategory = function(cat) {
      activeCategory = cat;
      renderFilters();
      renderGrid();
    };

    function renderGrid() {
      const list = activeCategory === "အားလုံး"
        ? photos
        : photos.filter(p => p.category === activeCategory);

      photoGrid.innerHTML = list.map((p) => `
        <div class="photo-card">
          <img src="${p.src}" alt="${p.title}" onclick="openLightbox('${p.src}', '${p.title.replace(/'/g, "\\'")}', '${p.category}')" />
          <div class="photo-meta">
            <div>
              <div class="photo-cat">${p.category}</div>
              <div class="photo-title">${p.title}</div>
            </div>
            ${isAdmin ? `
              <div class="admin-controls">
                <button class="btn btn-outline btn-sm" onclick="movePhoto('${p.id}', -1)">⬆️ အပေါ်</button>
                <button class="btn btn-outline btn-sm" onclick="movePhoto('${p.id}', 1)">⬇️ အောက်</button>
                <button class="btn btn-danger btn-sm" onclick="deletePhoto('${p.id}')">🗑 ဖျက်</button>
              </div>
            ` : ""}
          </div>
        </div>
      `).join("");
    }

    function renderInquiries() {
      const container = document.getElementById("adminInquiriesList");
      if (!bookings.length) {
        container.innerHTML = `<p style="color:var(--muted); font-size:0.86rem; margin-top:8px;">လောလောဆယ် ပွဲငှားရမ်းမှု စာရင်း မရှိသေးပါ။</p>`;
        return;
      }

      container.innerHTML = bookings.map((b) => `
        <div class="inquiry-item">
          <div>
            <strong>${b.eventType}</strong> — <span style="color:var(--accent);">${b.eventDate}</span><br/>
            <span>နေရာ: ${b.eventLocation} | ဖုန်း: ${b.customerPhone}</span>
            ${b.eventNote ? `<br/><span style="color:var(--muted);">မှတ်ချက်: ${b.eventNote}</span>` : ""}
          </div>
          <button class="btn btn-danger btn-sm" onclick="deleteBooking('${b.id}')">ဖျက်ရန်</button>
        </div>
      `).join("");
    }

    window.deleteBooking = function(id) {
      bookings = bookings.filter(b => b.id !== id);
      saveBookings();
      renderInquiries();
      showNotice("ပွဲငှားရမ်းမှု မှတ်တမ်းကို ဖျက်ပြီးပါပြီ။");
    };

    window.movePhoto = function(id, dir) {
      const i = photos.findIndex(p => p.id === id);
      const j = i + dir;
      if (i < 0 || j < 0 || j >= photos.length) return;
      [photos[i], photos[j]] = [photos[j], photos[i]];
      savePhotos();
      renderGrid();
    };

    window.deletePhoto = function(id) {
      photos = photos.filter(p => p.id !== id);
      savePhotos();
      renderGrid();
      showNotice("ပုံကို စာရင်းမှ ဖယ်ရှားပြီးပါပြီ။");
    };

    window.openLightbox = function(src, title, cat) {
      document.getElementById("modalImg").src = src;
      document.getElementById("modalTitle").textContent = title;
      document.getElementById("modalCat").textContent = cat;
      document.getElementById("lightboxModal").classList.add("open");
    };

    document.getElementById("closeModalBtn").onclick = () => {
      document.getElementById("lightboxModal").classList.remove("open");
    };

    toggleAdminBtn.onclick = () => {
      if (!isAdmin) {
        const pin = prompt("Admin PIN ထည့်ပါ (Default: 1234):");
        if (pin !== ADMIN_PIN) {
          showNotice("PIN မှားယွင်းနေပါသည်။ (Default PIN: 1234)");
          return;
        }
        isAdmin = true;
        toggleAdminBtn.textContent = "🔓 Admin ထွက်ရန်";
        adminPanel.classList.add("open");
        renderInquiries();
      } else {
        isAdmin = false;
        toggleAdminBtn.textContent = "🔐 Admin ထိန်းချုပ်ရန်";
        adminPanel.classList.remove("open");
      }
      renderGrid();
    };

    document.getElementById("savePhoneBtn").onclick = () => {
      const val = phoneInput.value.trim();
      if (!val) {
        showNotice("ကျေးဇူးပြု၍ ဖုန်းနံပါတ် ထည့်သွင်းပါ။");
        return;
      }
      phone = val;
      applyPhone();
      showNotice("ဆက်သွယ်ရန် ဖုန်းနံပါတ် သိမ်းဆည်းပြီးပါပြီ။");
    };

    document.getElementById("addPhotoBtn").onclick = () => {
      const files = document.getElementById("fileInput").files;
      const customTitle = document.getElementById("titleInput").value.trim();
      const cat = document.getElementById("catInput").value;
      if (!files.length) {
        showNotice("တင်မည့် ပုံကို အရင်ရွေးချယ်ပါ။");
        return;
      }

      Array.from(files).forEach((file, index) => {
        const reader = new FileReader();
        reader.onload = (e) => {
          photos.unshift({
            id: String(Date.now() + index),
            title: customTitle || file.name.replace(/\.[^/.]+$/, ""),
            category: cat,
            src: e.target.result
          });
          savePhotos();
          renderGrid();
        };
        reader.readAsDataURL(file);
      });

      document.getElementById("fileInput").value = "";
      document.getElementById("titleInput").value = "";
      showNotice("ပုံအသစ်များ ထည့်သွင်းပြီးပါပြီ။");
    };

    document.getElementById("resetDemoBtn").onclick = () => {
      photos = [...defaultPhotos];
      savePhotos();
      renderGrid();
      showNotice("မူလပုံစာရင်းသို့ ပြန်လည်ပြောင်းလဲပြီးပါပြီ။");
    };

    document.getElementById("bookingForm").onsubmit = (e) => {
      e.preventDefault();
      const entry = {
        id: String(Date.now()),
        eventType: document.getElementById("eventType").value,
        eventDate: document.getElementById("eventDate").value,
        eventLocation: document.getElementById("eventLocation").value.trim(),
        customerPhone: document.getElementById("customerPhone").value.trim(),
        eventNote: document.getElementById("eventNote").value.trim()
      };

      bookings.unshift(entry);
      saveBookings();
      if (isAdmin) renderInquiries();

      const summaryBox = document.getElementById("bookingSummary");
      summaryBox.innerHTML = `
        <strong style="color:var(--accent);">✅ ပွဲငှားရမ်းမှု အချက်အလက် မှတ်တမ်းတင်ပြီးပါပြီ</strong><br/>
        <span>ပွဲအမျိုးအစား: ${entry.eventType}</span><br/>
        <span>ရက်စွဲ: ${entry.eventDate} | နေရာ: ${entry.eventLocation}</span><br/>
        <span>ဆက်သွယ်ရန် ဖုန်း: ${entry.customerPhone}</span><br/>
        <span style="color:var(--muted);">အတည်ပြုရန် <strong>${phone}</strong> သို့ တိုက်ရိုက် ဖုန်းဆက်သွယ်နိုင်ပါသည်။</span>
      `;
      summaryBox.classList.add("show");
      showNotice("ပွဲငှားရမ်းမှု အချက်အလက်ကို သိမ်းဆည်းပြီးပါပြီ။");
      e.target.reset();
    };

    applyPhone();
    renderFilters();
    renderGrid();
  </script>
</body>
</html>
