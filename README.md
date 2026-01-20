[truck_loading_complete (1).html](https://github.com/user-attachments/files/24748924/truck_loading_complete.1.html)
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hệ Thống Xếp Xe Tải 3D Pro - frankie.vu</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        :root {
            --primary: #2563eb;
            --primary-dark: #1e40af;
            --accent: #f59e0b;
            --success: #10b981;
            --danger: #ef4444;
            --warning: #f59e0b;
            --bg: #f8fafc;
            --panel: #ffffff;
            --text: #1e293b;
            --text-light: #64748b;
            --border: #e2e8f0;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background: var(--bg);
            color: var(--text);
            overflow: hidden;
        }
        
        /* HEADER */
        #header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 15px 30px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: relative;
            z-index: 100;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 1.5rem;
            font-weight: 700;
        }
        
        .logo-icon {
            width: 40px;
            height: 40px;
            background: rgba(255,255,255,0.2);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }
        
        .header-actions {
            display: flex;
            gap: 10px;
            align-items: center;
        }
        
        .header-btn {
            background: rgba(255,255,255,0.2);
            border: 1px solid rgba(255,255,255,0.3);
            color: white;
            padding: 8px 16px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 0.9rem;
            transition: all 0.3s;
            font-weight: 500;
        }
        
        .header-btn:hover {
            background: rgba(255,255,255,0.3);
            transform: translateY(-1px);
        }
        
        /* MAIN LAYOUT */
        #app {
            display: flex;
            height: calc(100vh - 70px);
        }
        
        /* SIDEBAR */
        #sidebar {
            width: 380px;
            background: var(--panel);
            box-shadow: 2px 0 20px rgba(0,0,0,0.08);
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }
        
        .sidebar-tabs {
            display: flex;
            background: #f1f5f9;
            border-bottom: 2px solid var(--border);
        }
        
        .tab-btn {
            flex: 1;
            padding: 15px;
            background: transparent;
            border: none;
            cursor: pointer;
            font-weight: 600;
            color: var(--text-light);
            transition: all 0.3s;
            position: relative;
        }
        
        .tab-btn.active {
            color: var(--primary);
            background: white;
        }
        
        .tab-btn.active::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            right: 0;
            height: 2px;
            background: var(--primary);
        }
        
        .tab-content {
            display: none;
            padding: 20px;
            overflow-y: auto;
            flex: 1;
        }
        
        .tab-content.active {
            display: block;
        }
        
        /* FORM ELEMENTS */
        .section {
            margin-bottom: 25px;
            padding-bottom: 20px;
            border-bottom: 1px solid var(--border);
        }
        
        .section:last-child {
            border-bottom: none;
        }
        
        .section-title {
            font-size: 1.1rem;
            font-weight: 700;
            color: var(--text);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .section-title::before {
            content: '';
            width: 4px;
            height: 20px;
            background: var(--accent);
            border-radius: 2px;
        }
        
        label {
            display: block;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 6px;
            color: var(--text);
        }
        
        select, input[type="number"] {
            width: 100%;
            padding: 10px 12px;
            border: 2px solid var(--border);
            border-radius: 8px;
            font-size: 0.95rem;
            transition: all 0.3s;
            background: white;
        }
        
        select:focus, input[type="number"]:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
        }
        
        .input-row {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin-bottom: 15px;
        }
        
        .input-group {
            margin-bottom: 15px;
        }
        
        /* BUTTONS */
        .btn {
            width: 100%;
            padding: 12px 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            font-size: 1rem;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        .btn-primary {
            background: var(--primary);
            color: white;
        }
        
        .btn-primary:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(37, 99, 235, 0.3);
        }
        
        .btn-success {
            background: var(--success);
            color: white;
            font-size: 1.1rem;
            padding: 15px;
        }
        
        .btn-success:hover {
            background: #059669;
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(16, 185, 129, 0.3);
        }
        
        .btn-secondary {
            background: #64748b;
            color: white;
        }
        
        .btn-secondary:hover {
            background: #475569;
        }
        
        .btn-danger {
            background: var(--danger);
            color: white;
            padding: 6px 12px;
            font-size: 0.85rem;
            width: auto;
        }
        
        .btn-small {
            padding: 6px 12px;
            font-size: 0.85rem;
            width: auto;
        }
        
        /* COLOR PICKER */
        .color-picker-group {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 15px;
        }
        
        input[type="color"] {
            width: 60px;
            height: 40px;
            border: 2px solid var(--border);
            border-radius: 8px;
            cursor: pointer;
        }
        
        /* ITEM LIST */
        #item-list {
            list-style: none;
            padding: 0;
            margin: 0 0 15px 0;
        }
        
        .list-item {
            background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
            padding: 12px;
            margin-bottom: 8px;
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 2px solid var(--border);
            transition: all 0.3s;
        }
        
        .list-item:hover {
            border-color: var(--primary);
            transform: translateX(3px);
        }
        
        .item-info {
            display: flex;
            align-items: center;
            gap: 10px;
            flex: 1;
        }
        
        .item-color {
            width: 20px;
            height: 20px;
            border-radius: 4px;
            border: 2px solid rgba(0,0,0,0.1);
        }
        
        .item-details {
            font-size: 0.9rem;
        }
        
        .item-details strong {
            color: var(--primary);
        }
        
        /* ALERTS */
        .alert {
            padding: 12px 15px;
            border-radius: 8px;
            margin-top: 15px;
            font-size: 0.9rem;
            display: none;
            border-left: 4px solid;
        }
        
        .alert.show {
            display: block;
        }
        
        .alert-warning {
            background: #fef3c7;
            border-color: var(--warning);
            color: #92400e;
        }
        
        .alert-danger {
            background: #fee2e2;
            border-color: var(--danger);
            color: #991b1b;
        }
        
        .alert strong {
            display: block;
            margin-bottom: 5px;
            font-size: 1rem;
        }
        
        /* 3D VIEWER */
        #viewer-container {
            flex: 1;
            position: relative;
            background: linear-gradient(135deg, #e0f2fe 0%, #dbeafe 100%);
        }
        
        #canvas-container {
            width: 100%;
            height: 100%;
        }
        
        /* STATS PANEL */
        #stats-panel {
            position: absolute;
            top: 20px;
            right: 20px;
            width: 280px;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            padding: 20px;
            border-radius: 16px;
            box-shadow: 0 8px 32px rgba(0,0,0,0.1);
            border: 1px solid rgba(255,255,255,0.5);
        }
        
        .stats-title {
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 15px;
            text-align: center;
            color: var(--text);
        }
        
        .stat-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-size: 0.95rem;
            color: var(--text);
        }
        
        .stat-value {
            font-weight: 700;
            color: var(--primary);
        }
        
        .progress-bar-container {
            height: 10px;
            background: #e2e8f0;
            border-radius: 5px;
            overflow: hidden;
            margin-bottom: 15px;
        }
        
        .progress-bar {
            height: 100%;
            border-radius: 5px;
            transition: all 0.5s ease;
            width: 0%;
        }
        
        .progress-weight {
            background: linear-gradient(90deg, var(--primary) 0%, #3b82f6 100%);
        }
        
        .progress-volume {
            background: linear-gradient(90deg, var(--success) 0%, #34d399 100%);
        }
        
        /* CONTROLS */
        #controls-overlay {
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 10px;
            background: rgba(0,0,0,0.6);
            backdrop-filter: blur(10px);
            padding: 12px 20px;
            border-radius: 50px;
        }
        
        .ctrl-btn {
            background: transparent;
            border: 1px solid rgba(255,255,255,0.3);
            color: white;
            padding: 8px 16px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.9rem;
            transition: all 0.3s;
            font-weight: 500;
        }
        
        .ctrl-btn:hover {
            background: rgba(255,255,255,0.2);
            transform: translateY(-2px);
        }
        
        /* AUTHOR TAG */
        #author-tag {
            position: absolute;
            top: 20px;
            left: 20px;
            background: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(10px);
            color: white;
            padding: 10px 20px;
            border-radius: 30px;
            font-size: 0.95rem;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.3);
        }
        
        /* PRESET CARDS */
        .preset-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-top: 15px;
        }
        
        .preset-card {
            background: white;
            border: 2px solid var(--border);
            border-radius: 8px;
            padding: 12px;
            cursor: pointer;
            transition: all 0.3s;
            text-align: center;
        }
        
        .preset-card:hover {
            border-color: var(--primary);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(37, 99, 235, 0.2);
        }
        
        .preset-card.selected {
            border-color: var(--primary);
            background: #eff6ff;
        }
        
        .preset-name {
            font-weight: 700;
            color: var(--text);
            margin-bottom: 5px;
        }
        
        .preset-dims {
            font-size: 0.8rem;
            color: var(--text-light);
        }
        
        /* SCROLLBAR */
        ::-webkit-scrollbar {
            width: 8px;
        }
        
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }

        /* LOADING ANIMATION */
        .loading {
            display: none;
            text-align: center;
            padding: 20px;
        }
        
        .loading.show {
            display: block;
        }
        
        .spinner {
            border: 3px solid #f3f4f6;
            border-top: 3px solid var(--primary);
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
            margin: 0 auto 10px;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <!-- HEADER -->
    <div id="header">
        <div class="logo">
            <div class="logo-icon">🚚</div>
            <div>
                <div style="font-size: 1.5rem;">Hệ Thống Xếp Xe Tải 3D</div>
                <div style="font-size: 0.8rem; opacity: 0.9; font-weight: 400;">Tối ưu hóa không gian vận chuyển</div>
            </div>
        </div>
        <div class="header-actions">
            <button class="header-btn" onclick="exportData()">📊 Xuất báo cáo</button>
            <button class="header-btn" onclick="resetAll()">🔄 Làm mới</button>
        </div>
    </div>

    <!-- MAIN APP -->
    <div id="app">
        <!-- SIDEBAR -->
        <div id="sidebar">
            <!-- TABS -->
            <div class="sidebar-tabs">
                <button class="tab-btn active" onclick="switchTab(0)">🚛 Cấu hình xe</button>
                <button class="tab-btn" onclick="switchTab(1)">📦 Hàng hóa</button>
                <button class="tab-btn" onclick="switchTab(2)">📋 Hướng dẫn</button>
            </div>

            <!-- TAB 1: VEHICLE CONFIG -->
            <div class="tab-content active">
                <div class="section">
                    <h3 class="section-title">Chọn loại xe</h3>
                    
                    <div class="preset-grid">
                        <div class="preset-card" onclick="selectPreset('1.25T')">
                            <div class="preset-name">🚐 Xe 1.25T</div>
                            <div class="preset-dims">3.1×1.6×1.6m</div>
                        </div>
                        <div class="preset-card" onclick="selectPreset('2.5T')">
                            <div class="preset-name">🚚 Xe 2.5T</div>
                            <div class="preset-dims">4.2×1.7×1.75m</div>
                        </div>
                        <div class="preset-card" onclick="selectPreset('3.5T')">
                            <div class="preset-name">🚛 Xe 3.5T</div>
                            <div class="preset-dims">5.1×2.0×2.0m</div>
                        </div>
                        <div class="preset-card" onclick="selectPreset('5T')">
                            <div class="preset-name">🚛 Xe 5T</div>
                            <div class="preset-dims">5.8×2.1×2.1m</div>
                        </div>
                        <div class="preset-card" onclick="selectPreset('8T')">
                            <div class="preset-name">🚛 Xe 8T</div>
                            <div class="preset-dims">7.3×2.3×2.3m</div>
                        </div>
                        <div class="preset-card" onclick="selectPreset('10T')">
                            <div class="preset-name">🚛 Xe 10T</div>
                            <div class="preset-dims">9.5×2.35×2.3m</div>
                        </div>
                        <div class="preset-card selected" onclick="selectPreset('20ft')">
                            <div class="preset-name">📦 Container 20ft</div>
                            <div class="preset-dims">5.9×2.35×2.39m</div>
                        </div>
                        <div class="preset-card" onclick="selectPreset('40ft')">
                            <div class="preset-name">📦 Container 40ft</div>
                            <div class="preset-dims">12.0×2.35×2.39m</div>
                        </div>
                    </div>
                </div>

                <div class="section">
                    <h3 class="section-title">Kích thước tùy chỉnh</h3>
                    
                    <div class="input-row">
                        <div>
                            <label>Dài (m)</label>
                            <input type="number" id="v-l" value="5.9" step="0.1" min="0.1">
                        </div>
                        <div>
                            <label>Rộng (m)</label>
                            <input type="number" id="v-w" value="2.35" step="0.1" min="0.1">
                        </div>
                        <div>
                            <label>Cao (m)</label>
                            <input type="number" id="v-h" value="2.39" step="0.1" min="0.1">
                        </div>
                    </div>
                    
                    <div class="input-group">
                        <label>Tải trọng tối đa (kg)</label>
                        <input type="number" id="v-weight" value="25000" step="100" min="0">
                    </div>
                    
                    <button class="btn btn-secondary" onclick="updateContainer()">
                        🔄 Cập nhật kích thước xe
                    </button>
                </div>
            </div>

            <!-- TAB 2: ITEMS -->
            <div class="tab-content">
                <div class="section">
                    <h3 class="section-title">Thông tin kiện hàng</h3>
                    
                    <div class="input-row">
                        <div>
                            <label>Dài (cm)</label>
                            <input type="number" id="p-l" value="60" step="1" min="1">
                        </div>
                        <div>
                            <label>Rộng (cm)</label>
                            <input type="number" id="p-w" value="40" step="1" min="1">
                        </div>
                        <div>
                            <label>Cao (cm)</label>
                            <input type="number" id="p-h" value="40" step="1" min="1">
                        </div>
                    </div>
                    
                    <div class="input-row">
                        <div>
                            <label>Khối lượng (kg)</label>
                            <input type="number" id="p-weight" value="30" step="0.1" min="0.1">
                        </div>
                        <div>
                            <label>Số lượng</label>
                            <input type="number" id="p-qty" value="20" step="1" min="1">
                        </div>
                        <div>
                            <label>Màu sắc</label>
                            <input type="color" id="p-color" value="#f59e0b">
                        </div>
                    </div>
                    
                    <button class="btn btn-primary" onclick="addItem()">
                        ➕ Thêm vào danh sách
                    </button>
                    
                    <div id="weight-warning" class="alert"></div>
                </div>

                <div class="section">
                    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px;">
                        <h3 class="section-title" style="margin: 0;">Danh sách hàng hóa</h3>
                        <button class="btn btn-danger btn-small" onclick="clearItems()">🗑️ Xóa hết</button>
                    </div>
                    
                    <ul id="item-list"></ul>
                    
                    <div id="loading" class="loading">
                        <div class="spinner"></div>
                        <div>Đang tính toán...</div>
                    </div>
                    
                    <button class="btn btn-success" onclick="runSimulation()">
                        ▶️ TÍNH TOÁN & XẾP HÀNG
                    </button>
                </div>
            </div>

            <!-- TAB 3: GUIDE -->
            <div class="tab-content">
                <div class="section">
                    <h3 class="section-title">📖 Hướng dẫn sử dụng</h3>
                    <ol style="padding-left: 20px; line-height: 1.8;">
                        <li><strong>Chọn loại xe:</strong> Click vào card xe phù hợp hoặc nhập kích thước tùy chỉnh</li>
                        <li><strong>Thêm hàng hóa:</strong> Nhập kích thước, khối lượng và số lượng kiện hàng</li>
                        <li><strong>Xếp hàng:</strong> Nhấn nút "TÍNH TOÁN & XẾP HÀNG" để xem kết quả 3D</li>
                        <li><strong>Điều khiển 3D:</strong>
                            <ul style="margin-top: 8px;">
                                <li>Chuột trái: Xoay góc nhìn</li>
                                <li>Chuột phải: Di chuyển</li>
                                <li>Scroll: Zoom in/out</li>
                            </ul>
                        </li>
                    </ol>
                </div>

                <div class="section">
                    <h3 class="section-title">⚙️ Tính năng</h3>
                    <ul style="padding-left: 20px; line-height: 1.8;">
                        <li>✅ Thuật toán xếp hàng 3D thông minh</li>
                        <li>✅ Tự động lấp đầy khoảng trống</li>
                        <li>✅ Xoay hộp tối ưu (6 hướng)</li>
                        <li>✅ Kiểm tra trọng lượng tự động</li>
                        <li>✅ Hiển thị 3D trực quan</li>
                        <li>✅ Thống kê chi tiết</li>
                    </ul>
                </div>

                <div class="section" style="border: none;">
                    <h3 class="section-title">💡 Lưu ý</h3>
                    <div style="background: #fef3c7; padding: 12px; border-radius: 8px; font-size: 0.9rem; line-height: 1.6;">
                        <strong>Cảnh báo quá tải:</strong> Hệ thống sẽ tự động bỏ qua các kiện hàng nếu tổng trọng lượng vượt quá giới hạn cho phép của xe.
                    </div>
                    <div style="background: #dbeafe; padding: 12px; border-radius: 8px; font-size: 0.9rem; line-height: 1.6; margin-top: 10px;">
                        <strong>Tối ưu hóa:</strong> Hệ thống sẽ cố gắng xếp tối đa số lượng hàng hóa vào xe bằng thuật toán 3D Bin Packing.
                    </div>
                </div>
            </div>
        </div>

        <!-- 3D VIEWER -->
        <div id="viewer-container">
            <div id="author-tag">
                👨‍💻 Created by frankie.vu
            </div>

            <div id="stats-panel">
                <div class="stats-title">📊 Thống Kê</div>
                
                <div class="stat-row">
                    <span>Số kiện:</span>
                    <span class="stat-value" id="st-count">0 / 0</span>
                </div>
                
                <div class="stat-row">
                    <span>Trọng lượng:</span>
                    <span class="stat-value" id="st-weight">0 / 0 kg</span>
                </div>
                <div class="progress-bar-container">
                    <div class="progress-bar progress-weight" id="bar-weight"></div>
                </div>
                
                <div class="stat-row">
                    <span>Thể tích:</span>
                    <span class="stat-value" id="st-vol">0 / 0 m³</span>
                </div>
                <div class="progress-bar-container">
                    <div class="progress-bar progress-volume" id="bar-vol"></div>
                </div>
                
                <div class="stat-row">
                    <span>Hiệu suất xếp:</span>
                    <span class="stat-value" id="st-efficiency">0%</span>
                </div>
            </div>

            <div id="controls-overlay">
                <button class="ctrl-btn" onclick="resetCamera()">🎯 Góc nhìn mặc định</button>
                <button class="ctrl-btn" onclick="toggleRotate()">
                    🔄 Tự động xoay: <span id="rotate-status">Tắt</span>
                </button>
            </div>

            <div id="canvas-container"></div>
        </div>
    </div>

    <script>
        // ============ DATA & PRESETS ============
        const vehiclePresets = {
            '1.25T': { l: 3.1, w: 1.6, h: 1.6, weight: 1250 },
            '2.5T':  { l: 4.2, w: 1.7, h: 1.75, weight: 2500 },
            '3.5T':  { l: 5.1, w: 2.0, h: 2.0, weight: 3500 },
            '5T':    { l: 5.8, w: 2.1, h: 2.1, weight: 5000 },
            '8T':    { l: 7.3, w: 2.3, h: 2.3, weight: 8000 },
            '10T':   { l: 9.5, w: 2.35, h: 2.3, weight: 10000 },
            '20ft':  { l: 5.9, w: 2.35, h: 2.39, weight: 25000 },
            '40ft':  { l: 12.03, w: 2.35, h: 2.39, weight: 28000 }
        };

        let items = [];
        let currentContainer = { l: 5.9, w: 2.35, h: 2.39, maxW: 25000 };
        let currentPreset = '20ft';

        // ============ TAB MANAGEMENT ============
        function switchTab(index) {
            const tabs = document.querySelectorAll('.tab-btn');
            const contents = document.querySelectorAll('.tab-content');
            
            tabs.forEach((tab, i) => {
                if (i === index) {
                    tab.classList.add('active');
                    contents[i].classList.add('active');
                } else {
                    tab.classList.remove('active');
                    contents[i].classList.remove('active');
                }
            });
        }

        // ============ PRESET SELECTION ============
        function selectPreset(presetId) {
            currentPreset = presetId;
            
            // Update UI
            document.querySelectorAll('.preset-card').forEach(card => {
                card.classList.remove('selected');
            });
            event.target.closest('.preset-card').classList.add('selected');
            
            // Apply preset
            const preset = vehiclePresets[presetId];
            document.getElementById('v-l').value = preset.l;
            document.getElementById('v-w').value = preset.w;
            document.getElementById('v-h').value = preset.h;
            document.getElementById('v-weight').value = preset.weight;
            
            updateContainer();
        }

        // ============ CONTAINER UPDATE ============
        function updateContainer() {
            currentContainer.l = parseFloat(document.getElementById('v-l').value);
            currentContainer.w = parseFloat(document.getElementById('v-w').value);
            currentContainer.h = parseFloat(document.getElementById('v-h').value);
            currentContainer.maxW = parseFloat(document.getElementById('v-weight').value);
            
            updateContainerVisualization();
            checkWeight();
        }

        // ============ ITEM MANAGEMENT ============
        function addItem() {
            const item = {
                l: parseFloat(document.getElementById('p-l').value),
                w: parseFloat(document.getElementById('p-w').value),
                h: parseFloat(document.getElementById('p-h').value),
                weight: parseFloat(document.getElementById('p-weight').value),
                qty: parseInt(document.getElementById('p-qty').value),
                color: document.getElementById('p-color').value
            };
            
            items.push(item);
            renderItemList();
            checkWeight();
        }

        function renderItemList() {
            const ul = document.getElementById('item-list');
            ul.innerHTML = '';
            
            items.forEach((item, idx) => {
                ul.innerHTML += `
                    <li class="list-item">
                        <div class="item-info">
                            <div class="item-color" style="background: ${item.color}"></div>
                            <div class="item-details">
                                <strong>${item.qty}x</strong> ${item.l}×${item.w}×${item.h} cm, ${item.weight} kg/cái
                            </div>
                        </div>
                        <button class="btn btn-danger btn-small" onclick="removeItem(${idx})">✕</button>
                    </li>
                `;
            });
        }

        function removeItem(idx) {
            items.splice(idx, 1);
            renderItemList();
            checkWeight();
        }

        function clearItems() {
            if (items.length === 0) return;
            if (confirm('Bạn có chắc muốn xóa tất cả hàng hóa?')) {
                items = [];
                renderItemList();
                checkWeight();
            }
        }

        // ============ WEIGHT CHECK ============
        function checkWeight() {
            const warningBox = document.getElementById('weight-warning');
            let totalWeight = 0;
            
            items.forEach(item => {
                totalWeight += item.weight * item.qty;
            });

            if (totalWeight === 0) {
                warningBox.classList.remove('show', 'alert-warning', 'alert-danger');
                return;
            }

            const percentage = (totalWeight / currentContainer.maxW) * 100;

            if (totalWeight > currentContainer.maxW) {
                warningBox.className = 'alert alert-danger show';
                warningBox.innerHTML = `
                    <strong>⚠️ CẢNH BÁO QUÁ TẢI!</strong>
                    Tổng khối lượng <strong>${totalWeight.toLocaleString()} kg</strong> vượt quá tải trọng 
                    <strong>${currentContainer.maxW.toLocaleString()} kg</strong> (vượt ${(totalWeight - currentContainer.maxW).toLocaleString()} kg)
                `;
            } else if (percentage >= 90) {
                warningBox.className = 'alert alert-warning show';
                warningBox.innerHTML = `
                    <strong>⚡ Cảnh báo gần đầy!</strong>
                    Đang dùng ${percentage.toFixed(1)}% tải trọng. 
                    Còn trống: <strong>${(currentContainer.maxW - totalWeight).toLocaleString()} kg</strong>
                `;
            } else {
                warningBox.classList.remove('show');
            }
        }

        // ============ THREE.JS SETUP ============
        let scene, camera, renderer, controls;
        let containerGroup, itemsGroup;
        let autoRotate = false;

        function init3D() {
            const container = document.getElementById('canvas-container');
            
            scene = new THREE.Scene();
            scene.background = new THREE.Color(0xe0f2fe);
            scene.fog = new THREE.Fog(0xe0f2fe, 20, 50);
            
            camera = new THREE.PerspectiveCamera(
                50,
                container.offsetWidth / container.offsetHeight,
                0.1,
                100
            );
            camera.position.set(10, 10, 10);
            
            renderer = new THREE.WebGLRenderer({ antialias: true });
            renderer.setSize(container.offsetWidth, container.offsetHeight);
            renderer.shadowMap.enabled = true;
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;
            container.appendChild(renderer.domElement);
            
            controls = new THREE.OrbitControls(camera, renderer.domElement);
            controls.enableDamping = true;
            controls.dampingFactor = 0.05;
            controls.maxPolarAngle = Math.PI / 2;
            
            // Lights
            const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
            scene.add(ambientLight);
            
            const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
            dirLight.position.set(15, 25, 15);
            dirLight.castShadow = true;
            dirLight.shadow.mapSize.width = 2048;
            dirLight.shadow.mapSize.height = 2048;
            dirLight.shadow.camera.near = 0.5;
            dirLight.shadow.camera.far = 50;
            dirLight.shadow.camera.left = -20;
            dirLight.shadow.camera.right = 20;
            dirLight.shadow.camera.top = 20;
            dirLight.shadow.camera.bottom = -20;
            scene.add(dirLight);
            
            const hemiLight = new THREE.HemisphereLight(0xffffff, 0x444444, 0.5);
            scene.add(hemiLight);
            
            // Groups
            containerGroup = new THREE.Group();
            itemsGroup = new THREE.Group();
            scene.add(containerGroup);
            scene.add(itemsGroup);
            
            // Grid
            const gridHelper = new THREE.GridHelper(30, 30, 0x888888, 0xcccccc);
            scene.add(gridHelper);
            
            // Resize
            window.addEventListener('resize', () => {
                camera.aspect = container.offsetWidth / container.offsetHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(container.offsetWidth, container.offsetHeight);
            });
            
            animate();
            updateContainerVisualization();
        }

        function updateContainerVisualization() {
            while (containerGroup.children.length > 0) {
                containerGroup.remove(containerGroup.children[0]);
            }
            
            const { l, w, h } = currentContainer;
            
            // Floor
            const floorGeo = new THREE.BoxGeometry(l, 0.08, w);
            const floorMat = new THREE.MeshStandardMaterial({ 
                color: 0x555555,
                roughness: 0.8,
                metalness: 0.2
            });
            const floor = new THREE.Mesh(floorGeo, floorMat);
            floor.position.set(l/2, -0.04, w/2);
            floor.receiveShadow = true;
            containerGroup.add(floor);
            
            // Container box (transparent)
            const boxGeo = new THREE.BoxGeometry(l, h, w);
            const boxMat = new THREE.MeshPhysicalMaterial({
                color: 0x2563eb,
                transparent: true,
                opacity: 0.08,
                side: THREE.DoubleSide,
                depthWrite: false,
                roughness: 0.1,
                metalness: 0.1
            });
            const box = new THREE.Mesh(boxGeo, boxMat);
            box.position.set(l/2, h/2, w/2);
            containerGroup.add(box);
            
            // Edges
            const edges = new THREE.EdgesGeometry(boxGeo);
            const line = new THREE.LineSegments(
                edges,
                new THREE.LineBasicMaterial({ color: 0x1e40af, linewidth: 2 })
            );
            line.position.copy(box.position);
            containerGroup.add(line);
            
            controls.target.set(l/2, h/2, w/2);
            resetCamera();
        }

        // ============ PACKING ALGORITHM ============
        function runSimulation() {
            // Show loading
            document.getElementById('loading').classList.add('show');
            
            setTimeout(() => {
                performPacking();
                document.getElementById('loading').classList.remove('show');
            }, 100);
        }

        function performPacking() {
            // Clear existing items
            while (itemsGroup.children.length > 0) {
                itemsGroup.remove(itemsGroup.children[0]);
            }
            
            const { l: C_L, w: C_W, h: C_H, maxW } = currentContainer;
            const totalVol = C_L * C_W * C_H;
            
            let usedVol = 0;
            let currentWeight = 0;
            let packedCount = 0;
            
            // Flatten items
            let flatItems = [];
            items.forEach(type => {
                for (let i = 0; i < type.qty; i++) {
                    flatItems.push({
                        l: type.l / 100,
                        w: type.w / 100,
                        h: type.h / 100,
                        weight: type.weight,
                        color: type.color
                    });
                }
            });
            
            const totalItems = flatItems.length;
            
            // Sort by volume (largest first)
            flatItems.sort((a, b) => {
                const volA = a.l * a.w * a.h;
                const volB = b.l * b.w * b.h;
                return volB - volA;
            });
            
            // Initialize empty spaces
            let spaces = [{
                x: 0, y: 0, z: 0,
                l: C_L, w: C_W, h: C_H
            }];
            
            // Try to fit each item
            for (let item of flatItems) {
                if (currentWeight + item.weight > maxW) continue;
                
                spaces.sort((a, b) => {
                    if (Math.abs(a.y - b.y) > 0.01) return a.y - b.y;
                    if (Math.abs(a.z - b.z) > 0.01) return a.z - b.z;
                    return a.x - b.x;
                });
                
                let placed = false;
                
                for (let i = 0; i < spaces.length; i++) {
                    const space = spaces[i];
                    const fit = tryFitItem(item, space);
                    
                    if (fit) {
                        drawPackedBox(
                            fit.l, fit.w, fit.h,
                            space.x, space.y, space.z,
                            item.color
                        );
                        
                        currentWeight += item.weight;
                        usedVol += fit.l * fit.w * fit.h;
                        packedCount++;
                        
                        spaces.splice(i, 1);
                        
                        // Create new spaces
                        if (space.h > fit.h) {
                            spaces.push({
                                x: space.x, y: space.y + fit.h, z: space.z,
                                l: fit.l, w: fit.w, h: space.h - fit.h
                            });
                        }
                        if (space.l > fit.l) {
                            spaces.push({
                                x: space.x + fit.l, y: space.y, z: space.z,
                                l: space.l - fit.l, w: space.w, h: space.h
                            });
                        }
                        if (space.w > fit.w) {
                            spaces.push({
                                x: space.x, y: space.y, z: space.z + fit.w,
                                l: fit.l, w: space.w - fit.w, h: space.h
                            });
                        }
                        
                        placed = true;
                        break;
                    }
                }
            }
            
            updateStats(packedCount, totalItems, currentWeight, usedVol, totalVol);
        }

        function tryFitItem(item, space) {
            const orientations = [
                { l: item.l, w: item.w, h: item.h },
                { l: item.l, w: item.h, h: item.w },
                { l: item.w, w: item.l, h: item.h },
                { l: item.w, w: item.h, h: item.l },
                { l: item.h, w: item.l, h: item.w },
                { l: item.h, w: item.w, h: item.l }
            ];
            
            for (let orient of orientations) {
                if (orient.l <= space.l && orient.w <= space.w && orient.h <= space.h) {
                    return orient;
                }
            }
            return null;
        }

        function drawPackedBox(l, w, h, x, y, z, color) {
            const geometry = new THREE.BoxGeometry(l, h, w);
            const material = new THREE.MeshStandardMaterial({
                color: color,
                roughness: 0.6,
                metalness: 0.1
            });
            const mesh = new THREE.Mesh(geometry, material);
            
            const edges = new THREE.EdgesGeometry(geometry);
            const line = new THREE.LineSegments(
                edges,
                new THREE.LineBasicMaterial({ color: 0x000000 })
            );
            mesh.add(line);
            
            mesh.position.set(x + l/2, y + h/2, z + w/2);
            mesh.castShadow = true;
            mesh.receiveShadow = true;
            
            // Animation
            mesh.scale.set(0.1, 0.1, 0.1);
            itemsGroup.add(mesh);
            
            let scale = 0.1;
            const interval = setInterval(() => {
                scale += 0.18;
                if (scale >= 1) {
                    mesh.scale.set(1, 1, 1);
                    clearInterval(interval);
                } else {
                    mesh.scale.set(scale, scale, scale);
                }
            }, 16);
        }

        function updateStats(packed, total, weight, usedVol, totalVol) {
            document.getElementById('st-count').textContent = `${packed} / ${total}`;
            document.getElementById('st-weight').textContent = 
                `${weight.toLocaleString()} / ${currentContainer.maxW.toLocaleString()} kg`;
            document.getElementById('st-vol').textContent = 
                `${usedVol.toFixed(2)} / ${totalVol.toFixed(2)} m³`;
            
            const weightPercent = Math.min((weight / currentContainer.maxW) * 100, 100);
            const volPercent = Math.min((usedVol / totalVol) * 100, 100);
            const efficiency = packed === total ? 100 : (packed / total * 100);
            
            document.getElementById('bar-weight').style.width = weightPercent + '%';
            document.getElementById('bar-vol').style.width = volPercent + '%';
            document.getElementById('st-efficiency').textContent = efficiency.toFixed(1) + '%';
            
            // Show warning if not all items packed
            if (packed < total) {
                const warningBox = document.getElementById('weight-warning');
                warningBox.className = 'alert alert-warning show';
                warningBox.innerHTML = `
                    <strong>⚠️ Không xếp hết!</strong>
                    Chỉ xếp được <strong>${packed}/${total}</strong> kiện. 
                    Còn lại <strong>${total - packed}</strong> kiện do hết chỗ hoặc quá tải.
                `;
            }
        }

        // ============ CAMERA CONTROLS ============
        function resetCamera() {
            const { l, w, h } = currentContainer;
            const maxDim = Math.max(l, w, h);
            camera.position.set(l * 1.5, h * 1.8, w * 1.5);
            controls.target.set(l/2, h/2, w/2);
            controls.update();
        }

        function toggleRotate() {
            autoRotate = !autoRotate;
            controls.autoRotate = autoRotate;
            controls.autoRotateSpeed = 2.0;
            document.getElementById('rotate-status').textContent = autoRotate ? 'Bật' : 'Tắt';
        }

        // ============ UTILITIES ============
        function resetAll() {
            if (confirm('Bạn có chắc muốn làm mới toàn bộ?')) {
                items = [];
                renderItemList();
                selectPreset('20ft');
                while (itemsGroup.children.length > 0) {
                    itemsGroup.remove(itemsGroup.children[0]);
                }
                updateStats(0, 0, 0, 0, currentContainer.l * currentContainer.w * currentContainer.h);
                checkWeight();
            }
        }

        function exportData() {
            const data = {
                container: currentContainer,
                items: items,
                timestamp: new Date().toISOString()
            };
            
            const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `truck-loading-${Date.now()}.json`;
            a.click();
            URL.revokeObjectURL(url);
        }

        // ============ ANIMATION LOOP ============
        function animate() {
            requestAnimationFrame(animate);
            controls.update();
            renderer.render(scene, camera);
        }

        // ============ INIT ============
        init3D();
    </script>
</body>
</html>
