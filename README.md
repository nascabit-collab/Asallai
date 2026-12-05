<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>พจนานุกรมการแพทย์ 3 ภาษา & ยาวี (สำหรับบุคลากรสาธารณสุข)</title>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Sarabun:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #0d6e6e;
      --primary-dark: #074747;
      --accent: #e11d48;
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Sarabun', sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding-bottom: 50px;
    }
    .header {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
      color: #fff;
      padding: 20px 16px 24px;
      border-bottom-left-radius: 24px;
      border-bottom-right-radius: 24px;
      box-shadow: 0 4px 15px rgba(13, 110, 110, 0.25);
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .header-top {
      max-width: 760px;
      margin: 0 auto;
    }
    .badge {
      display: inline-block;
      background: rgba(255,255,255,0.18);
      font-size: 0.78rem;
      padding: 3px 10px;
      border-radius: 50px;
      margin-bottom: 6px;
    }
    .header h1 {
      font-size: 1.3rem;
      font-weight: 700;
      margin-bottom: 12px;
    }
    .search-box {
      position: relative;
      display: flex;
      align-items: center;
    }
    .search-box input {
      width: 100%;
      padding: 12px 42px 12px 16px;
      border-radius: 14px;
      border: none;
      font-size: 1rem;
      font-family: 'Sarabun', sans-serif;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      outline: none;
    }
    .clear-btn {
      position: absolute;
      right: 12px;
      background: #cbd5e1;
      color: #fff;
      border: none;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      cursor: pointer;
      display: none;
      font-weight: bold;
    }
    .container {
      max-width: 760px;
      margin: 0 auto;
      padding: 16px;
    }
    .category-bar {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 10px;
      margin-bottom: 14px;
      scrollbar-width: none;
    }
    .category-bar::-webkit-scrollbar { display: none; }
    .cat-btn {
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 7px 14px;
      border-radius: 50px;
      font-size: 0.88rem;
      font-weight: 600;
      white-space: nowrap;
      cursor: pointer;
      transition: all 0.15s;
    }
    .cat-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }
    .stats-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 12px;
    }
    .word-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .word-card {
      background: var(--card);
      border-radius: 16px;
      padding: 16px;
      border: 1px solid var(--border);
      box-shadow: 0 2px 6px rgba(0,0,0,0.03);
    }
    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 8px;
    }
    .cat-tag {
      font-size: 0.75rem;
      background: #e6f4f1;
      color: var(--primary);
      padding: 2px 8px;
      border-radius: 6px;
      font-weight: 600;
    }
    .fav-btn {
      background: none;
      border: none;
      font-size: 1.3rem;
      cursor: pointer;
      color: #cbd5e1;
    }
    .fav-btn.saved { color: #f59e0b; }
    .th-word {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--text);
      margin-bottom: 6px;
    }
    .jawi-box {
      font-family: 'Amiri', serif;
      font-size: 1.65rem;
      color: var(--primary-dark);
      direction: rtl;
      text-align: right;
      background: #f8fafc;
      padding: 6px 12px;
      border-radius: 10px;
      margin-bottom: 8px;
      border-right: 4px solid var(--primary);
    }
    .lang-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 12px;
    }
    .lang-box {
      background: #f8fafc;
      padding: 8px 10px;
      border-radius: 10px;
      border: 1px solid #e2e8f0;
    }
    .lang-label {
      font-size: 0.72rem;
      color: var(--muted);
      display: block;
    }
    .lang-val {
      font-size: 0.98rem;
      font-weight: 600;
      color: #1e293b;
    }
    .card-actions {
      display: flex;
      gap: 8px;
    }
    .btn-action {
      flex: 1;
      padding: 9px;
      border-radius: 10px;
      border: none;
      font-family: 'Sarabun', sans-serif;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }
    .btn-speak {
      background: #e0f2fe;
      color: #0369a1;
    }
    .btn-zoom {
      background: #ffe4e6;
      color: var(--accent);
    }
    /* Fullscreen Point-to-Talk Modal */
    .modal {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.92);
      z-index: 999;
      padding: 20px;
      align-items: center;
      justify-content: center;
    }
    .modal-content {
      background: #fff;
      width: 100%;
      max-width: 500px;
      border-radius: 24px;
      padding: 28px 20px;
      text-align: center;
      position: relative;
    }
    .modal-jawi {
      font-family: 'Amiri', serif;
      font-size: 2.8rem;
      color: var(--primary);
      margin: 12px 0;
      line-height: 1.4;
    }
    .modal-patani {
      font-size: 1.8rem;
      font-weight: 700;
      color: var(--accent);
      margin-bottom: 8px;
    }
    .modal-th {
      font-size: 1.25rem;
      color: var(--muted);
      margin-bottom: 24px;
    }
    .modal-close {
      background: #1e293b;
      color: #fff;
      border: none;
      padding: 12px 28px;
      border-radius: 12px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      width: 100%;
      margin-top: 10px;
    }
  </style>
</head>
<body>

<div class="header">
  <div class="header-top">
    <div class="badge">Medical Dictionary • 3 ภาษา & อักษรยาวี</div>
    <h1>พจนานุกรมการแพทย์มลายูถิ่นปาตานี</h1>
    <div class="search-box">
      <input type="text" id="searchInput" placeholder="ค้นหาคำศัพท์ (ไทย / ปาตานี / มลายู)...">
      <button class="clear-btn" id="clearBtn" onclick="clearSearch()">×</button>
    </div>
  </div>
</div>

<div class="container">
  <div class="category-bar" id="categoryBar"></div>
  <div class="stats-bar">
    <span id="resultCount">กำลังโหลดคำศัพท์...</span>
    <span>กด 📢 ฟังเสียง | กด 🔍 ขยายให้ผู้ป่วยดู</span>
  </div>
  <div class="word-list" id="wordList"></div>
</div>

<!-- Modal ขยายเต็มจอสำหรับชี้ให้ผู้ป่วยดู -->
<div class="modal" id="zoomModal" onclick="closeModal(event)">
  <div class="modal-content" onclick="event.stopPropagation()">
    <div style="font-size: 0.85rem; color: #64748b;">ยื่นหน้าจอนี้ให้ผู้ป่วยอ่านหรือฟังเสียง</div>
    <div class="modal-jawi" id="mJawi"></div>
    <div class="modal-patani" id="mPatani"></div>
    <div class="modal-th" id="mTh"></div>
    <button class="btn-action btn-speak" style="width:100%; padding:14px; font-size:1.05rem;" id="mSpeakBtn">
      📢 กดฟังเสียงภาษามลายูซ้ำ
    </button>
    <button class="modal-close" onclick="document.getElementById('zoomModal').style.display='none'">ปิดหน้าต่าง</button>
  </div>
</div>

<script>
// ตัวอย่างฐานข้อมูลคำศัพท์ (สามารถเพิ่มให้ครบ 1,300 คำ และ 20 สาขาได้ในรูปแบบเดียวกันนี้)
const medicalVocab = [
  { id: 1, cat: "การซักประวัติ", th: "ปวดตรงไหนครับ/คะ?", patani: "ซาเกะ ตือปะ มาเนาะ?", jawi: "ساكيت تمڤت مان؟", standard: "Sakit di bahagian mana?" },
  { id: 2, cat: "การซักประวัติ", th: "แพ้ยาอะไรไหม?", patani: "อาเดาะ ตาฮัง อูบะ อาปอ ดะ?", jawi: "اد تاهن اوبت اڤ تق؟", standard: "Adakah anda alah kepada sebarang ubat?" },
  { id: 3, cat: "การซักประวัติ", th: "เป็นมานานกี่วันแล้ว?", patani: "ซาเกะ มา ลามอ บือราปอ ฮารี ดะฮ์?", jawi: "ساكيت ماري لام براڤ هاري ده؟", standard: "Sudah berapa hari anda sakit?" },
  { id: 4, cat: "อาการ", th: "ปวดท้องบิด", patani: "ซาเกะ ปือเราะ มือลัซ", jawi: "ساكيت ڤروت مولس", standard: "Sakit perut memulas" },
  { id: 5, cat: "อาการ", th: "เวียนศีรษะ / หน้ามืด", patani: "ปูนิง กือปาลอ / กือลัป มาตอ", jawi: "ڤونيڠ كڤالا / ڬلڤ مات", standard: "Pening kepala" },
  { id: 6, cat: "อาการ", th: "หายใจไม่ออก / หอบ", patani: "ซือซะ นาฟัฮ / ลือละฮ์", jawi: "سسق نفس / لله", standard: "Sesak nafas" },
  { id: 7, cat: "โรค", th: "โรคเบาหวาน", patani: "ปือญาเกะ กือจิง มานิฮ์", jawi: "ڤڽاكيت كنچيڠ مانيس", standard: "Penyakit kencing manis" },
  { id: 8, cat: "โรค", th: "โรคความดันโลหิตสูง", patani: "ปือญาเกะ ดารอฮ์ ติงกี", jawi: "ڤڽاكيت داره تيڠڬي", standard: "Penyakit darah tinggi" },
  { id: 9, cat: "ร่างกาย", th: "ความดันโลหิต", patani: "ตือกานัน ดารอฮ์", jawi: "تكنن داره", standard: "Tekanan darah" },
  { id: 10, cat: "แผนกเวชศาสตร์", th: "ห้องฉุกเฉิน", patani: "บีเละ กือจือมาซัน", jawi: "بيليق كچمسن", standard: "Bilik kecemasan" },
  { id: 11, cat: "พยาธิศาสตร์", th: "ตรวจเลือด / เจาะเลือด", patani: "อาเบะ ดารอฮ์ / ปือริกซอ ดารอฮ์", jawi: "امبيل داره / ڤريقسا داره", standard: "Ujian darah" },
  { id: 12, cat: "เภสัชกรรม", th: "กินยาหลังอาหาร", patani: "มากัง อูบะ ลือปะฮ์ มากัง นาซิ", jawi: "ماكن اوبت لڤس ماكن ناسي", standard: "Makan ubat selepas makan" }
];

let currentCat = "ทั้งหมด";
let favorites = JSON.parse(localStorage.getItem('med_favs') || '[]');

function initCategories() {
  const cats = ["ทั้งหมด", "★ ที่บันทึกไว้", ...new Set(medicalVocab.map(item => item.cat))];
  const bar = document.getElementById('categoryBar');
  bar.innerHTML = cats.map(c => 
    `<button class="cat-btn ${c === currentCat ? 'active' : ''}" onclick="selectCat('${c}')">${c}</button>`
  ).join('');
}

function selectCat(cat) {
  currentCat = cat;
  initCategories();
  renderList();
}

function toggleFav(id) {
  if (favorites.includes(id)) {
    favorites = favorites.filter(f => f !== id);
  } else {
    favorites.push(id);
  }
  localStorage.setItem('med_favs', JSON.stringify(favorites));
  renderList();
}

function speakMalay(text) {
  window.speechSynthesis.cancel();
  const utter = new SpeechSynthesisUtterance(text);
  utter.lang = 'ms-MY';
  utter.rate = 0.9;
  window.speechSynthesis.speak(utter);
}

function openZoom(id) {
  const item = medicalVocab.find(w => w.id === id);
  document.getElementById('mJawi').innerText = item.jawi;
  document.getElementById('mPatani').innerText = item.patani;
  document.getElementById('mTh').innerText = item.th;
  document.getElementById('mSpeakBtn').onclick = () => speakMalay(item.standard);
  document.getElementById('zoomModal').style.display = 'flex';
  speakMalay(item.standard);
}

function closeModal(e) {
  if (e.target.id === 'zoomModal') {
    document.getElementById('zoomModal').style.display = 'none';
  }
}

function clearSearch() {
  document.getElementById('searchInput').value = '';
  document.getElementById('clearBtn').style.display = 'none';
  renderList();
}

function renderList() {
  const q = document.getElementById('searchInput').value.trim().toLowerCase();
  document.getElementById('clearBtn').style.display = q ? 'block' : 'none';

  const filtered = medicalVocab.filter(item => {
    const matchCat = currentCat === "ทั้งหมด" ? true :
                     currentCat === "★ ที่บันทึกไว้" ? favorites.includes(item.id) :
                     item.cat === currentCat;
    const matchText = item.th.toLowerCase().includes(q) ||
                      item.patani.toLowerCase().includes(q) ||
                      item.standard.toLowerCase().includes(q) ||
                      item.jawi.includes(q);
    return matchCat && matchText;
  });

  document.getElementById('resultCount').innerText = `แสดง ${filtered.length} คำศัพท์`;

  const list = document.getElementById('wordList');
  if (filtered.length === 0) {
    list.innerHTML = `<div style="text-align:center; padding:40px; color:#64748b;">ไม่พบคำศัพท์ที่ค้นหา</div>`;
    return;
  }

  list.innerHTML = filtered.map(item => `
    <div class="word-card">
      <div class="card-header">
        <span class="cat-tag">${item.cat}</span>
        <button class="fav-btn ${favorites.includes(item.id) ? 'saved' : ''}" onclick="toggleFav(${item.id})">★</button>
      </div>
      <div class="th-word">${item.th}</div>
      <div class="jawi-box">${item.jawi}</div>
      <div class="lang-row">
        <div class="lang-box">
          <span class="lang-label">มลายูถิ่นปาตานี (คำอ่าน)</span>
          <span class="lang-val">${item.patani}</span>
        </div>
        <div class="lang-box">
          <span class="lang-label">มลายูมาตรฐาน (Bahasa Melayu)</span>
          <span class="lang-val">${item.standard}</span>
        </div>
      </div>
      <div class="card-actions">
        <button class="btn-action btn-speak" onclick="speakMalay('${item.standard.replace(/'/g, "\\'")}')">
          📢 ฟังเสียงอ่าน
        </button>
        <button class="btn-action btn-zoom" onclick="openZoom(${item.id})">
          🔍 ขยายให้ผู้ป่วยดู
        </button>
      </div>
    </div>
  `).join('');
}

document.getElementById('searchInput').addEventListener('input', renderList);
initCategories();
renderList();
</script>

</body>
</html>
