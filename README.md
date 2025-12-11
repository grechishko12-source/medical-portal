# medical-portal[!doctype html.txt](https://github.com/user-attachments/files/24101608/doctype.html.txt)
<!doctype html>
<html lang="uk">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Портал медичних представників — Рофітіс · Фленокс · Хайфер</title>
<style>
  :root{
    --bg:#f4f7fb;
    --card:#ffffff;
    --accent:#2b6ea3;
    --accent-2:#6ea8c9;
    --muted:#6b7b88;
    --border:#e1e8ef;
    --shadow: 0 6px 18px rgba(43,110,163,0.08);
    --radius:12px;
    --max-width:1200px;
  }
  *{box-sizing:border-box}
  html,body{height:100%}
  body{
    margin:0;
    font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    background:linear-gradient(180deg,var(--bg),#eef4fb);
    color:#123;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    padding:24px;
    display:flex;
    justify-content:center;
  }
  .wrap{
    width:100%;
    max-width:var(--max-width);
    display:grid;
    grid-template-columns: 1fr 360px;
    gap:20px;
    align-items:start;
  }
  header{
    grid-column:1/-1;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:16px;
    margin-bottom:6px;
  }
  .brand{
    display:flex;
    gap:12px;
    align-items:center;
  }
  .logo{
    width:56px;
    height:56px;
    border-radius:10px;
    background:linear-gradient(135deg,var(--accent),var(--accent-2));
    display:flex;
    align-items:center;
    justify-content:center;
    color:white;
    font-weight:700;
    box-shadow:var(--shadow);
    flex-shrink:0;
  }
  h1{
    margin:0;
    font-size:18px;
    color:var(--accent);
    letter-spacing:0.2px;
  }
  p.lead{
    margin:0;
    color:var(--muted);
    font-size:13px;
  }

  .main{
    background:var(--card);
    border-radius:var(--radius);
    padding:18px;
    box-shadow:var(--shadow);
    border:1px solid var(--border);
  }
  .controls{
    display:flex;
    gap:12px;
    align-items:center;
    margin-bottom:14px;
    flex-wrap:wrap;
  }
  .drug-tabs{
    display:flex;
    gap:8px;
    background:transparent;
  }
  .tab{
    padding:8px 12px;
    border-radius:10px;
    background:transparent;
    border:1px solid transparent;
    color:var(--muted);
    cursor:pointer;
    font-weight:600;
    font-size:14px;
  }
  .tab.active{
    background:linear-gradient(180deg,rgba(110,168,201,0.12),rgba(43,110,163,0.06));
    color:var(--accent);
    border-color:rgba(43,110,163,0.12);
    box-shadow:0 4px 10px rgba(43,110,163,0.06);
  }

  .uploader{
    margin-top:8px;
    display:grid;
    grid-template-columns:1fr auto;
    gap:12px;
    align-items:center;
  }
  .dropzone{
    border:2px dashed var(--border);
    border-radius:10px;
    padding:14px;
    display:flex;
    gap:12px;
    align-items:center;
    background:linear-gradient(180deg,rgba(235,244,251,0.8),transparent);
    transition:all .18s ease;
    min-height:64px;
  }
  .dropzone.drag{
    border-color:var(--accent);
    box-shadow:0 8px 24px rgba(43,110,163,0.06);
  }
  .dz-text{
    color:var(--muted);
    font-size:14px;
  }
  .btn{
    background:var(--accent);
    color:white;
    padding:10px 14px;
    border-radius:10px;
    border:0;
    cursor:pointer;
    font-weight:600;
    box-shadow:0 6px 16px rgba(43,110,163,0.12);
  }
  .btn.ghost{
    background:transparent;
    color:var(--accent);
    border:1px solid rgba(43,110,163,0.08);
    box-shadow:none;
  }

  .files{
    margin-top:16px;
    display:grid;
    gap:10px;
  }
  .file-item{
    display:flex;
    gap:12px;
    align-items:center;
    padding:10px;
    border-radius:10px;
    border:1px solid var(--border);
    background:linear-gradient(180deg,#fff, #fbfdff);
  }
  .file-meta{
    flex:1;
    min-width:0;
  }
  .file-name{
    font-weight:600;
    color:#0f2b3f;
    font-size:14px;
    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
  }
  .file-sub{
    color:var(--muted);
    font-size:13px;
    margin-top:4px;
  }
  .file-actions{
    display:flex;
    gap:8px;
    align-items:center;
  }
  .small{
    font-size:13px;
    padding:8px 10px;
    border-radius:8px;
    border:1px solid var(--border);
    background:transparent;
    cursor:pointer;
    color:var(--accent);
  }
</style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo">MP</div>
        <div>
          <h1>Портал медичних представників</h1>
          <p class="lead">Рофітіс · Фленокс · Хайфер</p>
        </div>
      </div>
    </header>

    <div class="main">
      <div class="controls">
        <div class="drug-tabs">
          <button class="tab active" data-drug="rof">Рофітіс</button>
          <button class="tab" data-drug="fle">Фленокс</button>
          <button class="tab" data-drug="hai">Хайфер</button>
        </div>
      </div>

      <div class="uploader">
        <div class="dropzone" id="dropzone">
          <span class="dz-text">Перетягніть файл сюди або натисніть кнопку</span>
        </div>
        <button class="btn" id="uploadBtn">Завантажити</button>
      </div>

      <div class="files" id="fileList">
        <div class="file-item">
          <div class="file-meta">
            <div class="file-name">Інструкція.pdf</div>
            <div class="file-sub">1.2 MB · PDF</div>
          </div>
          <div class="file-actions">
            <button class="small">Відкрити</button>
            <button class="small">Видалити</button>
          </div>
        </div>
      </div>
    </div>
  </div>

<script>
  // Перемикання вкладок
  const tabs = document.querySelectorAll('.tab');
  tabs.forEach(tab => {
    tab.addEventListener('click', () => {
      tabs.forEach(t => t.classList.remove('active'));
      tab.classList.add('active');
      // Тут можна додати логіку для відображення файлів конкретного препарату
    });
  });

  // Drag & Drop
  const dropzone = document.getElementById('dropzone');
  dropzone.addEventListener('dragover', e => {
    e.preventDefault();
    dropzone.classList.add('drag');
  });
  dropzone.addEventListener('dragleave', () => {
    dropzone.classList.remove('drag');
  });
  dropzone.addEventListener('drop', e => {
    e.preventDefault();
    dropzone.classList.remove('drag');
    alert('Файл перетягнуто!');
    // Тут можна додати логіку для обробки файлу
  });

  // Кнопка завантаження
  document.getElementById('uploadBtn').addEventListener('click', () => {
    alert('Натиснута кнопка завантаження');
    // Тут можна додати логіку для вибору файлу через input
  });
