# elizabethliu.github.io
Elizabeth's novel showcase
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Isabelle's 文學與繪本創作集</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500&family=Noto+Serif+TC:wght@400;700&display=swap" rel="stylesheet">
    
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <style>
        /* --- 視覺美學變數定義 --- */
        :root {
            --bg-color: #F9F6F1;       /* 暖米色背景，實體書卷質感 */
            --text-color: #3E3E3E;     /* 炭灰色文字，比純黑更溫柔 */
            --accent-color: #D4A373;   /* 陶土色，用於亮點與點綴 */
            --border-color: #E5E1DA;   /* 微弱的分割線顏色 */
            --card-bg: #FFFFFF;        /* 純白作品卡片背景 */
            
            /* 字體級別定義 (級別 1, 2, 3) */
            --font-size-1: 16px;
            --font-size-2: 18px;
            --font-size-3: 21px;
            
            /* 預設字體大小 */
            --current-font-size: var(--font-size-2);
        }

        /* --- 基礎排版 --- */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: 'Noto Sans TC', sans-serif;
            line-height: 1.8;
            transition: background-color 0.3s, color 0.3s;
        }

        h1, h2, h3, .serif {
            font-family: 'Noto Serif TC', serif;
            font-weight: 700;
        }

        a {
            color: var(--text-color);
            text-decoration: none;
            transition: color 0.2s;
        }

        a:hover {
            color: var(--accent-color);
        }

        /* --- 頂部工具列 (字體縮放、導覽) --- */
        .top-bar {
            position: sticky;
            top: 0;
            background-color: rgba(249, 246, 241, 0.95);
            border-bottom: 1px solid var(--border-color);
            padding: 15px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 100;
            backdrop-filter: blur(5px);
        }

        .site-title {
            font-size: 20px;
            letter-spacing: 1px;
        }

        .nav-links a {
            margin-left: 25px;
            font-size: 15px;
        }

        .accessibility-controls {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .font-btn {
            background: none;
            border: 1px solid var(--border-color);
            padding: 4px 10px;
            cursor: pointer;
            font-family: 'Noto Serif TC', serif;
            font-size: 14px;
            border-radius: 4px;
            transition: all 0.2s;
        }

        .font-btn.active, .font-btn:hover {
            background-color: var(--accent-color);
            color: white;
            border-color: var(--accent-color);
        }

        /* --- 網頁主容器 --- */
        .container {
            max-width: 900px;
            margin: 60px auto;
            padding: 0 20px;
        }

        /* --- 自我介紹區塊 --- */
        .profile-section {
            text-align: center;
            margin-bottom: 80px;
            padding-bottom: 60px;
            border-bottom: 1px solid var(--border-color);
        }

        .profile-avatar {
            width: 110px;
            height: 110px;
            border-radius: 50%;
            background-color: var(--border-color);
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            color: #fff;
            background: linear-gradient(135deg, #d4a373, #faedcd);
        }

        .profile-name {
            font-size: 28px;
            margin-bottom: 15px;
            letter-spacing: 1px;
        }

        .profile-bio {
            font-size: 16px;
            color: #666;
            max-width: 600px;
            margin: 0 auto;
            white-space: pre-line;
        }

        /* --- 作品清單區塊 --- */
        .section-title {
            font-size: 22px;
            margin-bottom: 30px;
            letter-spacing: 1px;
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 0;
            width: 100%;
            height: 2px;
            background-color: var(--accent-color);
        }

        /* 目錄簡易切換（Filter 標籤） */
        .portfolio-tabs {
            display: flex;
            gap: 15px;
            margin-bottom: 35px;
        }

        .tab-btn {
            background: none;
            border: none;
            font-size: 16px;
            font-family: 'Noto Sans TC', sans-serif;
            cursor: pointer;
            padding: 5px 10px;
            color: #888;
            transition: color 0.2s;
        }

        .tab-btn.active, .tab-btn:hover {
            color: var(--text-color);
            font-weight: 500;
        }

        /* 作品網格 */
        .works-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 30px;
            margin-bottom: 80px;
        }

        .work-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.02);
            transition: transform 0.3s, box-shadow 0.3s;
            display: flex;
            flex-direction: column;
        }

        .work-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
        }

        .work-cover {
            height: 180px;
            background-color: #eae6df;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            color: #b5af9f;
        }

        .work-info {
            padding: 20px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .work-tag {
            font-size: 12px;
            color: var(--accent-color);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 5px;
            font-weight: 500;
        }

        .work-card-title {
            font-size: 18px;
            margin-bottom: 10px;
        }

        .work-desc {
            font-size: 14px;
            color: #777;
            margin-bottom: 15px;
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        /* --- 互動留言板區塊 --- */
        .comment-section {
            border-top: 1px solid var(--border-color);
            padding-top: 60px;
        }

        .comment-placeholder {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 40px;
            text-align: center;
            color: #888;
        }

        /* --- 頁尾 --- */
        footer {
            text-align: center;
            padding: 40px 0;
            font-size: 13px;
            color: #999;
            border-top: 1px solid var(--border-color);
            background-color: var(--card-bg);
        }

        /* 動態讀者字體縮放類別 */
        .reader-content {
            font-size: var(--current-font-size);
        }

        /* 響應式手機排版最佳化 */
        @media (max-width: 600px) {
            .top-bar { padding: 15px 20px; flex-direction: column; gap: 15px; }
            .nav-links { display: flex; gap: 15px; }
            .nav-links a { margin-left: 0; }
            .container { margin: 30px auto; }
        }
    </style>
</head>
<body>

    <header class="top-bar">
        <div class="site-title serif"><a href="#">Isabelle's Space</a></div>
        <nav class="nav-links">
            <a href="#about">about me</a>
            <a href="#works">works showcase</a>
            <a href="#comments">comments</a>
        </nav>
        <div class="accessibility-controls">
            <span style="font-size: 13px; color:#777;"><i class="fa-solid fa-text-height"></i> 字級：</span>
            <button class="font-btn" onclick="changeFontSize(1, this)">小</button>
            <button class="font-btn active" onclick="changeFontSize(2, this)">中</button>
            <button class="font-btn" onclick="changeFontSize(3, this)">大</button>
        </div>
    </header>

    <main class="container">

        <section id="about" class="profile-section">
            <div class="profile-avatar">
                <i class="fa-solid fa-feather-pointed"></i>
            </div>
            <h2 class="profile-name">Isabelle Liu</h2>
            <p class="profile-bio">
                I enjoy reading and writing in Mandarin, and sometimes I draw.

              Here are my written novels and picture book creations.

              Welcome to my digital creative greenhouse. Click the table of contents below to browse different works.
            </p>
        </section>

        <section id="works">
            <h2 class="section-title">作品展列</h2>
            
            <div class="portfolio-tabs">
                <button class="tab-btn active" onclick="filterSelection('all', this)">全部作品</button>
                <button class="tab-btn" onclick="filterSelection('novel', this)">文字小說</button>
                <button class="tab-btn" onclick="filterSelection('picturebook', this)">繪本創作</button>
            </div>

            <div class="works-grid reader-content" id="worksGrid">
                
                <div class="work-card filter-item novel">
                    <div class="work-cover"><i class="fa-solid fa-book"></i></div>
                    <div class="work-info">
                        <div>
                            <div class="work-tag">Novel / 小說</div>
                            <h3 class="work-card-title serif">白夜的鐘聲</h3>
                            <p class="work-desc">這是一篇關於時間暫停與回憶洗滌的短篇純文字小說範例...</p>
                        </div>
                        <a href="#" class="serif" style="font-weight:500; color:var(--accent-color);">閱讀全文 <i class="fa-solid fa-arrow-right-long"></i></a>
                    </div>
                </div>

                <div class="work-card filter-item picturebook">
                    <div class="work-cover" style="background-color: #faedcd; color: #d4a373;"><i class="fa-solid fa-palette"></i></div>
                    <div class="work-info">
                        <div>
                            <div class="work-tag">Picture Book / 繪本</div>
                            <h3 class="work-card-title serif">星空下的森林旅行</h3>
                            <p class="work-desc">全彩手繪繪本，記錄一隻小狐狸尋找失落星光的奇幻冒險故事PDF...</p>
                        </div>
                        <a href="#" class="serif" style="font-weight:500; color:var(--accent-color);">翻閱繪本 (PDF) <i class="fa-solid fa-arrow-right-long"></i></a>
                    </div>
                </div>

            </div>
        </section>

        <section id="comments" class="comment-section">
            <h2 class="section-title">讀者留言</h2>
            <div class="comment-placeholder">
                <i class="fa-regular fa-comments" style="font-size: 36px; margin-bottom: 15px; color: var(--accent-color);"></i>
                <p>【留言板整合預留區】</p>
                <p style="font-size: 14px; margin-top: 5px;">稍後整合 Giscus 系統後，讀者的 GitHub Discussions 留言將在此處完美呈現。</p>
            </div>
        </section>

    </main>

    <footer>
        <p>&copy; 2026 Isabelle Liu. Built with GitHub Pages.</p>
    </footer>

    <script>
        // 1. 讀者字體大小調整功能
        function changeFontSize(level, buttonElement) {
            const root = document.documentElement;
            
            // 清除所有字體按鈕的 active 狀態
            document.querySelectorAll('.font-btn').forEach(btn => btn.classList.remove('active'));
            // 為當前點擊的按鈕加上 active
            buttonElement.classList.add('active');

            // 根據選取級別動態調整 CSS 變數值
            if (level === 1) {
                root.style.setProperty('--current-font-size', 'var(--font-size-1)');
            } else if (level === 2) {
                root.style.setProperty('--current-font-size', 'var(--font-size-2)');
            } else if (level === 3) {
                root.style.setProperty('--current-font-size', 'var(--font-size-3)');
            }
        }

        // 2. 目錄分類切換 (Filter) 功能
        function filterSelection(category, buttonElement) {
            // 變更標籤按鈕 active 樣式
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            buttonElement.classList.add('active');

            const items = document.getElementsByClassName('filter-item');
            
            for (let i = 0; i < items.length; i++) {
                if (category === 'all') {
                    items[i].style.display = 'flex'; // 顯示全部
                } else {
                    if (items[i].classList.contains(category)) {
                        items[i].style.display = 'flex'; // 符合分類則顯示
                    } else {
                        items[i].style.display = 'none'; // 不符合則隱藏
                    }
                }
            }
        }
    </script>
</body>
</html>
