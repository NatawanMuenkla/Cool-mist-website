<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Cool Mist — Portable Misting Fan</title>
  <meta name="description" content="พัดลมไอน้ำแบบพกพา ขนาด 21×9×26 ซม. ดีไซน์มินิมอล พกพาสะดวก ชาร์จ USB-C" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#fbfcfd; --muted:#6b7280; --accent:#06b6d4; --card:#fff; --shadow:0 6px 20px rgba(15,23,42,0.08);
      --radius:16px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;
      background:linear-gradient(180deg,#ffffff 0%, #f7fafc 100%); color:#0f172a;
      -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
    }
    .container{max-width:1100px;margin:0 auto;padding:28px;}
    header{display:flex;align-items:center;justify-content:space-between;padding:10px 0;position:sticky;top:0;background:rgba(255,255,255,0.7);backdrop-filter:blur(6px);border-bottom:1px solid #edf2f7;z-index:50}
    .brand{font-weight:700;font-size:20px}
    nav a{margin-left:18px;color:var(--muted);text-decoration:none;font-weight:500}
    nav a:hover{color:#0b1220}

    /* Hero */
    .hero{display:grid;grid-template-columns:1fr 1fr;gap:28px;align-items:center;padding:36px 0}
    .badges{display:flex;gap:8px;margin-bottom:12px}
    .badge{background:#fff;border:1px solid #eef2f6;padding:6px 10px;border-radius:999px;font-size:13px;color:#334155}
    h1{font-size:40px;margin:4px 0 10px;line-height:1.05}
    p.lead{color:var(--muted);max-width:540px}
    .cta{display:flex;gap:10px;margin-top:18px}
    .btn{background:var(--accent);color:#fff;padding:12px 18px;border-radius:12px;border:0;cursor:pointer;font-weight:600;display:inline-flex;align-items:center;gap:8px}
    .btn.alt{background:transparent;border:1px solid #e6eef0;color:#0f172a}

    .card-img{background:#fff;border-radius:22px;padding:18px;box-shadow:var(--shadow);display:flex;align-items:center;justify-content:center}
    .card-img img{max-width:100%;border-radius:12px;display:block}

    /* Sections */
    section{padding:28px 0}
    .grid-4{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
    .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .card{background:var(--card);padding:18px;border-radius:14px;box-shadow:var(--shadow);border:1px solid #f3f7f8}
    .small{font-size:14px;color:var(--muted)}

    ul {padding-left:18px}
    .rank {display:flex;align-items:center;gap:10px;padding:10px 0}
    .star{width:28px;height:28px;background:#0f172a;color:#fff;border-radius:50%;display:grid;place-items:center;font-weight:700;font-size:14px}

    /* Responsive */
    @media (max-width:900px){
      .hero{grid-template-columns:1fr; text-align:center}
      nav{display:none}
      .grid-4{grid-template-columns:repeat(2,1fr)}
      .grid-3{grid-template-columns:1fr}
      .container{padding:18px}
    }

    footer{padding:28px 0;color:var(--muted);font-size:14px;text-align:center}
    .contact-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
    @media (max-width:900px){ .contact-grid{grid-template-columns:1fr} }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">Cool Mist</div>
      <nav>
        <a href="#features">คุณสมบัติ</a>
        <a href="#segments">ลูกค้า</a>
        <a href="#value">Value</a>
        <a href="#order">สั่งซื้อ</a>
        <a href="#contact">ติดต่อ</a>
      </nav>
    </header>

    <!-- HERO -->
    <main>
      <section class="hero" id="hero">
        <div>
          <div class="badges">
            <div class="badge">พกพาง่าย</div>
            <div class="badge">พ่นไอน้ำ</div>
            <div class="badge">ชาร์จ USB-C</div>
          </div>
          <h1>พัดลมไอน้ำแบบพกพา<br><span style="color:var(--accent)">เย็นสบายทุกที่</span> ในสไตล์มินิมอล</h1>
          <p class="lead">ขนาดกะทัดรัด 21×9×26 ซม. ดีไซน์ขาว/ดำ เสียงเงียบ ประหยัดไฟ ถังน้ำในตัว ให้ละอองหมอกบางเบาเย็นชื่นใจ เหมาะทั้งโต๊ะทำงานและการพกพา</p>
          <div class="cta">
            <button class="btn" onclick="document.getElementById('order').scrollIntoView({behavior:'smooth'})">สั่งซื้อเลย ▶</button>
            <button class="btn alt" onclick="document.getElementById('value').scrollIntoView({behavior:'smooth'})">ดูรายละเอียด</button>
          </div>
        </div>
        <div class="card-img">
          <!-- ใช้ภาพจาก imgbb ที่คุณให้ไว้ -->
          <img src="https://i.ibb.co/0R0KxDbp/Chat-GPT-Image-31-2568-01-32-44.png" alt="Portable Mist Fan">
        </div>
      </section>

      <!-- Features -->
      <section id="features">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
          <h2 style="margin:0">คุณสมบัติเด่น</h2>
          <p class="small" style="margin:0">ออกแบบเพื่อความเย็นสบาย พกพาสะดวก และใช้งานง่าย</p>
        </div>

        <div class="grid-4">
          <div class="card">
            <strong>ลมแรง + ไอน้ำ</strong>
            <p class="small">โหมดลม 3 ระดับ พร้อมพ่นไอน้ำเพิ่มความชุ่มชื้น เย็นทันใจ</p>
          </div>
          <div class="card">
            <strong>แบตอึด ชาร์จ USB-C</strong>
            <p class="small">ใช้งานต่อเนื่องหลายชั่วโมง ชาร์จสะดวกทุกที่</p>
          </div>
          <div class="card">
            <strong>ถังน้ำในตัว</strong>
            <p class="small">ถอดล้างง่าย เติมสะดวก ไม่หกเลอะเทอะ</p>
          </div>
          <div class="card">
            <strong>ประหยัดพลังงาน</strong>
            <p class="small">ใช้ไฟน้อย เสียงเงียบ เหมาะกับห้องเรียน/ออฟฟิศ</p>
          </div>
        </div>
      </section>

      <!-- Customer Segment -->
      <section id="segments">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
          <h2 style="margin:0">Customer Segment</h2>
          <p class="small" style="margin:0">จัดกลุ่มลูกค้าและสรุปความต้องการ</p>
        </div>

        <div style="display:grid;grid-template-columns:1fr 1fr;gap:18px">
          <div class="card">
            <h3 style="margin-top:0">กลุ่มลูกค้า</h3>
            <ul>
              <li><strong>นักเรียน/นักศึกษา</strong> — ราคาคุ้มค่า พกพาง่าย</li>
              <li><strong>พนักงานออฟฟิศ</strong> — ดีไซน์เรียบหรู เสียงเงียบ</li>
              <li><strong>ผู้ทำงานกลางแจ้ง</strong> — ต้องการลมแรง ใช้งานได้นาน</li>
              <li><strong>ครอบครัว/ผู้สูงอายุ</strong> — ใช้งานง่าย ปลอดภัย</li>
            </ul>
          </div>

          <div class="card">
            <h3 style="margin-top:0">สรุป Jobs / Gains / Pains</h3>
            <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px">
              <div>
                <h4 style="margin:6px 0">Jobs</h4>
                <ul>
                  <li>คลายร้อนทันที</li>
                  <li>พกพาสะดวก</li>
                  <li>ใช้งานได้ยาวนาน</li>
                </ul>
              </div>
              <div>
                <h4 style="margin:6px 0">Gains</h4>
                <ul>
                  <li>เย็นสดชื่นกว่าเดิม</li>
                  <li>ประหยัดพลังงาน</li>
                  <li>ดีไซน์มินิมอล</li>
                </ul>
              </div>
              <div>
                <h4 style="margin:6px 0">Pains</h4>
                <ul>
                  <li>ลมไม่เย็นพอ</li>
                  <li>แบตหมดเร็ว</li>
                  <li>พกพายาก / เสียงดัง</li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Value Proposition -->
      <section id="value">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
          <h2 style="margin:0">Value Proposition Canvas</h2>
          <p class="small" style="margin:0">Pain Relievers & Gain Creators</p>
        </div>

        <div class="grid-3">
          <div class="card">
            <h4 style="margin-top:0">ลำดับความสำคัญของ Customer Jobs</h4>
            <div class="rank"><div class="star">1</div><div>คลายร้อนเย็นสบาย (สำคัญที่สุด)</div></div>
            <div class="rank"><div class="star">2</div><div>พกพาสะดวก น้ำหนักเบา</div></div>
            <div class="rank"><div class="star">3</div><div>ใช้งานได้ยาวนาน (แบต/น้ำ)</div></div>
            <div class="rank"><div class="star">4</div><div>ดีไซน์สวยงาม เข้ากับทุกที่</div></div>
            <div class="rank"><div class="star">5</div><div>คุ้มค่าราคา</div></div>
          </div>

          <div class="card">
            <h4 style="margin-top:0">Pain Relievers</h4>
            <ul>
              <li>พ่นไอน้ำ + ลมแรง ช่วยลดอุณหภูมิทันที</li>
              <li>ขนาดกะทัดรัด มีหูหิ้ว พกง่าย</li>
              <li>แบตเตอรี่ความจุสูง ชาร์จ USB-C</li>
              <li>เสียงเงียบ วัสดุทนทาน</li>
            </ul>
          </div>

          <div class="card">
            <h4 style="margin-top:0">Gain Creators</h4>
            <ul>
              <li>ให้ความเย็นสดชื่นกว่าพัดลมทั่วไป</li>
              <li>ดีไซน์มินิมอล สีขาว/ดำ วางที่ไหนก็ดูดี</li>
              <li>ประหยัดพลังงาน ใช้ไฟน้อย</li>
              <li>อุปกรณ์เสริม: แผ่นหอม / ไฟ LED โหมดกลางคืน</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Order -->
      <section id="order">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
          <h2 style="margin:0">สั่งซื้อ / แพ็กเกจ</h2>
          <p class="small" style="margin:0">เลือกแพ็กเกจที่ต้องการ</p>
        </div>

        <div class="grid-3">
          <div class="card">
            <h3 style="margin-top:0">รุ่นมาตรฐาน <span style="float:right;font-weight:700">฿799</span></h3>
            <ul>
              <li>ลม 3 ระดับ</li>
              <li>พ่นไอน้ำ</li>
              <li>แบต 4–6 ชม.</li>
            </ul>
            <button class="btn" onclick="addCart('มาตรฐาน',799)">เพิ่มลงตะกร้า</button>
          </div>

          <div class="card">
            <h3 style="margin-top:0">รุ่นโปร <span style="float:right;font-weight:700">฿1,090</span></h3>
            <ul>
              <li>ลม 4 ระดับ</li>
              <li>ถังน้ำใหญ่</li>
              <li>แบต 8–10 ชม.</li>
            </ul>
            <button class="btn" onclick="addCart('โปร',1090)">เพิ่มลงตะกร้า</button>
          </div>

          <div class="card">
            <h3 style="margin-top:0">ชุดของขวัญ <span style="float:right;font-weight:700">฿1,290</span></h3>
            <ul>
              <li>แพ็กเกจพรีเมียม</li>
              <li>รับประกัน 12 เดือน</li>
              <li>สติ๊กเกอร์ตกแต่ง</li>
            </ul>
            <button class="btn" onclick="addCart('ของขวัญ',1290)">เพิ่มลงตะกร้า</button>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
          <h2 style="margin:0">ติดต่อเรา / ส่งงาน</h2>
          <p class="small" style="margin:0">กรอกข้อมูลส่งงาน: ชื่อ-สกุล | ชั้น | เลขที่</p>
        </div>

        <div class="contact-grid">
          <div class="card">
            <h4 style="margin-top:0">ข้อมูลส่งงาน</h4>
            <p class="small">ชื่อ-สกุล: <strong>__________________________</strong></p>
            <p class="small">ชั้น: <strong>______</strong> เลขที่: <strong>______</strong></p>
            <p class="small">โรงเรียน/ห้อง: <strong>________________________</strong></p>
          </div>

          <div class="card">
            <h4 style="margin-top:0">ช่องทางร้าน</h4>
            <p class="small">Email: support@coolmist.store</p>
            <p class="small">Phone: 08x-xxx-xxxx</p>
            <p class="small">ที่อยู่: กรุงเทพฯ ประเทศไทย</p>
          </div>

          <div class="card">
            <h4 style="margin-top:0">โซเชียลมีเดีย</h4>
            <p class="small">Facebook / Instagram / TikTok: <strong>@coolmist</strong></p>
            <p class="small">Line Official: <strong>@coolmistfan</strong></p>
          </div>
        </div>

      </section>
    </main>

    <footer>
      © <span id="year"></span> Cool Mist — แบบเว็บไซต์ตัวอย่างเพื่อการศึกษา
    </footer>
  </div>

  <script>
    // footer year
    document.getElementById('year').textContent = new Date().getFullYear();

    // simple cart handler (demo)
    function addCart(plan, price){
      alert('เพิ่ม "'+plan+'" ลงตะกร้า ราคา '+price+' บาท (ฟังก์ชันสาธิต)');
    }

    // smooth scroll for nav links (progressive enhancement)
    document.querySelectorAll('nav a').forEach(a=>{
      a.addEventListener('click', e=>{
        e.preventDefault();
        const id = a.getAttribute('href').replace('#','');
        const el = document.getElementById(id);
        if(el) el.scrollIntoView({behavior:'smooth'});
      });
    });
  </script>
</body>
</html>
