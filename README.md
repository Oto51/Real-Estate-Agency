<!DOCTYPE html>
<html lang="ka">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>უძრავი ქონების CRM — მაკლერის ასისტენტი</title>
  <style>
    * { box-sizing: border-box; font-family: Arial, sans-serif; }
    body { margin: 0; background: #f3f5f8; color: #1f2937; }
    header {
      background: #111827;
      color: #fff;
      padding: 14px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }
    .header-left { display: flex; align-items: center; gap: 10px; }
    header h1 { margin: 0; font-size: 18px; }
    .btn-back {
      background: #1f2937;
      color: #fff;
      border: 1px solid #4b5563;
      padding: 7px 11px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
      font-size: 13px;
    }
    .btn-back:hover:not(:disabled) { background: #374151; }
    .btn-back:disabled { opacity: 0.35; cursor: not-allowed; }
    nav { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
    nav button {
      background: #2563eb;
      color: #fff;
      border: none;
      padding: 8px 12px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
      font-size: 12.5px;
    }
    nav button.secondary { background: #374151; }
    nav button.search-tab { background: #0d9488; }
    nav button.admin-tab { background: #7c3aed; }
    nav button.logout-btn { background: #dc2626; }
    nav button.active-tab { outline: 2px solid #93c5fd; }
    nav button:hover { opacity: 0.92; }

    .user-pill {
      background: #1f2937;
      border: 1px solid #374151;
      color: #e5e7eb;
      padding: 6px 10px;
      border-radius: 999px;
      font-size: 12px;
    }

    /* ავტორიზაცია */
    .auth-wrapper { max-width: 430px; margin: 60px auto; padding: 0 16px; }
    .auth-card {
      background: #fff; border-radius: 14px; padding: 28px;
      box-shadow: 0 6px 20px rgba(0,0,0,0.08);
    }
    .auth-card h2 { margin: 0 0 18px; color: #111827; text-align: center; }
    .auth-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 16px; }
    .auth-tabs button {
      padding: 10px; border: 1px solid #cbd5e1; background: #f8fafc;
      border-radius: 8px; font-weight: bold; cursor: pointer; color: #374151;
    }
    .auth-tabs button.active { background: #2563eb; color: #fff; border-color: #2563eb; }
    .auth-field { margin-bottom: 12px; }
    .auth-field label { display: block; font-size: 13px; font-weight: bold; margin-bottom: 4px; color: #374151; }
    .auth-error {
      background: #fef2f2; color: #b91c1c; border: 1px solid #fecaca;
      padding: 8px 10px; border-radius: 8px; font-size: 13px; margin-bottom: 12px;
    }

    .container { max-width: 1280px; margin: 20px auto; padding: 0 16px; }
    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 16px;
      margin-bottom: 22px;
    }
    .card {
      background: #fff; border-radius: 12px; padding: 18px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06); cursor: pointer;
      border: 2px solid transparent; transition: 0.15s;
    }
    .card:hover { border-color: #2563eb; }
    .card h2 { margin: 0 0 8px; font-size: 17px; color: #111827; }
    .count { font-size: 25px; font-weight: bold; color: #2563eb; margin-top: 10px; }
    .sub-count { font-size: 12.5px; color: #4b5563; margin-top: 4px; }

    .panel {
      background: #fff; border-radius: 12px; padding: 20px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06); margin-bottom: 20px;
      overflow-x: auto;
    }
    .section-subtitle {
      font-size: 14px; font-weight: bold; color: #1e3a8a;
      margin: 14px 0 8px; padding-bottom: 4px; border-bottom: 1px solid #e2e8f0;
    }
    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 10px;
      margin-bottom: 12px;
    }
    .field-group { display: flex; flex-direction: column; gap: 4px; }
    .field-group label { font-size: 12px; font-weight: bold; color: #475569; }
    input, select, textarea {
      width: 100%; padding: 8px 10px; border: 1px solid #cbd5e1;
      border-radius: 8px; font-size: 13.5px; background: #fff;
    }
    textarea { resize: vertical; min-height: 58px; }

    .split-payment-box {
      background: #f0fdf4; border: 1px solid #bbf7d0; border-radius: 10px;
      padding: 12px; margin-bottom: 12px;
    }

    .upload-dropzone {
      background: #f8fafc; border: 2px dashed #93c5fd; border-radius: 12px;
      padding: 14px; margin: 12px 0; transition: 0.15s;
    }
    .upload-dropzone.drag-over { background: #eff6ff; border-color: #2563eb; }
    .upload-top { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px; }
    .upload-title { font-size: 13.5px; font-weight: bold; color: #1e3a8a; }
    .btn-upload {
      background: #2563eb; color: #fff; border: none; padding: 8px 14px;
      border-radius: 8px; cursor: pointer; font-weight: bold; font-size: 13px;
    }
    .photo-preview-list { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px; }
    .thumb-wrap { position: relative; width: 72px; height: 72px; }
    .photo-thumb {
      width: 100%; height: 100%; object-fit: cover;
      border-radius: 8px; border: 1px solid #cbd5e1; cursor: pointer;
    }
    .btn-remove-photo {
      position: absolute; top: -6px; right: -6px; width: 20px; height: 20px;
      border-radius: 50%; border: none; background: #dc2626; color: #fff;
      font-weight: bold; font-size: 12px; cursor: pointer;
    }
    .table-thumbs { display: flex; gap: 4px; flex-wrap: wrap; }
    .table-thumb {
      width: 40px; height: 40px; object-fit: cover;
      border-radius: 6px; border: 1px solid #d1d5db; cursor: pointer;
    }
    .match-photos { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 8px; }
    .match-photo {
      width: 82px; height: 62px; object-fit: cover;
      border-radius: 8px; border: 1px solid #d1d5db; cursor: pointer;
    }

    .btn-primary {
      background: #16a34a; color: #fff; border: none; padding: 10px 18px;
      border-radius: 8px; cursor: pointer; font-weight: bold; font-size: 14px;
    }
    .btn-primary:disabled { opacity: 0.6; cursor: not-allowed; }
    .btn-secondary {
      background: #475569; color: #fff; border: none; padding: 9px 15px;
      border-radius: 8px; cursor: pointer; font-weight: bold; font-size: 13px;
    }
    .btn-danger {
      background: #dc2626; color: #fff; border: none; padding: 5px 9px;
      border-radius: 6px; cursor: pointer; font-size: 12px;
    }
    .btn-warn {
      background: #d97706; color: #fff; border: none; padding: 5px 9px;
      border-radius: 6px; cursor: pointer; font-size: 12px;
    }

    .toolbar {
      display: flex; flex-wrap: wrap; gap: 10px; align-items: center;
      justify-content: space-between; margin-bottom: 12px;
    }
    .toolbar-filters { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    .toolbar-filters select, .toolbar-filters input { width: auto; min-width: 170px; }

    .alert-dup {
      background: #fffbeb; border: 1px solid #fcd34d; color: #92400e;
      padding: 10px 12px; border-radius: 8px; font-size: 13px; margin-bottom: 12px;
    }

    table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 13px; }
    th, td { border-bottom: 1px solid #e5e7eb; padding: 9px 7px; text-align: left; vertical-align: top; }
    th { background: #f8fafc; white-space: nowrap; }
    .hidden { display: none !important; }

    .match-controls {
      background: #f8fafc; border: 1px solid #cbd5e1; border-radius: 10px;
      padding: 14px; margin-bottom: 16px;
      display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 12px; align-items: end;
    }
    .match-box {
      border: 1px solid #dbeafe; background: #eff6ff; border-radius: 10px;
      padding: 14px; margin-bottom: 14px;
    }
    .match-item {
      background: #fff; border-radius: 8px; padding: 10px 12px;
      margin-top: 8px; border-left: 4px solid #16a34a; font-size: 13.5px;
    }
    .partial-item {
      background: #fff; border-radius: 8px; padding: 10px 12px;
      margin-top: 8px; border-left: 4px solid #f59e0b; font-size: 13.5px;
    }

    .badge {
      display: inline-block; font-size: 11.5px; font-weight: bold;
      padding: 2px 8px; border-radius: 999px;
    }
    .badge-active { background: #dcfce7; color: #166534; }
    .badge-sold { background: #dbeafe; color: #1e40af; }
    .badge-cancelled { background: #fee2e2; color: #991b1b; }
    .badge-partial { background: #fef3c7; color: #92400e; }
    .badge-admin { background: #ede9fe; color: #5b21b6; }
    .badge-dup { background: #fef3c7; color: #b45309; border: 1px solid #f59e0b; }

    .search-results-grid {
      display: grid; grid-template-columns: 1fr 1fr; gap: 18px; margin-top: 16px;
    }
    @media (max-width: 860px) { .search-results-grid { grid-template-columns: 1fr; } }

    .lightbox {
      position: fixed; inset: 0; background: rgba(0, 0, 0, 0.82);
      display: flex; align-items: center; justify-content: center;
      z-index: 1000; padding: 20px;
    }
    .lightbox img { max-width: 92vw; max-height: 85vh; border-radius: 10px; }
    .lightbox-close {
      position: fixed; top: 18px; right: 24px; background: #fff; color: #111827;
      border: none; width: 38px; height: 38px; border-radius: 50%; font-size: 20px; font-weight: bold; cursor: pointer;
    }
  </style>
</head>
<body>

<!-- ავტორიზაცია / რეგისტრაცია -->
<div id="auth-screen" class="auth-wrapper">
  <div class="auth-card">
    <h2>უძრავი ქონების CRM</h2>

    <div class="auth-tabs">
      <button type="button" id="mode-login-btn" class="active">შესვლა</button>
      <button type="button" id="mode-register-btn">რეგისტრაცია</button>
    </div>

    <div id="auth-error" class="auth-error hidden"></div>

    <form id="auth-form">
      <div id="register-name-wrap" class="auth-field hidden">
        <label for="auth-name">სახელი და გვარი</label>
        <input type="text" id="auth-name" />
      </div>
      <div class="auth-field">
        <label for="auth-email">ელ-ფოსტა</label>
        <input type="email" id="auth-email" required />
      </div>
      <div class="auth-field">
        <label for="auth-password">პაროლი</label>
        <input type="password" id="auth-password" minlength="6" required />
      </div>
      <button type="submit" id="auth-submit-btn" class="btn-primary" style="width:100%;">შესვლა</button>
    </form>
  </div>
</div>

<!-- მთავარი CRM პლატფორმა -->
<div id="app-screen" class="hidden">
  <header>
    <div class="header-left">
      <button id="btn-back" type="button" class="btn-back">← უკან</button>
      <h1>უძრავი ქონების CRM</h1>
    </div>
    <nav>
      <button id="tab-home" type="button" class="secondary" data-page="home">მთავარი</button>
      <button id="tab-properties" type="button" data-page="properties">1. ქონების ბაზა</button>
      <button id="tab-clients" type="button" data-page="clients">2. კლიენტების ბაზა</button>
      <button id="tab-matches" type="button" data-page="matches">3.1 ავტომატური Matching</button>
      <button id="tab-search" type="button" class="search-tab" data-page="search">3.2 ინდივიდუალური ძიება</button>
      <button id="tab-users" type="button" class="admin-tab hidden" data-page="users">4. მომხმარებლები</button>
      <span id="current-user-label" class="user-pill"></span>
      <button id="btn-logout" type="button" class="logout-btn">გასვლა</button>
    </nav>
  </header>

  <div class="container">
    <!-- მთავარი -->
    <section id="page-home">
      <div class="cards">
        <div class="card" data-page="properties">
          <h2>1. უძრავი ქონების ბაზა</h2>
          <div class="count" id="stat-properties">0</div>
          <div class="sub-count" id="stat-properties-active">აქტიური: 0</div>
        </div>

        <div class="card" data-page="clients">
          <h2>2. კლიენტების ბაზა</h2>
          <div class="count" id="stat-clients">0</div>
        </div>

        <div class="card" data-page="matches">
          <h2>3.1 ავტომატური Matching</h2>
          <div class="count" id="stat-matches">0</div>
          <div class="sub-count" id="stat-matches-detail">ზუსტი: 0 | დიაპაზონში: 0</div>
        </div>

        <div class="card" data-page="search">
          <h2>3.2 ინდივიდუალური ძიება</h2>
          <div class="count" style="color:#0d9488;">ძიება →</div>
        </div>

        <div id="card-users" class="card hidden" data-page="users">
          <h2>4. მომხმარებლები</h2>
          <div class="count" id="stat-users">0</div>
        </div>
      </div>

      <div id="home-dup-warning" class="alert-dup hidden"></div>
    </section>

    <!-- გვერდი 1: უძრავი ქონების ბაზა -->
    <section id="page-properties" class="hidden">
      <div class="panel">
        <h2>ახალი უძრავი ქონების დამატება</h2>
        <form id="property-form">
          <div class="section-subtitle">1.1. ძირითადი ინფორმაცია</div>
          <div class="form-grid">
            <div class="field-group">
              <label>ქონების ტიპი *</label>
              <select id="prop-type" required>
                <option value="ბინა">ბინა</option>
                <option value="კერძო სახლი">კერძო სახლი</option>
                <option value="კომერციული ფართი">კომერციული ფართი</option>
                <option value="სასტუმრო">სასტუმრო</option>
                <option value="კოტეჯი">კოტეჯი</option>
                <option value="მიწის ნაკვეთი">მიწის ნაკვეთი</option>
              </select>
            </div>
            <div class="field-group">
              <label>ზუსტი მისამართი / ლოკაცია *</label>
              <input type="text" id="prop-address" required />
            </div>
            <div class="field-group">
              <label>საწყისი ფასი (დან) *</label>
              <input type="number" id="prop-price-from" min="1" step="any" required />
            </div>
            <div class="field-group">
              <label>ბოლო ფასი (მდე) *</label>
              <input type="number" id="prop-price-to" min="1" step="any" required />
            </div>
            <div class="field-group">
              <label>ვალუტა *</label>
              <select id="prop-currency" required>
                <option value="$">$ (USD)</option>
                <option value="₾">₾ (GEL)</option>
              </select>
            </div>
            <div class="field-group">
              <label>საერთო ფართობი (მ²) *</label>
              <input type="number" id="prop-area" min="1" step="any" required />
            </div>
            <div class="field-group">
              <label>სართული *</label>
              <input type="number" id="prop-floor" min="0" required />
            </div>
            <div class="field-group">
              <label>ოთახების რაოდენობა *</label>
              <input type="number" id="prop-rooms" min="0" required />
            </div>
            <div class="field-group">
              <label>საძინებლების რაოდენობა *</label>
              <input type="number" id="prop-bedrooms" min="0" required />
            </div>
            <div class="field-group">
              <label>აივნის არსებობა *</label>
              <select id="prop-balcony" required>
                <option value="კი">კი</option>
                <option value="არა">არა</option>
              </select>
            </div>
            <div class="field-group">
              <label>საკადასტრო კოდი</label>
              <input type="text" id="prop-cadastral" />
            </div>
            <div class="field-group">
              <label>1.2. ქონების მდგომარეობა *</label>
              <select id="prop-condition" required>
                <option value="ახალაშენებული">ახალაშენებული</option>
                <option value="ძველი აშენებული">ძველი აშენებული</option>
                <option value="სარემონტო">სარემონტო</option>
                <option value="გარემონტებული">გარემონტებული</option>
              </select>
            </div>
          </div>

          <div class="section-subtitle">1.3 & 1.4. მეპატრონე, აგენტი და სტატუსი</div>
          <div class="form-grid">
            <div class="field-group">
              <label>მეპატრონის სახელი და გვარი *</label>
              <input type="text" id="prop-owner-name" required />
            </div>
            <div class="field-group">
              <label>მეპატრონის საკონტაქტო ნომერი *</label>
              <input type="text" id="prop-owner-phone" required />
            </div>
            <div class="field-group">
              <label>პასუხისმგებელი აგენტი *</label>
              <input type="text" id="prop-agent" required />
            </div>
            <div class="field-group">
              <label>აგენტის საკომისიო (%)</label>
              <input type="number" id="prop-commission" min="0" max="100" step="any" />
            </div>
            <div class="field-group">
              <label>საბანკო ვალდებულებით დატვირთულია? *</label>
              <select id="prop-bank-loan" required>
                <option value="არა">არა</option>
                <option value="კი">კი</option>
              </select>
            </div>
            <div class="field-group">
              <label>ობიექტის სტატუსი *</label>
              <select id="prop-status" required>
                <option value="აქტიური">აქტიური</option>
                <option value="გაყიდული">გაყიდული</option>
                <option value="გაუქმებული">გაუქმებული</option>
              </select>
            </div>
          </div>

          <div class="field-group" style="margin-bottom:10px;">
            <label>სპეციფიკური ინფორმაცია / დამატებითი დეტალები</label>
            <textarea id="prop-info"></textarea>
          </div>

          <div id="prop-dropzone" class="upload-dropzone">
            <div class="upload-top">
              <div class="upload-title">ობიექტის ფოტოები</div>
              <button type="button" id="btn-pick-photos" class="btn-upload">+ ფოტოების არჩევა</button>
            </div>
            <input type="file" id="prop-photos" accept="image/*" multiple class="hidden" />
            <div id="prop-photo-preview" class="photo-preview-list"></div>
            <small id="prop-photo-status" style="display:block; margin-top:6px; color:#475569;"></small>
          </div>

          <button type="submit" id="prop-submit-btn" class="btn-primary">+ ობიექტის შენახვა ბაზაში</button>
        </form>
      </div>

      <div class="panel">
        <div class="toolbar">
          <h3 style="margin:0;">უძრავი ქონების ბაზა</h3>
          <div class="toolbar-filters">
            <select id="filter-prop-agent">
              <option value="">ყველა აგენტი</option>
            </select>
            <select id="filter-prop-status">
              <option value="">ყველა სტატუსი</option>
              <option value="აქტიური">აქტიური</option>
              <option value="გაყიდული">გაყიდული</option>
              <option value="გაუქმებული">გაუქმებული</option>
            </select>
            <input type="text" id="filter-prop-text" placeholder="ძიება..." />
          </div>
        </div>
        <div id="prop-dup-alert" class="alert-dup hidden"></div>
        <table>
          <thead>
            <tr>
              <th>#</th>
              <th>ფოტო</th>
              <th>ტიპი & მდგომარეობა</th>
              <th>მისამართი & საკადასტრო</th>
              <th>ფასი (დან - მდე)</th>
              <th>პარამეტრები</th>
              <th>მეპატრონე</th>
              <th>აგენტი & %</th>
              <th>ბანკი / სტატუსი</th>
              <th>დამატების დრო</th>
              <th>მოქმედება</th>
            </tr>
          </thead>
          <tbody id="properties-table"></tbody>
        </table>
      </div>
    </section>

    <!-- გვერდი 2: კლიენტების ბაზა -->
    <section id="page-clients" class="hidden">
      <div class="panel">
        <h2>ახალ
