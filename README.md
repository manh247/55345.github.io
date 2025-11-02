# 55345.github.io
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AudioBeam | Giải pháp âm thanh thông minh</title>
  <meta name="description" content="AudioBeam - bộ loa & giải pháp âm thanh thông minh cho truyền thông, quay dựng video, sự kiện nhỏ và học tập.">
  <style>
    :root {
      --primary: #2563eb;
      --primary-light: rgba(37, 99, 235, 0.12);
      --dark: #0f172a;
      --text: #1f2937;
      --muted: #6b7280;
      --bg: #f3f4f6;
      --radius: 18px;
    }
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    body {
      background: #fff;
      color: var(--text);
      line-height: 1.6;
    }
    header {
      background: #fff;
      border-bottom: 1px solid rgba(15, 23, 42, 0.04);
      position: sticky;
      top: 0;
      z-index: 999;
    }
    .container {
      max-width: 1180px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }
    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 64px;
    }
    .logo {
      font-weight: 700;
      font-size: 1.2rem;
      color: var(--dark);
      letter-spacing: -.02em;
    }
    .nav-links {
      display: flex;
      gap: 1.2rem;
      align-items: center;
    }
    .nav-links a {
      text-decoration: none;
      color: var(--text);
      font-weight: 500;
      font-size: 0.95rem;
    }
    .btn-primary {
      background: var(--primary);
      color: #fff !important;
      padding: 0.55rem 1.2rem;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: .4rem;
      transition: .2s;
    }
    .btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 14px 30px rgba(37,99,235,.15);
    }
    .hero {
      padding: 5rem 0 3.5rem;
      display: grid;
      grid-template-columns: 1.1fr .9fr;
      gap: 2.8rem;
      align-items: center;
    }
    .badge {
      display: inline-block;
      background: var(--primary-light);
      color: var(--primary);
      padding: .35rem .8rem;
      border-radius: 999px;
      font-size: .8rem;
      font-weight: 600;
      margin-bottom: 1.1rem;
    }
    h1 {
      font-size: clamp(2.1rem, 4.3vw, 3.1rem);
      font-weight: 700;
      letter-spacing: -0.015em;
      color: var(--dark);
      margin-bottom: 1rem;
      line-height: 1.05;
    }
    .hero p {
      color: var(--muted);
      font-size: 1rem;
      margin-bottom: 1.3rem;
      max-width: 530px;
    }
    .hero-actions {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
      align-items: center;
    }
    .btn-secondary {
      background: #fff;
      border: 1px solid rgba(15,23,42,0.1);
      border-radius: 999px;
      padding: .55rem 1.05rem;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: .45rem;
      cursor: pointer;
      text-decoration: none;
      color: var(--dark);
    }
    .hero-img {
      background: radial-gradient(circle, rgba(37,99,235,.08), transparent 68%);
      border-radius: 1.3rem;
      border: 1px solid rgba(37,99,235,.06);
      min-height: 330px;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
    }
    .hero-card {
      background: #fff;
      border-radius: 1.1rem;
      padding: 1.15rem;
      box-shadow: 0 20px 45px rgba(15, 23, 42, .12);
      width: min(92%, 380px);
      text-align: left;
    }
    .hero-card h3 {
      margin-bottom: .4rem;
      font-size: 1.05rem;
    }
    .hero-card p {
      font-size: .85rem;
      margin-bottom: .9rem;
    }
    .hero-metric {
      display: flex;
      gap: 1rem;
      margin-top: .6rem;
    }
    .metric-box {
      background: rgba(37,99,235,.04);
      padding: .5rem .9rem;
      border-radius: .9rem;
      text-align: left;
    }
    .metric-box h4 {
      font-size: 1.45rem;
      margin-bottom: .1rem;
    }
    /* section base */
    section {
      padding: 3.2rem 0;
    }
    .title {
      text-align: center;
      margin-bottom: 2.6rem;
    }
    .title h2 {
      font-size: 2rem;
      color: var(--dark);
      margin-bottom: .35rem;
    }
    .title p {
      color: var(--muted);
      max-width: 600px;
      margin: 0 auto;
    }
    .features {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 1.5rem;
    }
    .feature-card {
      background: #fff;
      border: 1px solid rgba(15,23,42,.05);
      border-radius: 1.2rem;
      padding: 1.35rem 1.35rem 1.25rem;
      transition: .2s;
    }
    .feature-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 18px 28px rgba(15,23,42,.07);
    }
    .feature-icon {
      width: 40px;
      height: 40px;
      border-radius: 1rem;
      background: rgba(37,99,235,.1);
      display: grid;
      place-items: center;
      font-size: 1.2rem;
      margin-bottom: .8rem;
    }
    .feature-card h3 {
      margin-bottom: .4rem;
      font-size: 1.05rem;
    }
    .two-cols {
      display: grid;
      grid-template-columns: 1.05fr .95fr;
      gap: 2.5rem;
      align-items: center;
    }
    .list {
      list-style: none;
      display: grid;
      gap: .6rem;
      margin-top: 1rem;
    }
    .list li {
      display: flex;
      gap: .5rem;
      align-items: flex-start;
    }
    .list li span {
      width: 22px;
      height: 22px;
      background: rgba(37,99,235,.15);
      border-radius: 999px;
      display: grid;
      place-items: center;
      font-size: .67rem;
      margin-top: .15rem;
    }
    .pricing-wrap {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 1.5rem;
    }
    .price-card {
      background: #fff;
      border: 1px solid rgba(15,23,42,.05);
      border-radius: 1.2rem;
      padding: 1.4rem 1.4rem 1.3rem;
    }
    .price-card.popular {
      border: 2px solid rgba(37,99,235,.4);
      box-shadow: 0 20px 38px rgba(37,99,235,.12);
      position: relative;
    }
    .price-card.popular::before {
      content: "Được chọn nhiều";
      position: absolute;
      top: -.85rem;
      right: 1rem;
      background: #fff;
      border: 1px solid rgba(37,99,235,.35);
      padding: .25rem .6rem;
      font-size: .65rem;
      border-radius: 999px;
      color: var(--primary);
      font-weight: 600;
    }
    .price-value {
      font-size: 2.1rem;
      font-weight: 700;
      margin: .6rem 0 .4rem;
      color: var(--dark);
    }
    .price-value small {
      font-size: .9rem;
      font-weight: 400;
      color: var(--muted);
    }
    .price-features {
      list-style: none;
      display: grid;
      gap: .55rem;
      margin: 1.1rem 0 1.2rem;
    }
    .faq {
      max-width: 880px;
      margin: 0 auto;
      display: grid;
      gap: 1rem;
    }
    .faq-item {
      background: #fff;
      border: 1px solid rgba(15,23,42,.05);
      border-radius: 1rem;
      padding: 1.05rem 1.1rem;
    }
    .faq-item h4 {
      margin-bottom: .3rem;
    }
    footer {
      background: #0f172a;
      color: #cbd5f5;
      padding: 2.3rem 0 2rem;
      margin-top: 3.5rem;
    }
    footer .footer-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 2rem;
      flex-wrap: wrap;
    }
    footer a {
      color: #cbd5f5;
      text-decoration: none;
      margin-right: 1rem;
      font-size: .9rem;
    }

    /* responsive */
    @media (max-width: 992px) {
      .hero, .two-cols, .features, .pricing-wrap {
        grid-template-columns: 1fr;
      }
      .hero {
        padding-top: 4rem;
      }
      .hero-img {
        order: -1;
      }
      .nav-links {
        display: none;
      }
    }
    @media (max-width: 520px) {
      .hero-actions {
        flex-direction: column;
        align-items: flex-start;
      }
      .feature-card, .price-card {
        border-radius: 1rem;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="container">
      <div class="nav">
        <div class="logo">AudioBeam</div>
        <div class="nav-links">
          <a href="#tinh-nang">Tính năng</a>
          <a href="#ung-dung">Ứng dụng</a>
          <a href="#bang-gia">Bảng giá</a>
          <a href="#lien-he">Liên hệ</a>
          <a href="#dang-ky" class="btn-primary">Dùng thử</a>
        </div>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <main class="container">
    <section class="hero" id="top">
      <div>
        <div class="badge">Bài tập cuối kỳ • Landing page</div>
        <h1>Giải pháp âm thanh gọn nhẹ cho nhóm làm truyền thông & video</h1>
        <p>AudioBeam giúp bạn thu – phát – trình bày nội dung âm thanh rõ, ấm, dùng được cho lớp học, workshop nhỏ, livestream hoặc quay dựng clip giới thiệu sản phẩm.</p>
        <div class="hero-actions">
          <a href="#dang-ky" class="btn-primary">Nhận demo miễn phí →</a>
          <a href="#bang-gia" class="btn-secondary">Xem bảng giá</a>
        </div>
      </div>
      <div class="hero-img">
        <div class="hero-card">
          <h3>Giao diện bản mẫu</h3>
          <p>Đây là khu vực bạn thay bằng ảnh chụp giao diện landing page của nhóm.</p>
          <div class="hero-metric">
            <div class="metric-box">
              <h4>+120</h4>
              <small>Dự án media</small>
            </div>
            <div class="metric-box">
              <h4>4.9★</h4>
              <small>Đánh giá nhóm</small>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Tính năng -->
  <section id="tinh-nang">
    <div class="container">
      <div class="title">
        <h2>Tính năng nổi bật</h2>
        <p>Tập trung vào 3 nhu cầu chính: trình bày, sản xuất nội dung, và truyền thông online.</p>
      </div>
      <div class="features">
        <div class="feature-card">
          <div class="feature-icon">🔊</div>
          <h3>Âm thanh rõ & ấm</h3>
          <p>Phù hợp phòng học / studio nhỏ, hạn chế méo tiếng, có lọc nhiễu cơ bản.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🎬</div>
          <h3>Tối ưu cho video</h3>
          <p>Đặt cạnh máy quay để lấy tiếng ổn định, dùng luôn cho reel, TikTok, video review.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">⚙️</div>
          <h3>Dễ tùy biến</h3>
          <p>Tích hợp tone, EQ cơ bản, cắm thêm micro / nhạc cụ, kết nối loa ngoài.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Ứng dụng -->
  <section id="ung-dung" style="background: var(--bg);">
    <div class="container two-cols">
      <div>
        <h2 style="font-size: 1.8rem; margin-bottom: .6rem;">Dùng trong những trường hợp nào?</h2>
        <p style="color: var(--muted);">Sinh viên ngành truyền thông, báo chí, công nghệ đa phương tiện, hoặc nhóm làm dự án học phần có thể dùng AudioBeam ở các tình huống sau:</p>
        <ul class="list">
          <li><span>✓</span><div>Quay clip giới thiệu sản phẩm/đồ án, cần tiếng sát người nói.</div></li>
          <li><span>✓</span><div>Livestream bán hàng, workshop online, học online.</div></li>
          <li><span>✓</span><div>Trình bày báo cáo nhóm, thuyết trình môn học, sự kiện nhỏ.</div></li>
          <li><span>✓</span><div>Thu âm podcast hoặc phỏng vấn tại chỗ (on-site).</div></li>
        </ul>
        <a href="#dang-ky" class="btn-primary" style="margin-top: 1.3rem;">Đăng ký nhận file hướng dẫn</a>
      </div>
      <div>
        <img src="https://images.unsplash.com/photo-1614680376573-df3480f0c6ff?auto=format&fit=crop&w=1000&q=60" alt="Sản phẩm audio" style="width:100%; border-radius: 1.1rem; border: 1px solid rgba(15,23,42,.03);">
      </div>
    </div>
  </section>

  <!-- Bảng giá -->
  <section id="bang-gia">
    <div class="container">
      <div class="title">
        <h2>Gói dành cho nhóm sinh viên</h2>
        <p>Chọn gói phù hợp với quy mô và thời gian làm bài tập cuối kỳ.</p>
      </div>
      <div class="pricing-wrap">
        <div class="price-card">
          <h3>Starter</h3>
          <p>Dùng thử 7 ngày</p>
          <div class="price-value">0đ <small>/ nhóm</small></div>
          <ul class="price-features">
            <li>• 1 tài liệu hướng dẫn setup</li>
            <li>• Mẫu nội dung landing (file này)</li>
            <li>• Hỗ trợ qua email</li>
          </ul>
          <a href="#dang-ky" class="btn-secondary">Lấy miễn phí</a>
        </div>
        <div class="price-card popular">
          <h3>Project</h3>
          <p>Dành cho bài tập cuối kỳ</p>
          <div class="price-value">99.000đ <small>/ nhóm</small></div>
          <ul class="price-features">
            <li>• Toàn bộ tính năng Starter</li>
            <li>• Ảnh minh họa sản phẩm</li>
            <li>• Feedback UI/UX nhanh 24h</li>
            <li>• Mẫu slide bảo vệ</li>
          </ul>
          <a href="#dang-ky" class="btn-primary">Chọn gói này →</a>
        </div>
        <div class="price-card">
          <h3>Production</h3>
          <p>Áp dụng khi triển khai thực tế</p>
          <div class="price-value">Liên hệ</div>
          <ul class="price-features">
            <li>• Tư vấn thiết bị audio</li>
            <li>• Thiết kế landing theo brand</li>
            <li>• Bảo trì 3 tháng</li>
          </ul>
          <a href="#lien-he" class="btn-secondary">Liên hệ tư vấn</a>
        </div>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section>
    <div class="container">
      <div class="title">
        <h2>Câu hỏi thường gặp</h2>
        <p>Giảng viên yêu cầu nộp link landing + 1 ảnh chụp giao diện ✔</p>
      </div>
      <div class="faq">
        <div class="faq-item">
          <h4>1. Em chỉ nộp 1 trang vậy có đủ không?</h4>
          <p>Landing page chuẩn chỉ cần 1 trang cuộn xuống. Trang này đã có: hero, tính năng, ứng dụng, bảng giá, form liên hệ → đủ cấu trúc để nộp.</p>
        </div>
        <div class="faq-item">
          <h4>2. Đổi nội dung sang sản phẩm khác được không?</h4>
          <p>Được. Bạn chỉ cần đổi tên “AudioBeam” và phần mô tả thành sản phẩm nhóm bạn làm (VD: podcast, video, dịch vụ truyền thông, sản phẩm audio DIY…)</p>
        </div>
        <div class="faq-item">
          <h4>3. Làm sao để có ảnh chụp giao diện?</h4>
          <p>Mở trang này trong trình duyệt → nhấn <b>Ctrl + Shift + S</b> hoặc dùng tính năng chụp màn hình → tải ảnh lên chỗ “Tệp đính kèm” rồi bấm “Xác nhận nộp bài”.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Form -->
  <section id="dang-ky" style="background: var(--bg);">
    <div class="container two-cols">
      <div>
        <h2 style="font-size: 1.7rem;">Đăng ký nhận mẫu + hướng dẫn</h2>
        <p style="color: var(--muted);">Điền thông tin để giảng viên / nhóm trưởng có thể xem lại.</p>
        <ul class="list">
          <li><span>1</span><div>Điền tên nhóm & tên thành viên.</div></li>
          <li><span>2</span><div>Ghi link landing page mà bạn đã up.</div></li>
          <li><span>3</span><div>Nhấn gửi.</div></li>
        </ul>
      </div>
      <div>
        <form style="background:#fff; padding:1.1rem 1.3rem 1rem; border-radius:1.1rem; border:1px solid rgba(15,23,42,.035); display:grid; gap:.6rem;">
          <label>Họ và tên</label>
          <input type="text" placeholder="VD: Nguyễn Văn A" style="padding:.55rem .65rem; border-radius:.55rem; border:1px solid rgba(15,23,42,.1);" required>
          <label>Email</label>
          <input type="email" placeholder="mail@sinhvien.edu.vn" style="padding:.55rem .65rem; border-radius:.55rem; border:1px solid rgba(15,23,42,.1);" required>
          <label>Link landing page</label>
          <input type="url" placeholder="https://..." style="padding:.55rem .65rem; border-radius:.55rem; border:1px solid rgba(15,23,42,.1);">
          <label>Ghi chú cho giảng viên</label>
          <textarea rows="3" placeholder="Nhóm 5 - Môn: Xây dựng landing page - Học kỳ 1/2025" style="padding:.55rem .65rem; border-radius:.55rem; border:1px solid rgba(15,23,42,.1);"></textarea>
          <button class="btn-primary" type="submit" style="justify-content:center; margin-top:.4rem;">Gửi thông tin</button>
        </form>
      </div>
    </div>
  </section>

  <!-- Liên hệ -->
  <section id="lien-he">
    <div class="container">
      <div class="title">
        <h2>Thông tin liên hệ nhóm</h2>
        <p>Thay bằng thông tin thật của nhóm bạn.</p>
      </div>
      <p style="text-align:center; color:var(--muted);">
        📞 097x xxx xxx • ✉️ nhomtruyen thong@sv.edu.vn • Địa chỉ: Phòng media, cơ sở A
      </p>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <div class="container footer-inner">
      <div>© 2025 AudioBeam Landing. Thiết kế bởi nhóm sinh viên.</div>
      <div>
        <a href="#top">Về đầu trang</a>
        <a href="#tinh-nang">Tính năng</a>
        <a href="#bang-gia">Bảng giá</a>
      </div>
    </div>
  </footer>

</body>
</html>
