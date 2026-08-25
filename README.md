# aqarflow
https://github.com/hanyelawady95-bit/aqarflow.git
نظام إدارة الممتلكات العقارية - عقاري
# 🏠 عقاري - نظام إدارة الممتلكات العقارية

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>عقاري - نظام إدارة الممتلكات</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" />
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Cairo', 'Segoe UI', sans-serif;
            background: #f5f7fa;
            color: #1e293b;
            line-height: 1.6;
        }
        :root {
            --maroon: #8A1538;
            --maroon-dark: #5f0e26;
            --white: #ffffff;
            --shadow: 0 8px 20px rgba(0, 0, 0, 0.04);
            --radius: 18px;
        }

        .top-header {
            background: var(--white);
            padding: 12px 28px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(138, 21, 56, 0.08);
            flex-wrap: wrap;
            gap: 12px;
        }
        .logo-area {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .logo-icon {
            background: var(--maroon);
            color: white;
            width: 44px;
            height: 44px;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            font-weight: 700;
            box-shadow: 0 6px 14px rgba(138, 21, 56, 0.25);
        }
        .logo-text {
            font-size: 26px;
            font-weight: 800;
            color: var(--maroon);
        }
        .header-actions {
            display: flex;
            align-items: center;
            gap: 16px;
        }
        .user-profile {
            display: flex;
            align-items: center;
            gap: 10px;
            background: #e9edf2;
            padding: 4px 16px 4px 20px;
            border-radius: 40px;
            cursor: default;
        }
        .user-avatar {
            background: var(--maroon);
            color: white;
            width: 36px;
            height: 36px;
            border-radius: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
        }

        .app-layout {
            display: flex;
            min-height: calc(100vh - 80px);
        }
        .sidebar {
            width: 220px;
            background: var(--white);
            border-left: 1px solid #eef2f6;
            padding: 28px 16px;
            flex-shrink: 0;
        }
        .sidebar-item {
            display: flex;
            align-items: center;
            gap: 14px;
            padding: 12px 16px;
            border-radius: 14px;
            margin-bottom: 4px;
            color: #334155;
            font-weight: 500;
            cursor: pointer;
            transition: 0.15s;
        }
        .sidebar-item i {
            width: 24px;
            font-size: 18px;
            color: #64748b;
        }
        .sidebar-item.active {
            background: var(--maroon);
            color: white;
            box-shadow: 0 6px 14px rgba(138, 21, 56, 0.20);
        }
        .sidebar-item.active i {
            color: white;
        }
        .sidebar-item:hover:not(.active) {
            background: #f1f5f9;
        }

        .main-content {
            flex: 1;
            padding: 28px 32px;
            background: #f8fafc;
        }
        .page-title {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        /* البطاقات الأربع الرئيسية */
        .main-cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 24px;
            margin-bottom: 32px;
        }
        .main-card {
            background: var(--white);
            border-radius: var(--radius);
            padding: 24px 20px;
            box-shadow: var(--shadow);
            border: 1px solid #eef2f6;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        .main-card::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            left: 0;
            height: 4px;
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }
        .main-card:hover::before {
            transform: scaleX(1);
        }
        .main-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.08);
        }
        .main-card .icon {
            font-size: 42px;
            margin-bottom: 10px;
            display: block;
        }
        .main-card .title {
            font-size: 18px;
            font-weight: 700;
            color: #0f172a;
            margin-bottom: 4px;
        }
        .main-card .count {
            font-size: 13px;
            color: #64748b;
        }
        .main-card .count span {
            font-weight: 700;
            font-size: 16px;
        }

        .main-card.card-owner .icon { color: #2563eb; }
        .main-card.card-owner::before { background: #2563eb; }
        .main-card.card-tenant .icon { color: #16a34a; }
        .main-card.card-tenant::before { background: #16a34a; }
        .main-card.card-maintenance .icon { color: #eab308; }
        .main-card.card-maintenance::before { background: #eab308; }
        .main-card.card-cleaning .icon { color: #8b5cf6; }
        .main-card.card-cleaning::before { background: #8b5cf6; }

        .section-card {
            background: white;
            border-radius: var(--radius);
            padding: 20px 22px;
            box-shadow: var(--shadow);
            border: 1px solid #eef2f6;
            margin-bottom: 24px;
        }
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 16px;
        }
        .btn {
            background: var(--maroon);
            color: white;
            border: none;
            padding: 8px 20px;
            border-radius: 40px;
            font-weight: 600;
            font-size: 14px;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            cursor: pointer;
            transition: 0.15s;
            font-family: 'Cairo', sans-serif;
        }
        .btn-sm {
            padding: 4px 12px;
            font-size: 12px;
        }
        .btn-xs {
            padding: 2px 10px;
            font-size: 11px;
        }
        .btn:hover {
            background: var(--maroon-dark);
        }
        .btn-outline {
            background: transparent;
            border: 1.5px solid var(--maroon);
            color: var(--maroon);
        }
        .btn-outline:hover {
            background: #fef2f4;
        }
        .btn-success {
            background: #16a34a;
        }
        .btn-success:hover {
            background: #15803d;
        }
        .btn-danger {
            background: #dc2626;
        }
        .btn-danger:hover {
            background: #b91c1c;
        }
        .btn-warning {
            background: #eab308;
        }
        .btn-warning:hover {
            background: #ca8a04;
        }
        .btn-blue {
            background: #2563eb;
        }
        .btn-blue:hover {
            background: #1d4ed8;
        }
        .btn-purple {
            background: #8b5cf6;
        }
        .btn-purple:hover {
            background: #7c3aed;
        }

        .table-wrap {
            overflow-x: auto;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 14px;
        }
        th {
            text-align: right;
            padding: 10px 8px;
            background: #f8fafc;
            color: #475569;
            font-weight: 600;
            border-bottom: 2px solid #e9edf2;
        }
        td {
            padding: 10px 8px;
            border-bottom: 1px solid #eef2f6;
        }
        .status-badge {
            padding: 3px 10px;
            border-radius: 40px;
            font-size: 11px;
            font-weight: 600;
            background: #e9edf2;
        }
        .status-active {
            background: #d1fae5;
            color: #065f46;
        }
        .status-inactive {
            background: #fee2e2;
            color: #991b1b;
        }
        .status-pending {
            background: #fef9c3;
            color: #854d0e;
        }
        .status-approved {
            background: #dbeafe;
            color: #1e4a7a;
        }
        .status-completed {
            background: #d1fae5;
            color: #065f46;
        }

        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.5);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            backdrop-filter: blur(4px);
        }
        .modal-overlay.active {
            display: flex;
        }
        .modal {
            background: white;
            padding: 28px;
            border-radius: 24px;
            width: 90%;
            max-width: 500px;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.2);
        }
        .modal h3 {
            margin-bottom: 16px;
            color: var(--maroon);
        }
        .modal label {
            display: block;
            margin-top: 10px;
            font-weight: 600;
            font-size: 14px;
            color: #475569;
        }
        .modal input,
        .modal select,
        .modal textarea {
            width: 100%;
            padding: 8px 12px;
            margin-top: 4px;
            border: 1px solid #d1d9e6;
            border-radius: 10px;
            font-size: 14px;
            font-family: 'Cairo', sans-serif;
        }
        .modal .btn {
            margin-top: 14px;
            width: 100%;
            justify-content: center;
        }
        .modal .btn-close {
            background: #e9edf2;
            color: #475569;
        }
        .modal .btn-close:hover {
            background: #d1d9e6;
        }

        .login-overlay {
            position: fixed;
            inset: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 999;
        }
        .login-card {
            background: white;
            padding: 35px;
            border-radius: 24px;
            width: 380px;
            max-width: 95%;
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.3);
            animation: slideUp 0.5s ease;
        }
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .login-card h2 {
            margin-bottom: 4px;
            color: var(--maroon);
            text-align: center;
            font-size: 26px;
        }
        .login-card .subtitle {
            color: #64748b;
            font-size: 13px;
            text-align: center;
            margin-bottom: 20px;
        }
        .login-card input {
            width: 100%;
            padding: 10px 14px;
            margin-bottom: 12px;
            border: 2px solid #e2e8f0;
            border-radius: 10px;
            font-size: 15px;
            font-family: 'Cairo', sans-serif;
            transition: 0.2s;
            background: #f8fafc;
        }
        .login-card input:focus {
            outline: none;
            border-color: var(--maroon);
            background: white;
        }
        .login-card .btn {
            width: 100%;
            justify-content: center;
            padding: 12px;
            font-size: 16px;
            border-radius: 10px;
        }
        .login-card .demo-info {
            margin-top: 16px;
            font-size: 12px;
            color: #64748b;
            text-align: center;
            background: #f8fafc;
            padding: 12px;
            border-radius: 10px;
            border: 1px solid #e9edf2;
        }
        .login-card .demo-info .row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 3px 0;
            border-bottom: 1px dashed #e9edf2;
        }
        .login-card .demo-info .row:last-child {
            border-bottom: none;
        }
        .login-card .demo-info .highlight {
            color: var(--maroon);
            font-weight: 600;
        }
        .login-card .demo-info .badge-role {
            background: var(--maroon);
            color: white;
            padding: 1px 8px;
            border-radius: 20px;
            font-size: 10px;
        }
        #loginError {
            color: #dc2626;
            margin-top: 6px;
            font-size: 13px;
            text-align: center;
            background: #fee2e2;
            padding: 6px;
            border-radius: 8px;
            display: none;
        }
        #loginError.show {
            display: block;
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        .section-hidden {
            display: none;
        }

        .request-card {
            background: #f8fafc;
            border-radius: 10px;
            padding: 14px;
            margin-bottom: 10px;
            border-right: 4px solid var(--maroon);
        }
        .request-card .request-title {
            font-weight: 600;
            font-size: 15px;
        }
        .request-card .request-details {
            font-size: 13px;
            color: #64748b;
            margin-top: 2px;
        }
        .request-card .request-actions {
            margin-top: 6px;
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
        }

        @media (max-width: 768px) {
            .sidebar { display: none; }
            .main-content { padding: 16px; }
            .main-cards-grid { grid-template-columns: 1fr 1fr; }
            .grid-2 { grid-template-columns: 1fr; }
            .login-card { padding: 24px 20px; }
        }
        @media (max-width: 480px) {
            .main-cards-grid { grid-template-columns: 1fr; }
        }

        .mobile-nav {
            display: none;
            gap: 8px;
            overflow-x: auto;
            padding: 6px 0 12px;
            border-bottom: 1px solid #eef2f6;
            margin-bottom: 16px;
            flex-wrap: nowrap;
        }
        .mobile-nav .pill {
            background: white;
            padding: 5px 14px;
            border-radius: 40px;
            white-space: nowrap;
            font-weight: 500;
            border: 1px solid #e2e8f0;
            font-size: 13px;
            cursor: pointer;
        }
        .mobile-nav .pill.active {
            background: var(--maroon);
            color: white;
            border-color: var(--maroon);
        }
        @media (max-width: 768px) {
            .mobile-nav { display: flex; }
        }
        .text-muted { color: #64748b; }

        .welcome-banner {
            background: linear-gradient(135deg, var(--maroon), var(--maroon-dark));
            color: white;
            padding: 16px 20px;
            border-radius: var(--radius);
            margin-bottom: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }
        .welcome-banner h3 { font-size: 18px; font-weight: 700; }
        .welcome-banner p { opacity: 0.9; font-size: 13px; }

        /* تنبيه الطلبات الجديدة */
        .notif-badge {
            background: #dc2626;
            color: white;
            border-radius: 50%;
            padding: 2px 8px;
            font-size: 11px;
            margin-right: 4px;
        }
    </style>
</head>
<body>

    <!-- شاشة تسجيل الدخول -->
    <div id="loginOverlay" class="login-overlay">
        <div class="login-card">
            <h2><i class="fas fa-home" style="color:var(--maroon);"></i> عقاري</h2>
            <div class="subtitle">نظام إدارة الممتلكات العقارية</div>
            <input type="email" id="loginEmail" placeholder="البريد الإلكتروني" value="admin@aqar.com" />
            <input type="password" id="loginPassword" placeholder="كلمة المرور" value="password123" />
            <button class="btn" id="loginBtn"><i class="fas fa-sign-in-alt"></i> دخول</button>
            <div id="loginError"></div>
            <div class="demo-info">
                <div style="font-weight:600;margin-bottom:6px;color:#0f172a;">👥 حسابات تجريبية</div>
                <div class="row"><span><span class="highlight">admin@aqar.com</span></span><span class="badge-role">مدير</span></div>
                <div class="row"><span><span class="highlight">owner@aqar.com</span></span><span class="badge-role">مالك</span></div>
                <div class="row"><span><span class="highlight">tenant@aqar.com</span></span><span class="badge-role">مستأجر</span></div>
                <div class="row"><span><span class="highlight">maintenance@aqar.com</span></span><span class="badge-role">صيانة</span></div>
                <div class="row"><span><span class="highlight">cleaning@aqar.com</span></span><span class="badge-role">نظافة</span></div>
                <div style="margin-top:6px;font-size:11px;color:#94a3b8;">🔑 جميع الحسابات: password123</div>
            </div>
        </div>
    </div>

    <!-- التطبيق -->
    <div id="app" style="display:none;">
        <header class="top-header">
            <div class="logo-area">
                <div class="logo-icon">ع</div>
                <div class="logo-text">عقاري</div>
            </div>
            <div class="header-actions">
                <span style="font-size:13px;background:#eef2f6;padding:2px 12px;border-radius:40px;" id="userRoleBadge">مدير</span>
                <div class="user-profile">
                    <span id="userNameDisplay">أحمد</span>
                    <div class="user-avatar">أ</div>
                    <button class="btn btn-sm btn-outline" id="logoutBtn" style="padding:2px 10px;font-size:12px;"><i class="fas fa-sign-out-alt"></i></button>
                </div>
            </div>
        </header>

        <div class="app-layout">
            <nav class="sidebar">
                <div class="sidebar-item active" data-section="dashboard"><i class="fas fa-home"></i> الرئيسية</div>
                <div class="sidebar-item" data-section="owners"><i class="fas fa-user-tie"></i> مالك عقار</div>
                <div class="sidebar-item" data-section="tenants"><i class="fas fa-user-friends"></i> مستأجر</div>
                <div class="sidebar-item" data-section="maintenance"><i class="fas fa-tools"></i> شركات صيانة</div>
                <div class="sidebar-item" data-section="cleaning"><i class="fas fa-broom"></i> شركات نظافة</div>
            </nav>

            <main class="main-content">
                <div class="mobile-nav">
                    <span class="pill active" data-section="dashboard"><i class="fas fa-home"></i> الرئيسية</span>
                    <span class="pill" data-section="owners"><i class="fas fa-user-tie"></i> مالك</span>
                    <span class="pill" data-section="tenants"><i class="fas fa-user"></i> مستأجر</span>
                    <span class="pill" data-section="maintenance"><i class="fas fa-tools"></i> صيانة</span>
                    <span class="pill" data-section="cleaning"><i class="fas fa-broom"></i> نظافة</span>
                </div>

                <!-- الرئيسية -->
                <div id="section-dashboard">
                    <div class="welcome-banner">
                        <div>
                            <h3 id="welcomeTitle">🌙 مرحباً بك في عقاري</h3>
                            <p id="welcomeSubtitle">نظام إدارة الممتلكات العقارية الذكي - قطر</p>
                        </div>
                        <button class="btn" onclick="location.reload()"><i class="fas fa-sync"></i> تحديث</button>
                    </div>

                    <div class="main-cards-grid">
                        <div class="main-card card-owner" onclick="showSection('owners')">
                            <span class="icon"><i class="fas fa-user-tie"></i></span>
                            <div class="title">مالك عقار</div>
                            <div class="count">عدد الملاك: <span id="ownerCount">0</span></div>
                        </div>
                        <div class="main-card card-tenant" onclick="showSection('tenants')">
                            <span class="icon"><i class="fas fa-user-friends"></i></span>
                            <div class="title">مستأجر</div>
                            <div class="count">عدد المستأجرين: <span id="tenantCount">0</span></div>
                        </div>
                        <div class="main-card card-maintenance" onclick="showSection('maintenance')">
                            <span class="icon"><i class="fas fa-tools"></i></span>
                            <div class="title">شركات صيانة</div>
                            <div class="count">عدد الشركات: <span id="maintenanceCount">0</span></div>
                        </div>
                        <div class="main-card card-cleaning" onclick="showSection('cleaning')">
                            <span class="icon"><i class="fas fa-broom"></i></span>
                            <div class="title">شركات نظافة</div>
                            <div class="count">عدد الشركات: <span id="cleaningCount">0</span></div>
                        </div>
                    </div>

                    <!-- عرض الطلبات في الرئيسية للمالك فقط -->
                    <div id="ownerRequestsSection" style="display:none;">
                        <div class="section-card">
                            <div class="section-header">
                                <h4><i class="fas fa-clipboard-list" style="color:var(--maroon);"></i> طلبات الصيانة الواردة</h4>
                            </div>
                            <div id="ownerRequestsList"></div>
                        </div>
                    </div>

                    <div class="grid-2">
                        <div class="section-card" style="margin:0;">
                            <div class="section-header"><h4><i class="fas fa-bell" style="color:var(--maroon);"></i> التنبيهات</h4></div>
                            <div id="notificationsList"></div>
                        </div>
                    </div>
                </div>

                <!-- مالك عقار -->
                <div id="section-owners" class="section-hidden">
                    <div class="page-title">الملاك <button class="btn btn-blue" id="addOwnerBtn"><i class="fas fa-plus"></i> إضافة مالك</button></div>
                    <div class="section-card">
                        <div class="table-wrap">
                            <table>
                                <thead><tr><th>الاسم</th><th>الجوال</th><th>البريد</th><th>عدد العقارات</th><th>الحالة</th><th>الإجراءات</th></tr></thead>
                                <tbody id="ownerTableBody"></tbody>
                            </table>
                        </div>
                    </div>
                    <!-- طلبات الصيانة للمالك -->
                    <div class="section-card">
                        <div class="section-header">
                            <h4><i class="fas fa-clipboard-list" style="color:var(--maroon);"></i> طلبات الصيانة الواردة</h4>
                        </div>
                        <div id="ownerRequestsTable"></div>
                    </div>
                </div>

                <!-- مستأجر -->
                <div id="section-tenants" class="section-hidden">
                    <div class="page-title">المستأجرين <button class="btn btn-success" id="addTenantBtn"><i class="fas fa-plus"></i> إضافة مستأجر</button></div>
                    <div class="section-card">
                        <div class="table-wrap">
                            <table>
                                <thead><tr><th>الاسم</th><th>الجوال</th><th>البريد</th><th>الوحدة</th><th>الحالة</th><th>الإجراءات</th></tr></thead>
                                <tbody id="tenantTableBody"></tbody>
                            </table>
                        </div>
                    </div>
                    <!-- طلب صيانة للمستأجر -->
                    <div class="section-card">
                        <div class="section-header">
                            <h4><i class="fas fa-tools" style="color:var(--maroon);"></i> طلب صيانة</h4>
                            <button class="btn btn-success" id="addRequestBtn"><i class="fas fa-plus"></i> طلب جديد</button>
                        </div>
                        <div id="tenantRequestsTable"></div>
                    </div>
                </div>

                <!-- شركات صيانة -->
                <div id="section-maintenance" class="section-hidden">
                    <div class="page-title">شركات الصيانة <button class="btn btn-warning" id="addMaintenanceBtn"><i class="fas fa-plus"></i> إضافة شركة</button></div>
                    <div class="section-card">
                        <div class="table-wrap">
                            <table>
                                <thead><tr><th>اسم الشركة</th><th>رقم الهاتف</th><th>البريد</th><th>التخصص</th><th>الحالة</th><th>الإجراءات</th></tr></thead>
                                <tbody id="maintenanceTableBody"></tbody>
                            </table>
                        </div>
                    </div>
                    <!-- طلبات الصيانة للشركة -->
                    <div class="section-card">
                        <div class="section-header">
                            <h4><i class="fas fa-clipboard-list" style="color:var(--maroon);"></i> طلبات الصيانة المستلمة</h4>
                        </div>
                        <div id="maintenanceRequestsTable"></div>
                    </div>
                </div>

                <!-- شركات نظافة -->
                <div id="section-cleaning" class="section-hidden">
                    <div class="page-title">شركات النظافة <button class="btn btn-purple" id="addCleaningBtn"><i class="fas fa-plus"></i> إضافة شركة</button></div>
                    <div class="section-card">
                        <div class="table-wrap">
                            <table>
                                <thead><tr><th>اسم الشركة</th><th>رقم الهاتف</th><th>البريد</th><th>الخدمات</th><th>الحالة</th><th>الإجراءات</th></tr></thead>
                                <tbody id="cleaningTableBody"></tbody>
                            </table>
                        </div>
                    </div>
                    <!-- طلبات الصيانة للشركة -->
                    <div class="section-card">
                        <div class="section-header">
                            <h4><i class="fas fa-clipboard-list" style="color:var(--maroon);"></i> طلبات الصيانة المستلمة</h4>
                        </div>
                        <div id="cleaningRequestsTable"></div>
                    </div>
                </div>
            </main>
        </div>
    </div>

    <!-- النافذة المنبثقة -->
    <div class="modal-overlay" id="modalOverlay">
        <div class="modal" id="modalContent">
            <h3 id="modalTitle">إضافة</h3>
            <div id="modalBody"></div>
            <button class="btn btn-close" id="modalCloseBtn"><i class="fas fa-times"></i> إغلاق</button>
        </div>
    </div>

    <script>
        // =============================================
        // قاعدة البيانات
        // =============================================
        class Database {
            constructor() {
                this.initData();
            }

            initData() {
                if (!localStorage.getItem('aqarflow_data')) {
                    const data = {
                        users: [
                            { id: '1', email: 'admin@aqar.com', full_name: 'مدير النظام', role: 'super_admin',
                                password: 'password123' },
                            { id: '2', email: 'owner@aqar.com', full_name: 'مالك العقار', role: 'property_owner',
                                password: 'password123' },
                            { id: '3', email: 'tenant@aqar.com', full_name: 'المستأجر', role: 'tenant',
                                password: 'password123' },
                            { id: '4', email: 'maintenance@aqar.com', full_name: 'شركة الصيانة',
                                role: 'maintenance_company', password: 'password123' },
                            { id: '5', email: 'cleaning@aqar.com', full_name: 'شركة النظافة', role: 'cleaning_company',
                                password: 'password123' }
                        ],
                        owners: [
                            { id: 'o1', name: 'عبدالله المهندي', phone: '55512345', email: 'abdullah@email.com',
                                properties: 3, status: 'نشط' },
                            { id: 'o2', name: 'سارة الكواري', phone: '55523456', email: 'sara@email.com',
                                properties: 2, status: 'نشط' }
                        ],
                        tenants: [
                            { id: 't1', name: 'محمد المريخي', phone: '55545678', email: 'mohamed@email.com',
                                unit: 'برج اللؤلؤة - 1204', status: 'نشط' },
                            { id: 't2', name: 'نورة العتيبي', phone: '55556789', email: 'noura@email.com',
                                unit: 'مجمع الريان - B14', status: 'نشط' }
                        ],
                        maintenance_companies: [
                            { id: 'm1', name: 'شركة الصيانة المتكاملة', phone: '55578901',
                                email: 'info@maintenance.com', specialty: 'كهرباء - سباكة', status: 'نشط' },
                            { id: 'm2', name: 'مؤسسة التكييف الحديث', phone: '55589012', email: 'ac@modern.com',
                                specialty: 'تكييف - تبريد', status: 'نشط' }
                        ],
                        cleaning_companies: [
                            { id: 'c1', name: 'شركة النظافة المثالية', phone: '55590123', email: 'info@ideal.com',
                                services: 'نظافة عامة - تعقيم', status: 'نشط' },
                            { id: 'c2', name: 'مؤسسة التنظيف الأخضر', phone: '55601234', email: 'green@clean.com',
                                services: 'نظافة خارجية - كنس', status: 'نشط' }
                        ],
                        requests: [
                            { id: 'r1', tenant_id: 't1', unit: 'برج اللؤلؤة - 1204',
                                description: 'تسريب مياه من الحمام الرئيسي', status: 'جديد', price: null,
                                maintenance_id: null, cleaning_id: null, created: '2024-12-10' },
                            { id: 'r2', tenant_id: 't2', unit: 'مجمع الريان - B14',
                                description: 'عطل في مكيف الهواء', status: 'قيد المراجعة', price: 1500,
                                maintenance_id: 'm1', cleaning_id: null, created: '2024-12-12' }
                        ],
                        notifications: [
                            { id: 'n1', message: 'طلب صيانة جديد من محمد المريخي' },
                            { id: 'n2', message: 'تم تقديم عرض سعر من شركة الصيانة المتكاملة' }
                        ]
                    };
                    localStorage.setItem('aqarflow_data', JSON.stringify(data));
                }
            }

            getTable(name) { return JSON.parse(localStorage.getItem('aqarflow_data'))[name] || []; }
            saveTable(name, data) {
                const all = JSON.parse(localStorage.getItem('aqarflow_data'));
                all[name] = data;
                localStorage.setItem('aqarflow_data', JSON.stringify(all));
            }
            insert(name, record) {
                const table = this.getTable(name);
                const newRecord = { ...record, id: Date.now().toString(36) + Math.random().toString(36).substr(2, 4) };
                table.push(newRecord);
                this.saveTable(name, table);
                return newRecord;
            }
            update(name, id, updates) {
                const table = this.getTable(name);
                const idx = table.findIndex(i => i.id === id);
                if (idx !== -1) {
                    table[idx] = { ...table[idx], ...updates };
                    this.saveTable(name, table);
                    return table[idx];
                }
                return null;
            }
            delete(name, id) {
                const table = this.getTable(name);
                this.saveTable(name, table.filter(i => i.id !== id));
            }
            getById(name, id) {
                return this.getTable(name).find(i => i.id === id) || null;
            }
        }

        const db = new Database();
        let currentUser = null;
        let userRole = null;

        const loginOverlay = document.getElementById('loginOverlay');
        const app = document.getElementById('app');
        const loginEmail = document.getElementById('loginEmail');
        const loginPassword = document.getElementById('loginPassword');
        const loginBtn = document.getElementById('loginBtn');
        const loginError = document.getElementById('loginError');
        const logoutBtn = document.getElementById('logoutBtn');
        const userNameDisplay = document.getElementById('userNameDisplay');
        const userRoleBadge = document.getElementById('userRoleBadge');
        const modalOverlay = document.getElementById('modalOverlay');

        // =============================================
        // المصادقة
        // =============================================
        function signIn(email, password) {
            const users = db.getTable('users');
            const user = users.find(u => u.email === email && u.password === password);

            if (!user) {
                loginError.textContent = '❌ البريد الإلكتروني أو كلمة المرور غير صحيحة';
                loginError.className = 'show';
                return false;
            }

            currentUser = user;
            userRole = user.role;
            userNameDisplay.textContent = user.full_name;
            userRoleBadge.textContent = getRoleLabel(userRole);

            document.getElementById('welcomeTitle').textContent = `🌙 مرحباً ${user.full_name}`;
            document.getElementById('welcomeSubtitle').textContent =
                `نظام إدارة الممتلكات العقارية الذكي - قطر (${getRoleLabel(userRole)})`;

            sessionStorage.setItem('aqarflow_user', JSON.stringify({ id: user.id }));

            loginError.className = '';
            loginError.textContent = '';
            return true;
        }

        function signOut() {
            currentUser = null;
            userRole = null;
            sessionStorage.removeItem('aqarflow_user');
            loginOverlay.style.display = 'flex';
            app.style.display = 'none';
            loginEmail.value = 'admin@aqar.com';
            loginPassword.value = 'password123';
            loginError.className = '';
            loginError.textContent = '';
        }

        function getRoleLabel(role) {
            const labels = {
                'super_admin': 'مدير عام',
                'property_owner': 'مالك عقار',
                'tenant': 'مستأجر',
                'maintenance_company': 'شركة صيانة',
                'cleaning_company': 'شركة نظافة'
            };
            return labels[role] || role;
        }

        function checkSession() {
            const savedUser = sessionStorage.getItem('aqarflow_user');
            if (savedUser) {
                try {
                    const { id } = JSON.parse(savedUser);
                    const user = db.getById('users', id);
                    if (user) {
                        currentUser = user;
                        userRole = user.role;
                        userNameDisplay.textContent = user.full_name;
                        userRoleBadge.textContent = getRoleLabel(userRole);
                        document.getElementById('welcomeTitle').textContent = `🌙 مرحباً ${user.full_name}`;
                        document.getElementById('welcomeSubtitle').textContent =
                            `نظام إدارة الممتلكات العقارية الذكي - قطر (${getRoleLabel(userRole)})`;
                        loginOverlay.style.display = 'none';
                        app.style.display = 'block';
                        loadDashboard();
                        setupNavigation();
                        return;
                    }
                } catch (e) {}
            }
            loginOverlay.style.display = 'flex';
            app.style.display = 'none';
        }

        loginBtn.addEventListener('click', function() {
            const email = loginEmail.value.trim();
            const password = loginPassword.value.trim();
            if (!email || !password) {
                loginError.textContent = '❌ يرجى إدخال البريد الإلكتروني وكلمة المرور';
                loginError.className = 'show';
                return;
            }
            const ok = signIn(email, password);
            if (ok) {
                loginOverlay.style.display = 'none';
                app.style.display = 'block';
                loadDashboard();
                setupNavigation();
            }
        });

        loginEmail.addEventListener('keypress', function(e) { if (e.key === 'Enter') loginBtn.click(); });
        loginPassword.addEventListener('keypress', function(e) { if (e.key === 'Enter') loginBtn.click(); });
        logoutBtn.addEventListener('click', signOut);

        // =============================================
        // التنقل
        // =============================================
        function setupNavigation() {
            const sections = ['dashboard', 'owners', 'tenants', 'maintenance', 'cleaning'];
            const sidebarItems = document.querySelectorAll('.sidebar-item');
            const mobilePills = document.querySelectorAll('.mobile-nav .pill');

            window.showSection = function(section) {
                sections.forEach(s => {
                    const el = document.getElementById(`section-${s}`);
                    if (el) {
                        el.style.display = (s === 'dashboard' && section === 'dashboard') ? 'block' :
                            (s === section) ? 'block' : 'none';
                    }
                });

                sidebarItems.forEach(item => {
                    item.classList.toggle('active', item.dataset.section === section);
                });
                mobilePills.forEach(pill => {
                    pill.classList.toggle('active', pill.dataset.section === section);
                });

                if (section === 'owners') { loadOwners();
                    loadOwnerRequests(); }
                if (section === 'tenants') { loadTenants();
                    loadTenantRequests(); }
                if (section === 'maintenance') { loadMaintenanceCompanies();
                    loadMaintenanceRequests(); }
                if (section === 'cleaning') { loadCleaningCompanies();
                    loadCleaningRequests(); }
            };

            sidebarItems.forEach(item => {
                item.addEventListener('click', function() {
                    window.showSection(this.dataset.section);
                });
            });
            mobilePills.forEach(pill => {
                pill.addEventListener('click', function() {
                    window.showSection(this.dataset.section);
                });
            });

            window.showSection('dashboard');
        }

        // =============================================
        // لوحة القيادة
        // =============================================
        function loadDashboard() {
            const owners = db.getTable('owners');
            const tenants = db.getTable('tenants');
            const maintenance = db.getTable('maintenance_companies');
            const cleaning = db.getTable('cleaning_companies');
            const requests = db.getTable('requests');

            document.getElementById('ownerCount').textContent = owners.length;
            document.getElementById('tenantCount').textContent = tenants.length;
            document.getElementById('maintenanceCount').textContent = maintenance.length;
            document.getElementById('cleaningCount').textContent = cleaning.length;

            // عرض طلبات الصيانة للمالك في الرئيسية
            const ownerSection = document.getElementById('ownerRequestsSection');
            const ownerList = document.getElementById('ownerRequestsList');

            if (userRole === 'property_owner' || userRole === 'super_admin') {
                ownerSection.style.display = 'block';
                const newRequests = requests.filter(r => r.status === 'جديد');
                if (newRequests.length === 0) {
                    ownerList.innerHTML = '<p class="text-muted">لا توجد طلبات صيانة جديدة</p>';
                } else {
                    ownerList.innerHTML = newRequests.map(r => {
                        const tenant = db.getById('tenants', r.tenant_id);
                        return `
                            <div class="request-card">
                                <div class="request-title">${r.description}</div>
                                <div class="request-details">من: ${tenant?.name || 'مستأجر'} | الوحدة: ${r.unit}</div>
                                <div class="request-actions">
                                    <button class="btn btn-xs btn-warning" onclick="assignToMaintenance('${r.id}')">تحويل لصيانة</button>
                                    <button class="btn btn-xs btn-purple" onclick="assignToCleaning('${r.id}')">تحويل لنظافة</button>
                                    <button class="btn btn-xs btn-outline" onclick="viewRequest('${r.id}')">عرض</button>
                                </div>
                            </div>
                        `;
                    }).join('');
                }
            } else {
                ownerSection.style.display = 'none';
            }

            // التنبيهات
            const notifications = db.getTable('notifications');
            const notifList = document.getElementById('notificationsList');
            if (notifications.length === 0) {
                notifList.innerHTML = '<p class="text-muted">لا توجد تنبيهات</p>';
            } else {
                notifList.innerHTML = notifications.slice(-3).map(n =>
                    `<p style="padding:4px 0;border-bottom:1px solid #f1f5f9;"><i class="fas fa-info-circle" style="color:var(--maroon);"></i> ${n.message}</p>`
                ).join('');
            }
        }

        // =============================================
        // إدارة الملاك
        // =============================================
        function loadOwners() {
            const owners = db.getTable('owners');
            const tbody = document.getElementById('ownerTableBody');
            tbody.innerHTML = '';
            if (owners.length === 0) {
                tbody.innerHTML = '<tr><td colspan="6" class="text-muted">لا يوجد ملاك</td></tr>';
                return;
            }
            owners.forEach(o => {
                tbody.innerHTML += `
                    <tr>
                        <td>${o.name}</td>
                        <td>${o.phone || '—'}</td>
                        <td>${o.email || '—'}</td>
                        <td>${o.properties || 0}</td>
                        <td><span class="status-badge ${o.status === 'نشط' ? 'status-active' : 'status-inactive'}">${o.status || 'نشط'}</span></td>
                        <td>
                            <button class="btn btn-sm btn-outline" onclick="editOwner('${o.id}')"><i class="fas fa-edit"></i></button>
                            <button class="btn btn-sm btn-danger" onclick="deleteOwner('${o.id}')"><i class="fas fa-trash"></i></button>
                        </td>
                    </tr>
                `;
            });
        }

        window.editOwner = function(id) {
            const owner = db.getById('owners', id);
            if (!owner) return;
            showModal('تعديل مالك', `
                <label>الاسم</label><input id="ownerName" value="${owner.name}" />
                <label>الجوال</label><input id="ownerPhone" value="${owner.phone || ''}" />
                <label>البريد</label><input id="ownerEmail" value="${owner.email || ''}" />
                <label>عدد العقارات</label><input id="ownerProperties" type="number" value="${owner.properties || 0}" />
                <label>الحالة</label>
                <select id="ownerStatus">
                    <option ${owner.status === 'نشط' ? 'selected' : ''}>نشط</option>
                    <option ${owner.status === 'غير نشط' ? 'selected' : ''}>غير نشط</option>
                </select>
                <button class="btn btn-blue" onclick="updateOwner('${id}')">حفظ</button>
            `);
        };

        window.updateOwner = function(id) {
            const name = document.getElementById('ownerName').value;
            const phone = document.getElementById('ownerPhone').value;
            const email = document.getElementById('ownerEmail').value;
            const properties = parseInt(document.getElementById('ownerProperties').value) || 0;
            const status = document.getElementById('ownerStatus').value;
            db.update('owners', id, { name, phone, email, properties, status });
            closeModal();
            loadOwners();
            loadDashboard();
        };

        window.deleteOwner = function(id) {
            if (!confirm('حذف المالك؟')) return;
            db.delete('owners', id);
            loadOwners();
            loadDashboard();
        };

        document.getElementById('addOwnerBtn').addEventListener('click', function() {
            showModal('إضافة مالك جديد', `
                <label>الاسم</label><input id="ownerName" placeholder="اسم المالك" />
                <label>الجوال</label><input id="ownerPhone" placeholder="رقم الجوال" />
                <label>البريد</label><input id="ownerEmail" placeholder="البريد الإلكتروني" />
                <label>عدد العقارات</label><input id="ownerProperties" type="number" placeholder="0" />
                <label>الحالة</label>
                <select id="ownerStatus">
                    <option>نشط</option>
                    <option>غير نشط</option>
                </select>
                <button class="btn btn-blue" onclick="createOwner()">إضافة</button>
            `);
        });

        window.createOwner = function() {
            const name = document.getElementById('ownerName').value;
            const phone = document.getElementById('ownerPhone').value;
            const email = document.getElementById('ownerEmail').value;
            const properties = parseInt(document.getElementById('ownerProperties').value) || 0;
            const status = document.getElementById('ownerStatus').value;
            if (!name) { alert('يرجى إدخال اسم المالك'); return; }
            db.insert('owners', { name, phone, email, properties, status });
            closeModal();
            loadOwners();
            loadDashboard();
        };

        // =============================================
        // إدارة المستأجرين
        // =============================================
        function loadTenants() {
            const tenants = db.getTable('tenants');
            const tbody = document.getElementById('tenantTableBody');
            tbody.innerHTML = '';
            if (tenants.length === 0) {
                tbody.innerHTML = '<tr><td colspan="6" class="text-muted">لا يوجد مستأجرين</td></tr>';
                return;
            }
            tenants.forEach(t => {
                tbody.innerHTML += `
                    <tr>
                        <td>${t.name}</td>
                        <td>${t.phone || '—'}</td>
                        <td>${t.email || '—'}</td>
                        <td>${t.unit || '—'}</td>
                        <td><span class="status-badge ${t.status === 'نشط' ? 'status-active' : 'status-inactive'}">${t.status || 'نشط'}</span></td>
                        <td>
                            <button class="btn btn-sm btn-outline" onclick="editTenant('${t.id}')"><i class="fas fa-edit"></i></button>
                            <button class="btn btn-sm btn-danger" onclick="deleteTenant('${t.id}')"><i class="fas fa-trash"></i></button>
                        </td>
                    </tr>
                `;
            });
        }

        window.editTenant = function(id) {
            const tenant = db.getById('tenants', id);
            if (!tenant) return;
            showModal('تعديل مستأجر', `
                <label>الاسم</label><input id="tenantName" value="${tenant.name}" />
                <label>الجوال</label><input id="tenantPhone" value="${tenant.phone || ''}" />
                <label>البريد</label><input id="tenantEmail" value="${tenant.email || ''}" />
                <label>الوحدة</label><input id="tenantUnit" value="${tenant.unit || ''}" />
                <label>الحالة</label>
                <select id="tenantStatus">
                    <option ${tenant.status === 'نشط' ? 'selected' : ''}>نشط</option>
                    <option ${tenant.status === 'غير نشط' ? 'selected' : ''}>غير نشط</option>
                </select>
                <button class="btn btn-success" onclick="updateTenant('${id}')">حفظ</button>
            `);
        };

        window.updateTenant = function(id) {
            const name = document.getElementById('tenantName').value;
            const phone = document.getElementById('tenantPhone').value;
            const email = document.getElementById('tenantEmail').value;
            const unit = document.getElementById('tenantUnit').value;
            const status = document.getElementById('tenantStatus').value;
            db.update('tenants', id, { name, phone, email, unit, status });
            closeModal();
            loadTenants();
            loadDashboard();
        };

        window.deleteTenant = function(id) {
            if (!confirm('حذف المستأجر؟')) return;
            db.delete('tenants', id);
            loadTenants();
            loadDashboard();
        };

        document.getElementById('addTenantBtn').addEventListener('click', function() {
            showModal('إضافة مستأجر جديد', `
                <label>الاسم</label><input id="tenantName" placeholder="اسم المستأجر" />
                <label>الجوال</label><input id="tenantPhone" placeholder="رقم الجوال" />
                <label>البريد</label><input id="tenantEmail" placeholder="البريد الإلكتروني" />
                <label>الوحدة</label><input id="tenantUnit" placeholder="الوحدة" />
                <label>الحالة</label>
                <select id="tenantStatus">
                    <option>نشط</option>
                    <option>غير نشط</option>
                </select>
                <button class="btn btn-success" onclick="createTenant()">إضافة</button>
            `);
        });

        window.createTenant = function() {
            const name = document.getElementById('tenantName').value;
            const phone = document.getElementById('tenantPhone').value;
            const email = document.getElementById('tenantEmail').value;
            const unit = document.getElementById('tenantUnit').value;
            const status = document.getElementById('tenantStatus').value;
            if (!name) { alert('يرجى إدخال اسم المستأجر'); return; }
            db.insert('tenants', { name, phone, email, unit, status });
            closeModal();
            loadTenants();
            loadDashboard();
        };

        // =============================================
        // طلبات الصيانة (خاصة بالمستأجر)
        // =============================================
        function loadTenantRequests() {
            const requests = db.getTable('requests');
            const tbody = document.getElementById('tenantRequestsTable');
            tbody.innerHTML = '';

            // عرض طلبات المستأجر الحالي
            const userRequests = requests.filter(r => r.tenant_id === currentUser?.id);

            if (userRequests.length === 0) {
                tbody.innerHTML = '<p class="text-muted">لا توجد طلبات صيانة</p>';
                return;
            }

            let html = `<div class="table-wrap"><table>
                <thead><tr><th>الوحدة</th><th>الوصف</th><th>الحالة</th><th>السعر</th><th>الإجراءات</th></tr></thead><tbody>`;
            userRequests.forEach(r => {
                const statusClass = {
                    'جديد': 'status-pending',
                    'قيد المراجعة': 'status-pending',
                    'مقبول': 'status-approved',
                    'قيد التنفيذ': 'status-approved',
                    'مكتمل': 'status-completed'
                } [r.status] || 'status-pending';

                html += `
                    <tr>
                        <td>${r.unit}</td>
                        <td>${r.description}</td>
                        <td><span class="status-badge ${statusClass}">${r.status}</span></td>
                        <td>${r.price ? r.price + ' ر.ق' : '—'}</td>
                        <td>
                            ${r.status === 'جديد' ? `<button class="btn btn-xs btn-danger" onclick="cancelRequest('${r.id}')">إلغاء</button>` : ''}
                            <button class="btn btn-xs btn-outline" onclick="viewRequest('${r.id}')">عرض</button>
                        </td>
                    </tr>
                `;
            });
            html += '</tbody></table></div>';
            tbody.innerHTML = html;
        }

        // إنشاء طلب صيانة جديد من المستأجر
        document.getElementById('addRequestBtn').addEventListener('click', function() {
            const tenant = currentUser;
            showModal('طلب صيانة جديد', `
                <label>المستأجر</label>
                <input value="${tenant?.full_name || ''}" disabled style="background:#f1f5f9;" />
                <label>الوحدة</label>
                <input id="requestUnit" placeholder="مثال: برج اللؤلؤة - 1204" />
                <label>وصف المشكلة</label>
                <textarea id="requestDescription" rows="3" placeholder="وصف تفصيلي للمشكلة..."></textarea>
                <button class="btn btn-success" onclick="createRequest()">إرسال الطلب</button>
            `);
        });

        window.createRequest = function() {
            const unit = document.getElementById('requestUnit').value;
            const description = document.getElementById('requestDescription').value;

            if (!description) { alert('يرجى إدخال وصف المشكلة'); return; }

            const request = db.insert('requests', {
                tenant_id: currentUser.id,
                unit: unit || 'غير محدد',
                description: description,
                status: 'جديد',
                price: null,
                maintenance_id: null,
                cleaning_id: null,
                created: new Date().toISOString().split('T')[0]
            });

            // إشعار للمالك
            const notifications = db.getTable('notifications');
            notifications.push({
                id: Date.now().toString(36),
                message: `طلب صيانة جديد من ${currentUser.full_name}: ${description.slice(0, 30)}...`
            });
            db.saveTable('notifications', notifications);

            closeModal();
            loadTenantRequests();
            loadDashboard();
            alert('✅ تم إرسال طلب الصيانة بنجاح! سيتم إشعار المالك.');
        };

        // =============================================
        // طلبات الصيانة للمالك
        // =============================================
        function loadOwnerRequests() {
            const container = document.getElementById('ownerRequestsTable');
            const requests = db.getTable('requests');

            if (requests.length === 0) {
                container.innerHTML = '<p class="text-muted">لا توجد طلبات صيانة</p>';
                return;
            }

            let html = `<div class="table-wrap"><table>
                <thead><tr><th>المستأجر</th><th>الوحدة</th><th>الوصف</th><th>الحالة</th><th>السعر</th><th>الإجراءات</th></tr></thead><tbody>`;

            requests.forEach(r => {
                const tenant = db.getById('tenants', r.tenant_id);
                const statusClass = {
                    'جديد': 'status-pending',
                    'قيد المراجعة': 'status-pending',
                    'مقبول': 'status-approved',
                    'قيد التنفيذ': 'status-approved',
                    'مكتمل': 'status-completed'
                } [r.status] || 'status-pending';

                let actions = '';
                if (r.status === 'جديد') {
                    actions += `
                        <button class="btn btn-xs btn-warning" onclick="assignToMaintenance('${r.id}')">تحويل لصيانة</button>
                        <button class="btn btn-xs btn-purple" onclick="assignToCleaning('${r.id}')">تحويل لنظافة</button>
                    `;
                }
                if (r.status === 'قيد المراجعة' && r.maintenance_id) {
                    actions += `
                        <button class="btn btn-xs btn-success" onclick="approveRequest('${r.id}')">موافقة</button>
                        <button class="btn btn-xs btn-danger" onclick="rejectRequest('${r.id}')">رفض</button>
                    `;
                }
                actions += `<button class="btn btn-xs btn-outline" onclick="viewRequest('${r.id}')">عرض</button>`;

                html += `
                    <tr>
                        <td>${tenant?.name || '—'}</td>
                        <td>${r.unit}</td>
                        <td>${r.description}</td>
                        <td><span class="status-badge ${statusClass}">${r.status}</span></td>
                        <td>${r.price ? r.price + ' ر.ق' : '—'}</td>
                        <td>${actions}</td>
                    </tr>
                `;
            });

            html += '</tbody></table></div>';
            container.innerHTML = html;
        }

        // =============================================
        // طلبات الصيانة لشركات الصيانة
        // =============================================
        function loadMaintenanceRequests() {
            const container = document.getElementById('maintenanceRequestsTable');
            const requests = db.getTable('requests');

            const companyRequests = requests.filter(r => r.maintenance_id === currentUser?.id);

            if (companyRequests.length === 0) {
                container.innerHTML = '<p class="text-muted">لا توجد طلبات صيانة</p>';
                return;
            }

            let html = `<div class="table-wrap"><table>
                <thead><tr><th>المستأجر</th><th>الوحدة</th><th>الوصف</th><th>الحالة</th><th>السعر</th><th>الإجراءات</th></tr></thead><tbody>`;

            companyRequests.forEach(r => {
                const tenant = db.getById('tenants', r.tenant_id);
                const statusClass = {
                    'جديد': 'status-pending',
                    'قيد المراجعة': 'status-pending',
                    'مقبول': 'status-approved',
                    'قيد التنفيذ': 'status-approved',
                    'مكتمل': 'status-completed'
                } [r.status] || 'status-pending';

                let actions = '';
                if (r.status === 'قيد المراجعة') {
                    actions += `
                        <button class="btn btn-xs btn-warning" onclick="submitPrice('${r.id}')">تقديم سعر</button>
                    `;
                }
                if (r.status === 'مقبول') {
                    actions += `
                        <button class="btn btn-xs btn-success" onclick="startWork('${r.id}')">بدء العمل</button>
                        <button class="btn btn-xs btn-success" onclick="completeWork('${r.id}')">إكمال</button>
                    `;
                }
                actions += `<button class="btn btn-xs btn-outline" onclick="viewRequest('${r.id}')">عرض</button>`;

                html += `
                    <tr>
                        <td>${tenant?.name || '—'}</td>
                        <td>${r.unit}</td>
                        <td>${r.description}</td>
                        <td><span class="status-badge ${statusClass}">${r.status}</span></td>
                        <td>${r.price ? r.price + ' ر.ق' : '—'}</td>
                        <td>${actions}</td>
                    </tr>
                `;
            });

            html += '</tbody></table></div>';
            container.innerHTML = html;
        }

        // =============================================
        // طلبات الصيانة لشركات النظافة
        // =============================================
        function loadCleaningRequests() {
            const container = document.getElementById('cleaningRequestsTable');
            const requests = db.getTable('requests');

            const companyRequests = requests.filter(r => r.cleaning_id === currentUser?.id);

            if (companyRequests.length === 0) {
                container.innerHTML = '<p class="text-muted">لا توجد طلبات صيانة</p>';
                return;
            }

            let html = `<div class="table-wrap"><table>
                <thead><tr><th>المستأجر</th><th>الوحدة</th><th>الوصف</th><th>الحالة</th><th>السعر</th><th>الإجراءات</th></tr></thead><tbody>`;

            companyRequests.forEach(r => {
                const tenant = db.getById('tenants', r.tenant_id);
                const statusClass = {
                    'جديد': 'status-pending',
                    'قيد المراجعة': 'status-pending',
                    'مقبول': 'status-approved',
                    'قيد التنفيذ': 'status-approved',
                    'مكتمل': 'status-completed'
                } [r.status] || 'status-pending';

                let actions = '';
                if (r.status === 'قيد المراجعة') {
                    actions += `
                        <button class="btn btn-xs btn-warning" onclick="submitPrice('${r.id}')">تقديم سعر</button>
                    `;
                }
                if (r.status === 'مقبول') {
                    actions += `
                        <button class="btn btn-xs btn-success" onclick="startWork('${r.id}')">بدء العمل</button>
                        <button class="btn btn-xs btn-success" onclick="completeWork('${r.id}')">إكمال</button>
                    `;
                }
                actions += `<button class="btn btn-xs btn-outline" onclick="viewRequest('${r.id}')">عرض</button>`;

                html += `
                    <tr>
                        <td>${tenant?.name || '—'}</td>
                        <td>${r.unit}</td>
                        <td>${r.description}</td>
                        <td><span class="status-badge ${statusClass}">${r.status}</span></td>
                        <td>${r.price ? r.price + ' ر.ق' : '—'}</td>
                        <td>${actions}</td>
                    </tr>
                `;
            });

            html += '</tbody></table></div>';
            container.innerHTML = html;
        }

        // =============================================
        // إدارة شركات الصيانة
        // =============================================
        function loadMaintenanceCompanies() {
            const companies = db.getTable('maintenance_companies');
            const tbody = document.getElementById('maintenanceTableBody');
            tbody.innerHTML = '';
            if (companies.length === 0) {
                tbody.innerHTML = '<tr><td colspan="6" class="text-muted">لا توجد شركات صيانة</td></tr>';
                return;
            }
            companies.forEach(c => {
                tbody.innerHTML += `
                    <tr>
                        <td>${c.name}</td>
                        <td>${c.phone || '—'}</td>
                        <td>${c.email || '—'}</td>
                        <td>${c.specialty || '—'}</td>
                        <td><span class="status-badge ${c.status === 'نشط' ? 'status-active' : 'status-inactive'}">${c.status || 'نشط'}</span></td>
                        <td>
                            <button class="btn btn-sm btn-outline" onclick="editMaintenance('${c.id}')"><i class="fas fa-edit"></i></button>
                            <button class="btn btn-sm btn-danger" onclick="deleteMaintenance('${c.id}')"><i class="fas fa-trash"></i></button>
                        </td>
                    </tr>
                `;
            });
        }

        window.editMaintenance = function(id) {
            const company = db.getById('maintenance_companies', id);
            if (!company) return;
            showModal('تعديل شركة صيانة', `
                <label>اسم الشركة</label><input id="maintName" value="${company.name}" />
                <label>الهاتف</label><input id="maintPhone" value="${company.phone || ''}" />
                <label>البريد</label><input id="maintEmail" value="${company.email || ''}" />
                <label>التخصص</label><input id="maintSpecialty" value="${company.specialty || ''}" />
                <label>الحالة</label>
                <select id="maintStatus">
                    <option ${company.status === 'نشط' ? 'selected' : ''}>نشط</option>
                    <option ${company.status === 'غير نشط' ? 'selected' : ''}>غير نشط</option>
                </select>
                <button class="btn btn-warning" onclick="updateMaintenance('${id}')">حفظ</button>
            `);
        };

        window.updateMaintenance = function(id) {
            const name = document.getElementById('maintName').value;
            const phone = document.getElementById('maintPhone').value;
            const email = document.getElementById('maintEmail').value;
            const specialty = document.getElementById('maintSpecialty').value;
            const status = document.getElementById('maintStatus').value;
            db.update('maintenance_companies', id, { name, phone, email, specialty, status });
            closeModal();
            loadMaintenanceCompanies();
            loadDashboard();
        };

        window.deleteMaintenance = function(id) {
            if (!confirm('حذف شركة الصيانة؟')) return;
            db.delete('maintenance_companies', id);
            loadMaintenanceCompanies();
            loadDashboard();
        };

        document.getElementById('addMaintenanceBtn').addEventListener('click', function() {
            showModal('إضافة شركة صيانة', `
                <label>اسم الشركة</label><input id="maintName" placeholder="اسم الشركة" />
                <label>الهاتف</label><input id="maintPhone" placeholder="رقم الهاتف" />
                <label>البريد</label><input id="maintEmail" placeholder="البريد الإلكتروني" />
                <label>التخصص</label><input id="maintSpecialty" placeholder="مثال: كهرباء - سباكة" />
                <label>الحالة</label>
                <select id="maintStatus">
                    <option>نشط</option>
                    <option>غير نشط</option>
                </select>
                <button class="btn btn-warning" onclick="createMaintenance()">إضافة</button>
            `);
        });

        window.createMaintenance = function() {
            const name = document.getElementById('maintName').value;
            const phone = document.getElementById('maintPhone').value;
            const email = document.getElementById('maintEmail').value;
            const specialty = document.getElementById('maintSpecialty').value;
            const status = document.getElementById('maintStatus').value;
            if (!name) { alert('يرجى إدخال اسم الشركة'); return; }
            db.insert('maintenance_companies', { name, phone, email, specialty, status });
            closeModal();
            loadMaintenanceCompanies();
            loadDashboard();
        };

        // =============================================
        // إدارة شركات النظافة
        // =============================================
        function loadCleaningCompanies() {
            const companies = db.getTable('cleaning_companies');
            const tbody = document.getElementById('cleaningTableBody');
            tbody.innerHTML = '';
            if (companies.length === 0) {
                tbody.innerHTML = '<tr><td colspan="6" class="text-muted">لا توجد شركات نظافة</td></tr>';
                return;
            }
            companies.forEach(c => {
                tbody.innerHTML += `
                    <tr>
                        <td>${c.name}</td>
                        <td>${c.phone || '—'}</td>
                        <td>${c.email || '—'}</td>
                        <td>${c.services || '—'}</td>
                        <td><span class="status-badge ${c.status === 'نشط' ? 'status-active' : 'status-inactive'}">${c.status || 'نشط'}</span></td>
                        <td>
                            <button class="btn btn-sm btn-outline" onclick="editCleaning('${c.id}')"><i class="fas fa-edit"></i></button>
                            <button class="btn btn-sm btn-danger" onclick="deleteCleaning('${c.id}')"><i class="fas fa-trash"></i></button>
                        </td>
                    </tr>
                `;
            });
        }

        window.editCleaning = function(id) {
            const company = db.getById('cleaning_companies', id);
            if (!company) return;
            showModal('تعديل شركة نظافة', `
                <label>اسم الشركة</label><input id="cleanName" value="${company.name}" />
                <label>الهاتف</label><input id="cleanPhone" value="${company.phone || ''}" />
                <label>البريد</label><input id="cleanEmail" value="${company.email || ''}" />
                <label>الخدمات</label><input id="cleanServices" value="${company.services || ''}" />
                <label>الحالة</label>
                <select id="cleanStatus">
                    <option ${company.status === 'نشط' ? 'selected' : ''}>نشط</option>
                    <option ${company.status === 'غير نشط' ? 'selected' : ''}>غير نشط</option>
                </select>
                <button class="btn btn-purple" onclick="updateCleaning('${id}')">حفظ</button>
            `);
        };

        window.updateCleaning = function(id) {
            const name = document.getElementById('cleanName').value;
            const phone = document.getElementById('cleanPhone').value;
            const email = document.getElementById('cleanEmail').value;
            const services = document.getElementById('cleanServices').value;
            const status = document.getElementById('cleanStatus').value;
            db.update('cleaning_companies', id, { name, phone, email, services, status });
            closeModal();
            loadCleaningCompanies();
            loadDashboard();
        };

        window.deleteCleaning = function(id) {
            if (!confirm('حذف شركة النظافة؟')) return;
            db.delete('cleaning_companies', id);
            loadCleaningCompanies();
            loadDashboard();
        };

        document.getElementById('addCleaningBtn').addEventListener('click', function() {
            showModal('إضافة شركة نظافة', `
                <label>اسم الشركة</label><input id="cleanName" placeholder="اسم الشركة" />
                <label>الهاتف</label><input id="cleanPhone" placeholder="رقم الهاتف" />
                <label>البريد</label><input id="cleanEmail" placeholder="البريد الإلكتروني" />
                <label>الخدمات</label><input id="cleanServices" placeholder="مثال: نظافة عامة - تعقيم" />
                <label>الحالة</label>
                <select id="cleanStatus">
                    <option>نشط</option>
                    <option>غير نشط</option>
                </select>
                <button class="btn btn-purple" onclick="createCleaning()">إضافة</button>
            `);
        });

        window.createCleaning = function() {
            const name = document.getElementById('cleanName').value;
            const phone = document.getElementById('cleanPhone').value;
            const email = document.getElementById('cleanEmail').value;
            const services = document.getElementById('cleanServices').value;
            const status = document.getElementById('cleanStatus').value;
            if (!name) { alert('يرجى إدخال اسم الشركة'); return; }
            db.insert('cleaning_companies', { name, phone, email, services, status });
            closeModal();
            loadCleaningCompanies();
            loadDashboard();
        };

        // =============================================
        // وظائف إدارة الطلبات
        // =============================================
        window.assignToMaintenance = function(id) {
            const companies = db.getTable('maintenance_companies');
            const companyOptions = companies.filter(c => c.status === 'نشط').map(c =>
                `<option value="${c.id}">${c.name}</option>`
            ).join('');

            showModal('تحويل لشركة صيانة', `
                <label>اختر شركة الصيانة</label>
                <select id="maintenanceCompanySelect">${companyOptions}</select>
                <button class="btn btn-warning" onclick="confirmAssignMaintenance('${id}')">تحويل</button>
            `);
        };

        window.confirmAssignMaintenance = function(id) {
            const company_id = document.getElementById('maintenanceCompanySelect').value;
            if (!company_id) { alert('يرجى اختيار شركة'); return; }

            db.update('requests', id, { maintenance_id: company_id, status: 'قيد المراجعة' });

            const company = db.getById('maintenance_companies', company_id);
            const notifications = db.getTable('notifications');
            notifications.push({
                id: Date.now().toString(36),
                message: `تم تحويل طلب صيانة إلى ${company?.name || 'شركة صيانة'} للمراجعة`
            });
            db.saveTable('notifications', notifications);

            closeModal();
            loadOwnerRequests();
            loadMaintenanceRequests();
            loadDashboard();
            alert('✅ تم تحويل الطلب إلى شركة الصيانة!');
        };

        window.assignToCleaning = function(id) {
            const companies = db.getTable('cleaning_companies');
            const companyOptions = companies.filter(c => c.status === 'نشط').map(c =>
                `<option value="${c.id}">${c.name}</option>`
            ).join('');

            showModal('تحويل لشركة نظافة', `
                <label>اختر شركة النظافة</label>
                <select id="cleaningCompanySelect">${companyOptions}</select>
                <button class="btn btn-purple" onclick="confirmAssignCleaning('${id}')">تحويل</button>
            `);
        };

        window.confirmAssignCleaning = function(id) {
            const company_id = document.getElementById('cleaningCompanySelect').value;
            if (!company_id) { alert('يرجى اختيار شركة'); return; }

            db.update('requests', id, { cleaning_id: company_id, status: 'قيد المراجعة' });

            const company = db.getById('cleaning_companies', company_id);
            const notifications = db.getTable('notifications');
            notifications.push({
                id: Date.now().toString(36),
                message: `تم تحويل طلب صيانة إلى ${company?.name || 'شركة نظافة'} للمراجعة`
            });
            db.saveTable('notifications', notifications);

            closeModal();
            loadOwnerRequests();
            loadCleaningRequests();
            loadDashboard();
            alert('✅ تم تحويل الطلب إلى شركة النظافة!');
        };

        window.submitPrice = function(id) {
            showModal('تقديم عرض سعر', `
                <label>السعر المقترح (ريال قطري)</label>
                <input id="priceAmount" type="number" placeholder="المبلغ المطلوب" />
                <button class="btn btn-warning" onclick="confirmPrice('${id}')">تقديم السعر</button>
            `);
        };

        window.confirmPrice = function(id) {
            const price = parseFloat(document.getElementById('priceAmount').value);
            if (!price || price <= 0) { alert('يرجى إدخال سعر صحيح'); return; }

            db.update('requests', id, { price });

            const notifications = db.getTable('notifications');
            notifications.push({
                id: Date.now().toString(36),
                message: `تم تقديم عرض سعر للطلب بقيمة ${price} ر.ق - في انتظار موافقة المالك`
            });
            db.saveTable('notifications', notifications);

            closeModal();
            loadMaintenanceRequests();
            loadCleaningRequests();
            loadOwnerRequests();
            loadDashboard();
            alert('✅ تم تقديم العرض!');
        };

        window.approveRequest = function(id) {
            if (!confirm('الموافقة على هذا العرض؟')) return;
            db.update('requests', id, { status: 'مقبول' });

            const notifications = db.getTable('notifications');
            notifications.push({
                id: Date.now().toString(36),
                message: `✅ تمت الموافقة على طلب الصيانة - سيتم البدء في التنفيذ`
            });
            db.saveTable('notifications', notifications);

            loadOwnerRequests();
            loadMaintenanceRequests();
            loadCleaningRequests();
            loadDashboard();
            alert('✅ تمت الموافقة!');
        };

        window.rejectRequest = function(id) {
            if (!confirm('رفض هذا العرض؟')) return;
            db.update('requests', id, { status: 'جديد', price: null, maintenance_id: null, cleaning_id: null });

            const notifications = db.getTable('notifications');
            notifications.push({
                id: Date.now().toString(36),
                message: `تم رفض العرض - سيتم إعادة الطلب للمراجعة`
            });
            db.saveTable('notifications', notifications);

            loadOwnerRequests();
            loadMaintenanceRequests();
            loadCleaningRequests();
            loadDashboard();
            alert('✅ تم رفض العرض!');
        };

        window.startWork = function(id) {
            if (!confirm('بدء العمل؟')) return;
            db.update('requests', id, { status: 'قيد التنفيذ' });
            loadMaintenanceRequests();
            loadCleaningRequests();
            loadOwnerRequests();
            loadDashboard();
            alert('✅ تم بدء العمل!');
        };

        window.completeWork = function(id) {
            if (!confirm('إكمال العمل؟')) return;
            db.update('requests', id, { status: 'مكتمل' });

            const notifications = db.getTable('notifications');
            notifications.push({
                id: Date.now().toString(36),
                message: `✅ تم إكمال طلب الصيانة بنجاح`
            });
            db.saveTable('notifications', notifications);

            loadMaintenanceRequests();
            loadCleaningRequests();
            loadOwnerRequests();
            loadDashboard();
            alert('✅ تم إكمال العمل!');
        };

        window.cancelRequest = function(id) {
            if (!confirm('إلغاء الطلب؟')) return;
            db.update('requests', id, { status: 'ملغي' });
            loadTenantRequests();
            loadDashboard();
            alert('✅ تم إلغاء الطلب');
        };

        window.viewRequest = function(id) {
            const request = db.getById('requests', id);
            if (!request) return;

            const tenant = db.getById('tenants', request.tenant_id);
            const maintCompany = request.maintenance_id ? db.getById('maintenance_companies', request.maintenance_id) :
            null;
            const cleanCompany = request.cleaning_id ? db.getById('cleaning_companies', request.cleaning_id) : null;

            let details = `
                <div style="background:#f8fafc;padding:16px;border-radius:12px;">
                    <p><strong>الرقم:</strong> #${request.id.slice(0, 6)}</p>
                    <p><strong>المستأجر:</strong> ${tenant?.name || '—'}</p>
                    <p><strong>الوحدة:</strong> ${request.unit || '—'}</p>
                    <p><strong>الوصف:</strong> ${request.description}</p>
                    <p><strong>الحالة:</strong> ${request.status}</p>
                    ${request.price ? `<p><strong>السعر:</strong> ${request.price} ر.ق</p>` : ''}
                    ${maintCompany ? `<p><strong>شركة الصيانة:</strong> ${maintCompany.name}</p>` : ''}
                    ${cleanCompany ? `<p><strong>شركة النظافة:</strong> ${cleanCompany.name}</p>` : ''}
                    <p><strong>تاريخ الإنشاء:</strong> ${request.created || '—'}</p>
                </div>
            `;

            showModal('تفاصيل الطلب', details);
        };

        // =============================================
        // النافذة المنبثقة
        // =============================================
        function showModal(title, bodyHTML) {
            document.getElementById('modalTitle').textContent = title;
            document.getElementById('modalBody').innerHTML = bodyHTML;
            modalOverlay.classList.add('active');
        }

        function closeModal() {
            modalOverlay.classList.remove('active');
        }

        document.getElementById('modalCloseBtn').addEventListener('click', closeModal);
        modalOverlay.addEventListener('click', function(e) {
            if (e.target === modalOverlay) closeModal();
        });

        // =============================================
        // تشغيل التطبيق
        // =============================================
        checkSession();

        setInterval(function() {
            if (currentUser) {
                loadDashboard();
            }
        }, 30000);
    </script>

</body>
</html>
