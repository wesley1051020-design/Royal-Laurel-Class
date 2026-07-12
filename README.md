<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EVA AIR Royal Laurel Class IFE</title>
    <style>
        /* 長榮航空皇璽桂冠艙專屬奢華墨綠、金屬金與曜石黑 */
        :root {
            --eva-green: #005a36;
            --eva-gold: #c5a059;
            --bg-dark: #070f0d;
            --panel-bg: rgba(12, 26, 21, 0.9);
            --panel-border: rgba(197, 160, 89, 0.35);
            --text-light: #f5f7f6;
            --text-muted: #8fa09a;
            --danger-red: #d9534f;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-light);
            height: 100vh;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }

        /* 頂部狀態欄 */
        .status-bar {
            height: 50px;
            background: linear-gradient(to bottom, #001f12, transparent);
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 30px;
            font-size: 14px;
            letter-spacing: 1px;
            border-bottom: 1px solid rgba(197, 160, 89, 0.15);
        }

        .flight-info-mini span {
            margin-right: 25px;
            color: var(--text-muted);
        }
        .flight-info-mini span strong {
            color: var(--eva-gold);
        }

        .system-status {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .dnd-btn {
            background: transparent;
            border: 1px solid var(--eva-gold);
            color: var(--eva-gold);
            padding: 4px 14px;
            border-radius: 15px;
            cursor: pointer;
            font-size: 12px;
            transition: all 0.3s;
        }
        .dnd-btn.active {
            background-color: var(--danger-red);
            border-color: var(--danger-red);
            color: white;
            box-shadow: 0 0 10px rgba(217, 83, 79, 0.6);
        }

        /* 主內容區 */
        .main-container {
            flex: 1;
            display: flex;
            padding: 25px 30px;
            gap: 25px;
            overflow: hidden;
        }

        /* 左側導覽列 */
        .sidebar {
            width: 110px;
            background: var(--panel-bg);
            border: 1px solid var(--panel-border);
            border-radius: 16px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            gap: 20px;
            padding: 20px 0;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }

        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 85px;
            color: var(--text-muted);
            cursor: pointer;
            transition: all 0.3s;
            font-size: 13px;
            gap: 8px;
        }

        .nav-item svg {
            width: 26px;
            height: 26px;
            fill: currentColor;
        }

        .nav-item:hover, .nav-item.active {
            color: var(--eva-gold);
        }
        .nav-item.active {
            background: linear-gradient(90deg, rgba(197, 160, 89, 0.12) 0%, transparent 100%);
            border-left: 4px solid var(--eva-gold);
        }

        /* 右側內文視窗 */
        .content-display {
            flex: 1;
            background: var(--panel-bg);
            border: 1px solid var(--panel-border);
            border-radius: 16px;
            padding: 35px;
            overflow-y: auto;
            position: relative;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }

        .content-panel {
            display: none;
            animation: fadeIn 0.4s ease-out forwards;
        }

        .content-panel.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        h2 {
            font-size: 24px;
            color: var(--text-light);
            font-weight: 300;
            letter-spacing: 1px;
            margin-bottom: 25px;
            border-bottom: 1px solid rgba(255,255,255,0.05);
            padding-bottom: 10px;
        }
        h2 span {
            color: var(--eva-gold);
            font-size: 18px;
            margin-left: 10px;
        }

        /* ==========================================
           1. 首頁 (Welcome Panel)
           ========================================== */
        .welcome-hero {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 10px;
            border-bottom: 1px solid rgba(255,255,255,0.05);
            padding-bottom: 30px;
        }
        .welcome-text h1 {
            font-size: 30px;
            font-weight: 300;
            letter-spacing: 1px;
            margin-bottom: 10px;
        }
        .welcome-text h1 span {
            color: var(--eva-gold);
            font-weight: 400;
        }
        .welcome-text p {
            color: var(--text-muted);
            font-size: 16px;
        }
        .seat-badge {
            background: linear-gradient(135deg, #0a2218 0%, #040d0a 100%);
            border: 1px solid var(--eva-gold);
            padding: 15px 35px;
            border-radius: 12px;
            text-align: center;
        }
        .seat-badge div {
            font-size: 11px;
            color: var(--text-muted);
            letter-spacing: 1px;
        }
        .seat-badge span {
            font-size: 30px;
            font-weight: bold;
            color: var(--eva-gold);
        }

        .dashboard-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 30px;
        }
        .dash-card {
            background: rgba(255,255,255,0.02);
            border: 1px solid rgba(197, 160, 89, 0.1);
            border-radius: 12px;
            padding: 22px;
        }
        .dash-card h3 {
            color: var(--eva-gold);
            font-size: 14px;
            margin-bottom: 12px;
            letter-spacing: 1px;
        }

        /* ==========================================
           2. 影音娛樂 (Entertainment Panel)
           ========================================== */
        .movie-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            gap: 25px;
        }
        .movie-card {
            background: #040806;
            border-radius: 10px;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 1px solid rgba(255,255,255,0.05);
        }
        .movie-card:hover {
            transform: scale(1.04);
            border-color: var(--eva-gold);
            box-shadow: 0 10px 20px rgba(0,0,0,0.6);
        }
        .movie-poster {
            height: 240px;
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: #111;
            position: relative;
        }
        .play-icon-overlay {
            position: absolute;
            width: 45px; height: 45px;
            background: rgba(0, 90, 54, 0.85);
            border: 1px solid var(--eva-gold);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            transition: opacity 0.3s;
        }
        .movie-card:hover .play-icon-overlay {
            opacity: 1;
        }
        .movie-info {
            padding: 14px;
            background: #08120e;
        }
        .movie-title {
            font-size: 15px;
            font-weight: bold;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        .movie-meta {
            font-size: 12px;
            color: var(--text-muted);
            margin-top: 5px;
        }

        /* 實際影片播放器彈窗 */
        .video-player-modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100vw; height: 100vh;
            background: #000;
            z-index: 9999;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        .video-wrapper {
            width: 85%;
            height: 75%;
            position: relative;
            background: #000;
            border: 1px solid var(--eva-gold);
            box-shadow: 0 0 30px rgba(197, 160, 89, 0.2);
        }
        video {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }
        .close-player {
            position: absolute;
            top: -50px; right: 0;
            background: transparent;
            border: 1px solid var(--eva-gold);
            color: var(--eva-gold);
            padding: 6px 18px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 13px;
            transition: all 0.3s;
        }
        .close-player:hover {
            background: var(--eva-gold);
            color: #000;
        }

        /* ==========================================
           3. 空中餐飲 (Dining Panel)
           ========================================== */
        .dining-container {
            display: flex;
            gap: 25px;
            height: 80%;
        }
        .menu-sections {
            flex: 2;
            overflow-y: auto;
            padding-right: 10px;
        }
        .menu-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }
        .menu-item {
            background: rgba(255,255,255,0.02);
            border: 1px solid rgba(255,255,255,0.05);
            border-radius: 12px;
            padding: 15px;
            display: flex;
            gap: 15px;
            align-items: center;
        }
        .menu-thumb {
            width: 85px;
            height: 85px;
            background-size: cover;
            background-position: center;
            border-radius: 8px;
            background-color: #111;
        }
        .menu-details {
            flex: 1;
        }
        .menu-name {
            font-size: 15px;
            font-weight: bold;
        }
        .menu-desc {
            font-size: 12px;
            color: var(--text-muted);
            margin: 4px 0 8px 0;
        }
        .order-btn {
            background: transparent;
            border: 1px solid var(--eva-gold);
            color: var(--eva-gold);
            padding: 4px 14px;
            border-radius: 15px;
            cursor: pointer;
            font-size: 12px;
            transition: all 0.3s;
        }
        .order-btn:hover {
            background: var(--eva-gold);
            color: #000;
        }

        .cart-panel {
            flex: 1;
            background: rgba(0,0,0,0.25);
            border: 1px solid rgba(197, 160, 89, 0.15);
            padding: 20px;
            display: flex;
            flex-direction: column;
            border-radius: 12px;
        }
        .cart-title {
            font-size: 16px;
            border-bottom: 1px solid rgba(197, 160, 89, 0.2);
            padding-bottom: 10px;
            margin-bottom: 15px;
            color: var(--eva-gold);
            letter-spacing: 1px;
        }
        .cart-items {
            flex: 1;
            overflow-y: auto;
        }
        .cart-row {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            margin-bottom: 12px;
        }
        .checkout-btn {
            background: var(--eva-gold);
            color: #000;
            border: none;
            padding: 12px;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
            margin-top: 15px;
            letter-spacing: 1px;
            transition: background 0.3s;
        }
        .checkout-btn:hover {
            background: #b39049;
        }

        /* ==========================================
           4. 飛行地圖 (修正飛機朝向與弧線動態)
           ========================================== */
        .map-view {
            background: radial-gradient(circle, #09261a 0%, #030a07 100%);
            height: 340px;
            border-radius: 12px;
            position: relative;
            overflow: hidden;
            border: 1px solid rgba(197, 160, 89, 0.2);
        }
        .flight-path-svg {
            position: absolute;
            width: 100%;
            height: 100%;
        }
        #dynamicPlane {
            position: absolute;
            transform-origin: center center;
            will-change: left, top, transform;
            transition: left 0.1s linear, top 0.1s linear, transform 0.1s linear;
        }
        .map-city {
            position: absolute;
            font-size: 12px;
            background: rgba(0,0,0,0.6);
            padding: 4px 8px;
            border-radius: 4px;
            border: 1px solid rgba(255,255,255,0.1);
        }
        .map-telemetry {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
            margin-top: 25px;
        }
        .telemetry-box {
            background: rgba(255,255,255,0.02);
            border: 1px solid rgba(197, 160, 89, 0.1);
            padding: 15px;
            border-radius: 8px;
            text-align: center;
        }
        .telemetry-val {
            font-size: 22px;
            color: var(--eva-gold);
            font-weight: bold;
            margin-top: 5px;
        }

        /* ==========================================
           5. 客艙服務 (Service Panel)
           ========================================== */
        .service-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
        }
        .service-card {
            background: rgba(255,255,255,0.02);
            border: 1px solid rgba(197, 160, 89, 0.1);
            border-radius: 12px;
            padding: 35px 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
        }
        .service-card:hover {
            border-color: var(--eva-gold);
            background: rgba(0, 90, 54, 0.1);
        }
        .service-card svg {
            width: 42px;
            height: 42px;
            fill: var(--eva-gold);
            margin-bottom: 15px;
        }
        .service-card h3 {
            font-size: 16px;
            margin-bottom: 8px;
        }
        .service-card p {
            font-size: 13px;
            color: var(--text-muted);
        }

        /* 全域提示訊息 */
        .toast-notification {
            position: fixed;
            bottom: 30px; right: 30px;
            background: #0c1a15;
            border: 1px solid var(--eva-gold);
            padding: 15px 30px;
            border-radius: 8px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.6);
            transform: translateY(100px);
            opacity: 0;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            z-index: 10000;
            font-size: 14px;
        }
        .toast-notification.show {
            transform: translateY(0);
            opacity: 1;
        }
    </style>
</head>
<body>

    <div class="status-bar">
        <div class="flight-info-mini">
            <span>航班 <strong>BR128</strong></span>
            <span>航線 <strong>台北 (TPE) ➔ 名古屋 (NGO)</strong></span>
            <span>剩餘航程 <strong id="remTime">01:45</strong></span>
        </div>
        <div class="system-status">
            <button class="dnd-btn" id="dndToggle" onclick="toggleDND()">請勿打擾 DND</button>
            <span id="digitalClock">10:04</span>
        </div>
    </div>

    <div class="main-container">
        <div class="sidebar">
            <div class="nav-item active" onclick="switchPanel('welcome', this)">
                <svg viewBox="0 0 24 24"><path d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z"/></svg>
                <span>首頁</span>
            </div>
            <div class="nav-item" onclick="switchPanel('entertainment', this)">
                <svg viewBox="0 0 24 24"><path d="M18 4l2 4h-3l-2-4h-2l2 4h-3l-2-4H8l2 4H7L5 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V4h-4z"/></svg>
                <span>電影娛樂</span>
            </div>
            <div class="nav-item" onclick="switchPanel('dining', this)">
                <svg viewBox="0 0 24 24"><path d="M11 9H9V2H7v7H5V2H3v7c0 2.12 1.66 3.84 3.75 3.97V22h2.5v-10.03C11.34 11.84 13 10.12 13 8V2h-2v7zm4-3v5h1v11h2V2c-1.66 0-3 1.34-3 4z"/></svg>
                <span>皇璽美饌</span>
            </div>
            <div class="nav-item" onclick="switchPanel('map', this); initMovingMap();">
                <svg viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-12-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg>
                <span>飛行地圖</span>
            </div>
            <div class="nav-item" onclick="switchPanel('service', this)">
                <svg viewBox="0 0 24 24"><path d="M12 22c1.1 0 2-.9 2-2h-4c0 1.1.89 2 2 2zm6-6v-5c0-3.07-1.64-5.64-4.5-6.32V4c0-.83-.67-1.5-1.5-1.5s-1.5.67-1.5 1.5v.68C7.63 5.36 6 7.92 6 11v5l-2 2v1h16v-1l-2-2z"/></svg>
                <span>客艙服務</span>
            </div>
        </div>

        <div class="content-display">
            
            <div id="welcome" class="content-panel active">
                <div class="welcome-hero">
                    <div class="welcome-text">
                        <h1>歡迎搭乘 <span>長榮航空 皇璽桂冠艙</span></h1>
                        <p>精選免受網域限制的客艙公用影片。可前往「電影娛樂」點選觀看真實電影畫面。</p>
                    </div>
                    <div class="seat-badge">
                        <div>SEAT / 座位</div>
                        <span>07A</span>
                    </div>
                </div>
                <div class="dashboard-grid">
                    <div class="dash-card">
                        <h3>今日精選高畫質電影</h3>
                        <p style="color: var(--text-light); font-size:15px; margin-bottom:5px;">《湛藍深海世界》與《星際探索》</p>
                        <p style="color: var(--text-muted); font-size:13px;">為確保 100% 可順暢看片，已改為高相容性全數位 MP4 直連伺服器。</p>
                    </div>
                    <div class="dash-card">
                        <h3>當前航線簡報</h3>
                        <p style="font-size:14px; line-height: 1.6;">
                            出發地：台北桃園國際機場 (TPE)<br>
                            目的地：名古屋中部國際機場 (NGO)<br>
                            飛機狀態：已修正航線貝茲曲線與機頭追蹤仰角
                        </p>
                    </div>
                </div>
            </div>

            <div id="entertainment" class="content-panel">
                <h2>皇璽院線劇院 <span>真實電影串流（點擊即可播放）</span></h2>
                <div class="movie-grid">
                    
                    <div class="movie-card" onclick="playRealMovie('湛藍深海世界', 'https://vjs.zencdn.net/v/oceans.mp4')">
                        <div class="movie-poster" style="background-image: url('https://images.unsplash.com/photo-1534447677768-be436bb09401?w=400');">
                            <div class="play-icon-overlay">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="#fff"><path d="M8 5v14l11-7z"/></svg>
                            </div>
                        </div>
                        <div class="movie-info">
                            <div class="movie-title">湛藍深海世界</div>
                            <div class="movie-meta">生態紀實 / 1080P 直連 / 點擊觀看</div>
                        </div>
                    </div>

                    <div class="movie-card" onclick="playRealMovie('星際太空探索記', 'https://media.w3.org/2010/05/sintel/trailer.mp4')">
                        <div class="movie-poster" style="background-image: url('https://images.unsplash.com/photo-1506703719100-a0f3a48c0f86?w=400');">
                            <div class="play-icon-overlay">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="#fff"><path d="M8 5v14l11-7z"/></svg>
                            </div>
                        </div>
                        <div class="movie-info">
                            <div class="movie-title">星際太空探索記</div>
                            <div class="movie-meta">科幻冒險 / 官方高速源 / 點擊觀看</div>
                        </div>
                    </div>
                </div>
            </div>

            <div id="dining" class="content-panel">
                <h2>皇璽美饌與名廚佳餚 <span>Dine-on-Demand</span></h2>
                <div class="dining-container">
                    <div class="menu-sections">
                        <h3 style="color:var(--eva-gold); margin-bottom:12px; font-weight: normal;">機上隨選限定餐點</h3>
                        <div class="menu-grid">
                            <div class="menu-item">
                                <div class="menu-thumb" style="background-image: url('https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=200');"></div>
                                <div class="menu-details">
                                    <div class="menu-name">鼎泰豐精選元盅雞麵</div>
                                    <div class="menu-desc">長榮經典合作，甘甜清爽雞湯底搭配手工經典麵條。</div>
                                    <button class="order-btn" onclick="addToCart('鼎泰豐元盅雞麵')">選取此餐點</button>
                                </div>
                            </div>
                            <div class="menu-item">
                                <div class="menu-thumb" style="background-image: url('https://images.unsplash.com/photo-1544025162-d76694265947?w=200');"></div>
                                <div class="menu-details">
                                    <div class="menu-name">炙烤日本和牛牛排</div>
                                    <div class="menu-desc">頂級黑毛和牛菲力，佐特調黑松露松露醬汁。</div>
                                    <button class="order-btn" onclick="addToCart('炙烤日本和牛牛排')">選取此餐點</button>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="cart-panel">
                        <div class="cart-title">主廚現做餐單</div>
                        <div class="cart-items" id="cartItemsList">
                            <p style="color: var(--text-muted); font-size:13px; text-align:center; margin-top:20px;">尚未選取任何珍饈</p>
                        </div>
                        <button class="checkout-btn" onclick="submitOrder()">送出客艙點餐需求</button>
                    </div>
                </div>
            </div>

            <div id="map" class="content-panel">
                <h2>實時飛行地圖 <span>Moving Map</span></h2>
                <div class="map-view" id="mapWindow">
                    <svg class="flight-path-svg">
                        <path id="routeCurve" d="M 120 280 Q 380 140 640 90" fill="transparent" stroke="rgba(197, 160, 89, 0.4)" stroke-width="3" stroke-dasharray="6,6" />
                    </svg>
                    
                    <div id="dynamicPlane">
                        <svg width="34" height="34" viewBox="0 0 24 24" fill="#c5a059" style="transform: rotate(90deg);"><path d="M21 16v-2l-8-5V3.5c0-.83-.67-1.5-1.5-1.5S10 2.67 10 3.5V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5l8 2.5z"/></svg>
                    </div>

                    <div class="map-city" style="left:55px; top:290px; color: var(--text-muted);">台北桃園 (TPE)</div>
                    <div class="map-city" style="right:45px; top:55px; color: var(--eva-gold); border-color: var(--eva-gold);">名古屋 (NGO)</div>
                </div>
                <div class="map-telemetry">
                    <div class="telemetry-box">
                        <div style="font-size:11px; color:var(--text-muted);">地速 Ground Speed</div>
                        <div class="telemetry-val" id="teleSpeed">845 km/h</div>
                    </div>
                    <div class="telemetry-box">
                        <div style="font-size:11px; color:var(--text-muted);">高度 Altitude</div>
                        <div class="telemetry-val">35,000 ft</div>
                    </div>
                    <div class="telemetry-box">
                        <div style="font-size:11px; color:var(--text-muted);">沿途風向 Wind</div>
                        <div class="telemetry-val">▲ 14 km/h</div>
                    </div>
                    <div class="telemetry-box">
                        <div style="font-size:11px; color:var(--text-muted);">距離目的地 Distance</div>
                        <div class="telemetry-val" id="teleDist">1,240 km</div>
                    </div>
                </div>
            </div>

            <div id="service" class="content-panel">
                <h2>皇璽桂冠艙 客艙尊榮服務 <span>Service</span></h2>
                <div class="service-grid">
                    <div class="service-card" onclick="requestService('呼叫空服員服務')">
                        <svg viewBox="0 0 24 24"><path d="M12 2c-4.97 0-9 4.03-9 9 0 2.12.74 4.07 1.97 5.61L4.35 19.4c-.39.39-.39 1.02 0 1.41.39.39 1.02.39 1.41 0l2.79-2.79C10.09 18.64 11.03 19 12 19c4.97 0 9-4.03 9-9s-4.03-9-9-9zm0 15c-3.31 0-6-2.69-6-6s2.69-6 6-6 6 2.69 6 6-2.69 6-6 6z"/></svg>
                        <h3>呼叫空服員</h3>
                        <p>專屬乘務人員將前來為您提供協助</p>
                    </div>
                    <div class="service-card" onclick="requestService('索取吳季剛聯名睡衣')">
                        <svg viewBox="0 0 24 24"><path d="M20 10H4v2h16v-2zm0-4H4v2h16V6zm0 8H4v2h16v-2zm0 4H4v2h16v-2z"/></svg>
                        <h3>Jason Wu 聯名睡衣</h3>
                        <p>為您遞上經典皇璽桂冠艙專屬睡衣</p>
                    </div>
                    <div class="service-card" onclick="requestService('索取精品品牌過夜包')">
                        <svg viewBox="0 0 24 24"><path d="M17 5V3c0-1.1-.9-2-2-2H9c-1.1 0-2 .9-2 2v2H2v15c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V5h-5zM9 3h6v2H9V3zm11 17H4V7h16v13z"/></svg>
                        <h3>時尚精品過夜包</h3>
                        <p>內含奢華旅行專屬保養套組</p>
                    </div>
                </div>
            </div>

        </div>
    </div>

    <div class="video-player-modal" id="videoPlayer">
        <div class="video-wrapper">
            <button class="close-player" onclick="closeMovie()">✕ 離開並返回系統</button>
            <video id="mainVideoPlayer" controls preload="auto" playsinline></video>
        </div>
    </div>

    <div class="toast-notification" id="toast">需求已發送</div>

    <script>
        // 1. 頁面導覽切換
        function switchPanel(panelId, element) {
            document.querySelectorAll('.content-panel').forEach(panel => {
                panel.classList.remove('active');
            });
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            document.getElementById(panelId).classList.add('active');
            element.classList.add('active');
        }

        // 2. 請勿打擾 (DND) 模式
        function toggleDND() {
            const btn = document.getElementById('dndToggle');
            btn.classList.toggle('active');
            if(btn.classList.contains('active')) {
                btn.innerText = "請勿打擾 ON";
                showToast("請勿打擾模式已開啟，客艙將不主動打擾您。");
            } else {
                btn.innerText = "請勿打擾 DND";
                showToast("請勿打擾模式已關閉。");
            }
        }

        // 3. 影片播放控制
        function playRealMovie(title, videoUrl) {
            const playerModal = document.getElementById('videoPlayer');
            const videoElement = document.getElementById('mainVideoPlayer');
            
            videoElement.src = videoUrl;
            playerModal.style.display = 'flex';
            
            var playPromise = videoElement.play();
            if (playPromise !== undefined) {
                playPromise.then(_ => {
                    showToast(`正在播放：《${title}》`);
                }).catch(error => {
                    videoElement.muted = true;
                    videoElement.play();
                    showToast("影片已載入，請點擊播放器音量鍵開啟聲音。");
                });
            }
        }
        
        function closeMovie() {
            const playerModal = document.getElementById('videoPlayer');
            const videoElement = document.getElementById('mainVideoPlayer');
            videoElement.pause();
            videoElement.src = ""; 
            playerModal.style.display = 'none';
        }

        // 4. 飛行地圖控制
        let mapTimer = null;
        let flightProgress = 0.3; 

        function initMovingMap() {
            if(mapTimer) clearInterval(mapTimer);
            
            const plane = document.getElementById('dynamicPlane');
            
            const P0 = {x: 120, y: 280};
            const P1 = {x: 380, y: 140};
            const P2 = {x: 640, y: 90};

            mapTimer = setInterval(() => {
                flightProgress += 0.003;
                if(flightProgress > 0.95) flightProgress = 0.1; 

                const t = flightProgress;
                
                const x = (1-t)*(1-t)*P0.x + 2*(1-t)*t*P1.x + t*t*P2.x;
                const y = (1-t)*(1-t)*P0.y + 2*(1-t)*t*P1.y + t*t*P2.y;

                const dx = 2*(1-t)*(P1.x - P0.x) + 2*t*(P2.x - P1.x);
                const dy = 2*(1-t)*(P1.y - P0.y) + 2*t*(P2.y - P1.y);
                
                const angle = Math.atan2(dy, dx) * 180 / Math.PI - 90;

                plane.style.left = (x - 17) + 'px';
                plane.style.top = (y - 17) + 'px';
                plane.style.transform = `rotate(${angle}deg)`;

                const currentDist = Math.round((1 - t) * 1780);
                document.getElementById('teleDist').innerText = currentDist + " km";
                document.getElementById('teleSpeed').innerText = Math.round(820 + Math.random()*25) + " km/h";
                
                let remMin = Math.round(currentDist / 14);
                let remH = Math.floor(remMin / 60);
                let remM = remMin % 60;
                document.getElementById('remTime').innerText = `${remH.toString().padStart(2,'0')}:${remM.toString().padStart(2,'0')}`;

            }, 100);
        }

        // 5. 空中點餐系統
        let cart = [];
        function addToCart(itemName) {
            cart.push(itemName);
            updateCartUI();
            showToast(`${itemName} 已加入您的現點餐單`);
        }
        function updateCartUI() {
            const cartList = document.getElementById('cartItemsList');
            if(cart.length === 0) {
                cartList.innerHTML = `<p style="color: var(--text-muted); font-size:13px; text-align:center; margin-top:20px;">尚未選取任何珍饈</p>`;
                return;
            }
            cartList.innerHTML = cart.map(item => `
                <div class="cart-row">
                    <span>${item}</span>
                    <span style="color:var(--eva-gold);">x 1</span>
                </div>
            `).join('');
        }
        function submitOrder() {
            if(cart.length === 0) {
                showToast("請先選擇主廚美饌再送出餐單。");
                return;
            }
            showToast("👨‍🍳 客艙廚房已收到您的點餐需求，將在準備好後為您送上。");
            cart = [];
            updateCartUI();
        }

        // 6. 數位客艙服務呼叫
        function requestService(serviceName) {
            showToast(`🔔 皇璽桂冠艙組員已收到您的【${serviceName}】服務通知。`);
        }

        // 7. 全域通知
        function showToast(message) {
            const toast = document.getElementById('toast');
            toast.innerText = message;
            toast.classList.add('show');
            setTimeout(() => {
                toast.classList.remove('show');
            }, 3500);
        }

        // 8. 即時時間更新
        function updateClock() {
            const now = new Date();
            let hours = now.getHours().toString().padStart(2, '0');
            let minutes = now.getMinutes().toString().padStart(2, '0');
            document.getElementById('digitalClock').innerText = `${hours}:${minutes}`;
        }
        setInterval(updateClock, 1000);
        updateClock();
    </script>
</body>
</html>
