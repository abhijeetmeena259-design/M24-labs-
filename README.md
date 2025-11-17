<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>M24 Video Player</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif; background: #0a0a0a; color: white; overflow-x: hidden; }
        .header { background: #1a1a1a; padding: 12px 15px; display: flex; gap: 10px; position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 8px rgba(0,0,0,0.5); }
        .search-box { flex: 1; padding: 12px 15px; background: #2a2a2a; border: none; color: white; border-radius: 25px; font-size: 15px; outline: none; }
        .search-box::placeholder { color: #888; }
        .btn { background: #2563eb; color: white; border: none; padding: 12px 18px; border-radius: 25px; cursor: pointer; font-size: 16px; font-weight: 500; transition: all 0.2s; }
        .btn:active { background: #1d4ed8; transform: scale(0.95); }
        .menu-btn { background: #2a2a2a; padding: 12px 15px; border-radius: 25px; font-size: 22px; border: none; color: white; cursor: pointer; }
        .menu-btn:active { background: #3a3a3a; transform: scale(0.95); }
        .sidebar { position: fixed; left: -280px; top: 0; width: 280px; height: 100%; background: #151515; transition: 0.3s; z-index: 200; overflow-y: auto; box-shadow: 4px 0 12px rgba(0,0,0,0.5); }
        .sidebar.open { left: 0; }
        .overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.8); z-index: 150; }
        .overlay.show { display: block; }
        .sidebar-header { padding: 25px 20px; border-bottom: 1px solid #2a2a2a; font-size: 24px; font-weight: bold; color: #3b82f6; display: flex; align-items: center; gap: 12px; }
        .logo-icon { width: 32px; height: 32px; background: linear-gradient(135deg, #3b82f6, #8b5cf6); border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 18px; }
        .nav-item { padding: 16px 20px; border-bottom: 1px solid #1a1a1a; cursor: pointer; display: flex; align-items: center; gap: 15px; font-size: 16px; transition: all 0.2s; }
        .nav-item:active { background: #2563eb; }
        .nav-icon { font-size: 22px; width: 28px; text-align: center; }
        .content { padding: 15px; padding-bottom: 80px; }
        .video-grid { display: grid; grid-template-columns: 1fr; gap: 18px; }
        @media (min-width: 640px) { .video-grid { grid-template-columns: repeat(2, 1fr); } }
        @media (min-width: 1024px) { .video-grid { grid-template-columns: repeat(3, 1fr); } }
        .video-card { background: #1a1a1a; border-radius: 12px; overflow: hidden; cursor: pointer; transition: all 0.2s; }
        .video-card:active { transform: scale(0.98); }
        .video-thumb-container { position: relative; width: 100%; padding-bottom: 56.25%; background: #000; }
        .video-thumb { position: absolute; top: 0; left: 0; width: 100%; height: 100%; object-fit: cover; }
        .video-duration { position: absolute; bottom: 8px; right: 8px; background: rgba(0,0,0,0.85); padding: 4px 8px; border-radius: 4px; font-size: 12px; font-weight: 600; }
        .video-info { padding: 14px; }
        .video-title { font-weight: 600; margin-bottom: 8px; font-size: 15px; line-height: 1.4; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
        .video-meta { font-size: 13px; color: #999; display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
        .page-title { font-size: 26px; font-weight: 700; margin-bottom: 20px; background: linear-gradient(135deg, #3b82f6, #8b5cf6); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        
        /* Video Player Modal */
        .player-modal { position: fixed; inset: 0; background: #000; z-index: 300; display: none; flex-direction: column; }
        .player-modal.active { display: flex; }
        .player-header { background: #1a1a1a; padding: 15px; display: flex; justify-content: space-between; align-items: center; }
        .player-close { background: #2a2a2a; border: none; color: white; padding: 10px 15px; border-radius: 8px; font-size: 16px; cursor: pointer; }
        .player-close:active { background: #3a3a3a; }
        .video-container { position: relative; width: 100%; background: #000; }
        .video-player { width: 100%; display: block; max-height: 70vh; }
        .player-info { background: #0a0a0a; padding: 20px; overflow-y: auto; flex: 1; }
        .player-title { font-size: 20px; font-weight: 700; margin-bottom: 15px; line-height: 1.3; }
        .channel-info { display: flex; align-items: center; gap: 12px; margin: 15px 0; padding: 15px; background: #1a1a1a; border-radius: 12px; }
        .channel-avatar { width: 48px; height: 48px; border-radius: 50%; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); display: flex; align-items: center; justify-content: center; font-weight: bold; font-size: 20px; border: 2px solid rgba(255,255,255,0.2); }
        .channel-details { flex: 1; }
        .channel-name { font-weight: 600; font-size: 16px; }
        .channel-subs { font-size: 13px; color: #999; margin-top: 3px; }
        .subscribe-btn { background: #ef4444; color: white; border: none; padding: 10px 20px; border-radius: 20px; cursor: pointer; font-weight: 600; font-size: 14px; }
        .subscribe-btn:active { transform: scale(0.95); }
        .subscribe-btn.subscribed { background: #666; }
        .stats { display: flex; gap: 20px; margin: 20px 0; padding: 15px; background: #1a1a1a; border-radius: 12px; flex-wrap: wrap; }
        .stat-item { display: flex; align-items: center; gap: 8px; font-size: 15px; padding: 8px 15px; background: #2a2a2a; border-radius: 8px; }
        .stat-icon { font-size: 20px; }
        .description { font-size: 14px; line-height: 1.6; color: #ccc; padding: 15px; background: #1a1a1a; border-radius: 12px; }
        .action-buttons { display: flex; gap: 10px; margin: 15px 0; flex-wrap: wrap; }
        .action-btn { background: #2a2a2a; border: none; color: white; padding: 12px 18px; border-radius: 8px; cursor: pointer; display: flex; align-items: center; gap: 8px; font-size: 14px; }
        .action-btn:active { background: #3a3a3a; }
        .action-btn.primary { background: #3b82f6; }
        .related-videos { margin-top: 25px; }
        .related-title { font-size: 18px; font-weight: 600; margin-bottom: 15px; }
        .related-card { display: flex; gap: 12px; padding: 12px; background: #1a1a1a; border-radius: 8px; margin-bottom: 10px; cursor: pointer; }
        .related-card:active { background: #2a2a2a; }
        .related-thumb { width: 120px; height: 68px; border-radius: 6px; object-fit: cover; flex-shrink: 0; }
        .related-info { flex: 1; min-width: 0; }
        .related-title-text { font-size: 14px; font-weight: 600; margin-bottom: 5px; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
        .related-meta { font-size: 12px; color: #999; }
    </style>
</head>
<body>
    <div class="overlay" id="overlay" onclick="closeSidebar()"></div>
    
    <div class="sidebar" id="sidebar">
        <div class="sidebar-header">
            <div class="logo-icon">M</div>
            M24
        </div>
        <div class="nav-item" onclick="changePage('home')">
            <span class="nav-icon">🏠</span>
            <span>Home</span>
        </div>
        <div class="nav-item" onclick="changePage('trending')">
            <span class="nav-icon">📈</span>
            <span>Trending</span>
        </div>
        <div class="nav-item" onclick="changePage('music')">
            <span class="nav-icon">🎵</span>
            <span>Music</span>
        </div>
        <div class="nav-item" onclick="changePage('education')">
            <span class="nav-icon">📚</span>
            <span>Education</span>
        </div>
        <div class="nav-item" onclick="changePage('tech')">
            <span class="nav-icon">💻</span>
            <span>Technology</span>
        </div>
    </div>

    <div class="header">
        <button class="menu-btn" onclick="toggleSidebar()">☰</button>
        <input type="text" class="search-box" id="searchInput" placeholder="Search videos..." onkeypress="if(event.key==='Enter')searchVideos()">
        <button class="btn" onclick="searchVideos()">🔍</button>
    </div>

    <div class="content" id="content"></div>

    <div class="player-modal" id="playerModal">
        <div class="player-header">
            <div style="font-weight: 600;">▶️ Now Playing</div>
            <button class="player-close" onclick="closePlayer()">✕ Close</button>
        </div>
        <div class="video-container">
            <video id="videoPlayer" class="video-player" controls autoplay>
                <source id="videoSource" src="" type="video/mp4">
                Your browser does not support video playback.
            </video>
        </div>
        <div class="player-info" id="playerInfo"></div>
    </div>

    <script>
        let currentPage = 'home';
        let subscriptions = JSON.parse(localStorage.getItem('m24_subs') || '[]');

        // Real working video URLs (Creative Commons / Public Domain)
        const videos = [
            {
                id: 1,
                title: 'Beautiful Nature Scenes - Relaxing 4K Video',
                channel: 'Nature Explorer',
                views: '2.5M',
                likes: '85K',
                duration: '2:15',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4',
                thumb: 'https://picsum.photos/seed/nature1/640/360',
                desc: 'Enjoy stunning nature scenes in beautiful 4K quality. Perfect for relaxation and meditation.',
                category: 'trending'
            },
            {
                id: 2,
                title: 'Learn Web Development - Complete Course',
                channel: 'Code Academy',
                views: '1.8M',
                likes: '72K',
                duration: '1:30',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ElephantsDream.mp4',
                thumb: 'https://picsum.photos/seed/code1/640/360',
                desc: 'Complete web development course for beginners. Learn HTML, CSS, and JavaScript from scratch.',
                category: 'education'
            },
            {
                id: 3,
                title: 'Top 10 Tech Gadgets 2025',
                channel: 'Tech Review',
                views: '3.2M',
                likes: '95K',
                duration: '3:45',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ForBiggerBlazes.mp4',
                thumb: 'https://picsum.photos/seed/tech1/640/360',
                desc: 'The best technology and gadgets you need to see in 2025. Detailed reviews and comparisons.',
                category: 'tech'
            },
            {
                id: 4,
                title: 'Peaceful Piano Music - Study & Relax',
                channel: 'Music World',
                views: '5.7M',
                likes: '125K',
                duration: '2:00',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ForBiggerEscapes.mp4',
                thumb: 'https://picsum.photos/seed/music1/640/360',
                desc: 'Beautiful piano music perfect for studying, working, or relaxing. Peaceful and calming melodies.',
                category: 'music'
            },
            {
                id: 5,
                title: 'Amazing Wildlife Documentary',
                channel: 'Wildlife TV',
                views: '4.1M',
                likes: '110K',
                duration: '1:45',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ForBiggerFun.mp4',
                thumb: 'https://picsum.photos/seed/wild1/640/360',
                desc: 'Explore the amazing world of wildlife with this stunning documentary featuring rare animals.',
                category: 'trending'
            },
            {
                id: 6,
                title: 'JavaScript Tutorial for Beginners',
                channel: 'Programming Hub',
                views: '2.9M',
                likes: '88K',
                duration: '2:30',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ForBiggerJoyrides.mp4',
                thumb: 'https://picsum.photos/seed/js1/640/360',
                desc: 'Learn JavaScript programming from scratch. Complete tutorial with examples and projects.',
                category: 'education'
            },
            {
                id: 7,
                title: 'AI & Machine Learning Explained',
                channel: 'Tech Insider',
                views: '3.8M',
                likes: '102K',
                duration: '1:55',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ForBiggerMeltdowns.mp4',
                thumb: 'https://picsum.photos/seed/ai1/640/360',
                desc: 'Understanding Artificial Intelligence and Machine Learning in simple terms with real examples.',
                category: 'tech'
            },
            {
                id: 8,
                title: 'Best Lo-Fi Beats to Study/Chill',
                channel: 'Chill Beats',
                views: '6.5M',
                likes: '145K',
                duration: '2:20',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/Sintel.mp4',
                thumb: 'https://picsum.photos/seed/lofi1/640/360',
                desc: 'Relaxing lo-fi hip hop beats perfect for studying, working, or just chilling out.',
                category: 'music'
            },
            {
                id: 9,
                title: 'Space Exploration Documentary',
                channel: 'Space Channel',
                views: '7.2M',
                likes: '165K',
                duration: '3:10',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/SubaruOutbackOnStreetAndDirt.mp4',
                thumb: 'https://picsum.photos/seed/space1/640/360',
                desc: 'Journey through space and discover the wonders of our universe in this amazing documentary.',
                category: 'education'
            },
            {
                id: 10,
                title: 'Smartphone Photography Tips',
                channel: 'Photo Pro',
                views: '1.9M',
                likes: '67K',
                duration: '1:40',
                url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/TearsOfSteel.mp4',
                thumb: 'https://picsum.photos/seed/photo1/640/360',
                desc: 'Master smartphone photography with these professional tips and tricks. Take stunning photos!',
                category: 'tech'
            }
        ];

        function toggleSidebar() {
            document.getElementById('sidebar').classList.toggle('open');
            document.getElementById('overlay').classList.toggle('show');
        }

        function closeSidebar() {
            document.getElementById('sidebar').classList.remove('open');
            document.getElementById('overlay').classList.remove('show');
        }

        function changePage(page) {
            currentPage = page;
            closeSidebar();
            renderPage();
        }

        function renderPage() {
            const content = document.getElementById('content');
            let filteredVideos = videos;
            
            let pageTitle = '🏠 Home Feed';
            if(currentPage === 'trending') {
                pageTitle = '📈 Trending Now';
                filteredVideos = videos.filter(v => v.category === 'trending');
            } else if(currentPage === 'music') {
                pageTitle = '🎵 Music Videos';
                filteredVideos = videos.filter(v => v.category === 'music');
            } else if(currentPage === 'education') {
                pageTitle = '📚 Educational Videos';
                filteredVideos = videos.filter(v => v.category === 'education');
            } else if(currentPage === 'tech') {
                pageTitle = '💻 Technology';
                filteredVideos = videos.filter(v => v.category === 'tech');
            }
            
            if(filteredVideos.length === 0) filteredVideos = videos;
            
            content.innerHTML = `
                <div class="page-title">${pageTitle}</div>
                <div class="video-grid">${filteredVideos.map(v => createVideoCard(v)).join('')}</div>
            `;
        }

        function createVideoCard(v) {
            return `
                <div class="video-card" onclick="playVideo(${v.id})">
                    <div class="video-thumb-container">
                        <img src="${v.thumb}" class="video-thumb" alt="${v.title}">
                        <div class="video-duration">${v.duration}</div>
                    </div>
                    <div class="video-info">
                        <div class="video-title">${v.title}</div>
                        <div class="video-meta">
                            <span>${v.channel}</span>
                            <span>•</span>
                            <span>${v.views} views</span>
                        </div>
                    </div>
                </div>
            `;
        }

        function playVideo(id) {
            const video = videos.find(v => v.id === id);
            if(!video) return;
            
            const modal = document.getElementById('playerModal');
            const player = document.getElementById('videoPlayer');
            const source = document.getElementById('videoSource');
            const info = document.getElementById('playerInfo');
            
            source.src = video.url;
            player.load();
            
            const isSubscribed = subscriptions.includes(video.channel);
            const relatedVideos = videos.filter(v => v.id !== id).slice(0, 4);
            
            info.innerHTML = `
                <div class="player-title">${video.title}</div>
                
                <div class="channel-info">
                    <div class="channel-avatar">${video.channel[0]}</div>
                    <div class="channel-details">
                        <div class="channel-name">${video.channel}</div>
                        <div class="channel-subs">1.2M subscribers</div>
                    </div>
                    <button class="subscribe-btn ${isSubscribed ? 'subscribed' : ''}" onclick="toggleSubscribe('${video.channel}', event)">
                        ${isSubscribed ? '✓ Subscribed' : 'Subscribe'}
                    </button>
                </div>
                
                <div class="stats">
                    <div class="stat-item">
                        <span class="stat-icon">👁️</span>
                        <span>${video.views} views</span>
                    </div>
                    <div class="stat-item">
                        <span class="stat-icon">👍</span>
                        <span>${video.likes}</span>
                    </div>
                    <div class="stat-item">
                        <span class="stat-icon">📅</span>
                        <span>2 days ago</span>
                    </div>
                </div>
                
                <div class="action-buttons">
                    <button class="action-btn primary">
                        <span>👍</span>
                        <span>Like</span>
                    </button>
                    <button class="action-btn">
                        <span>💬</span>
                        <span>Comment</span>
                    </button>
                    <button class="action-btn">
                        <span>📤</span>
                        <span>Share</span>
                    </button>
                    <button class="action-btn">
                        <span>📥</span>
                        <span>Download</span>
                    </button>
                </div>
                
                <div class="description">
                    ${video.desc}
                </div>
                
                <div class="related-videos">
                    <div class="related-title">📺 Related Videos</div>
                    ${relatedVideos.map(rv => `
                        <div class="related-card" onclick="playVideo(${rv.id})">
                            <img src="${rv.thumb}" class="related-thumb" alt="${rv.title}">
                            <div class="related-info">
                                <div class="related-title-text">${rv.title}</div>
                                <div class="related-meta">${rv.channel} • ${rv.views} views</div>
                            </div>
                        </div>
                    `).join('')}
                </div>
            `;
            
            modal.classList.add('active');
        }

        function closePlayer() {
            const modal = document.getElementById('playerModal');
            const player = document.getElementById('videoPlayer');
            player.pause();
            modal.classList.remove('active');
        }

        function toggleSubscribe(channel, event) {
            event.stopPropagation();
            const idx = subscriptions.indexOf(channel);
            if(idx > -1) {
                subscriptions.splice(idx, 1);
            } else {
                subscriptions.push(channel);
            }
            localStorage.setItem('m24_subs', JSON.stringify(subscriptions));
            
            const btn = event.target.closest('.subscribe-btn');
            if(subscriptions.includes(channel)) {
                btn.classList.add('subscribed');
                btn.textContent = '✓ Subscribed';
            } else {
                btn.classList.remove('subscribed');
                btn.textContent = 'Subscribe';
            }
        }

        function searchVideos() {
            const query = document.getElementById('searchInput').value.toLowerCase();
            if(!query) {
                renderPage();
                return;
            }
            
            const results = videos.filter(v => 
                v.title.toLowerCase().includes(query) || 
                v.channel.toLowerCase().includes(query) ||
                v.desc.toLowerCase().includes(query)
            );
            
            const content = document.getElementById('content');
            content.innerHTML = `
                <div class="page-title">🔍 Search Results for "${query}"</div>
                ${results.length > 0 ? 
                    `<div class="video-grid">${results.map(v => createVideoCard(v)).join('')}</div>` :
                    '<div style="text-align:center; padding:60px 20px; color:#666;"><div style="font-size:64px; margin-bottom:15px;">😕</div><div style="font-size:18px;">No videos found</div><p style="color:#888; margin-top:10px;">Try different keywords</p></div>'
                }
            `;
        }

        // Initialize
        renderPage();
    </script>
</body>
</html>
