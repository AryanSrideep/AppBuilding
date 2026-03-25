<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CBSE Pro: University Edition</title>
    <style>
        /* Modern UI Styling */
        :root { --primary: #4a90e2; --bg: #f4f7f6; --white: #ffffff; --text: #333; }
        body { font-family: 'Segoe UI', sans-serif; background: var(--bg); margin: 0; padding-bottom: 80px; color: var(--text); }
        .brand-header { background: var(--white); padding: 15px; display: flex; align-items: center; justify-content: center; gap: 10px; border-bottom: 1px solid #ddd; }
        .logo-box { width: 40px; height: 40px; border: 2px dashed #ccc; border-radius: 8px; }
        header { background: linear-gradient(135deg, var(--primary), #2c3e50); color: white; padding: 30px 20px; text-align: center; border-radius: 0 0 25px 25px; }
        .container { padding: 20px; max-width: 600px; margin: 0 auto; }
        /* Dynamic Card Styling */
        .card { background: var(--white); padding: 20px; border-radius: 15px; margin-bottom: 15px; box-shadow: 0 4px 10px rgba(0,0,0,0.05); cursor: pointer; transition: 0.2s; }
        .card:hover { transform: translateY(-3px); box-shadow: 0 6px 15px rgba(0,0,0,0.1); }
        /* Navigation Bar */
        .bottom-nav { position: fixed; bottom: 0; width: 100%; background: var(--white); display: flex; justify-content: space-around; padding: 15px 0; box-shadow: 0 -2px 10px rgba(0,0,0,0.1); }
        .nav-btn { border: none; background: none; color: #888; cursor: pointer; font-size: 12px; font-weight: bold; }
        .nav-btn.active { color: var(--primary); }
        .hidden { display: none; }
        .btn-back { background: rgba(255,255,255,0.2); color: white; border: none; padding: 5px 15px; border-radius: 5px; cursor: pointer; margin-bottom: 10px; }
    </style>
</head>
<body>
    <div class="brand-header">
        <div class="logo-box"></div>
        <h2 style="margin:0; font-size: 18px;">CBSE Master Pro</h2>
    </div>
    <header>
        <img src="StudyApp.png" class="logo-box">
        <button id="backBtn" class="btn-back hidden" onclick="router.goBack()">← Back</button>
        <h1 id="viewTitle">Dashboard</h1>
        <p id="viewSubtext">Welcome back, Student</p>
    </header>
    <div class="container" id="app-viewport">
        </div>
    <nav class="bottom-nav">
        <button class="nav-btn active" onclick="router.navigate('home')">🏠<br>Home</button>
        <button class="nav-btn" onclick="router.navigate('materials')">📚<br>Notes</button>
        <button class="nav-btn" onclick="router.navigate('score')">🏆<br>Score</button>
        <button class="nav-btn" onclick="router.navigate('support')">⚙️<br>More</button>
    </nav>
    <script>
        /** * 1. THE DATA MODEL
         * In a real app, this would come from a database (Firebase/JSON).
         */
        const studyData = {
            subjects: [
                { id: 'sci', title: 'Science', icon: '🧪', chapters: ['Chemical Reactions', 'Life Processes', 'Light'] },
                { id: 'mat', title: 'Mathematics', icon: '📐', chapters: ['Real Numbers', 'Polynomials', 'Trigonometry'] },
                { id: 'sst', title: 'Social Science', icon: '🌍', chapters: ['Nationalism in India', 'Resources'] }
            ],
            materials: [
                { title: 'NCERT Solutions', type: 'PDF', link: '#' },
                { title: 'Previous Year Papers', type: 'Link', link: '#' }
            ]
        };
        /**
         * 2. THE ROUTER & ENGINE
         * This handles page switching and rendering.
         */
        const router = {
            currentPage: 'home',
            navigate(page, params = null) {
                this.currentPage = page;
                this.render(page, params);
                // Update Back Button visibility
                const backBtn = document.getElementById('backBtn');
                page === 'home' ? backBtn.classList.add('hidden') : backBtn.classList.remove('hidden');
            },
            goBack() {
                this.navigate('home');
            },
            render(page, params) {
                const viewport = document.getElementById('app-viewport');
                const title = document.getElementById('viewTitle');
                viewport.innerHTML = ''; // Clear current view
                if (page === 'home') {
                    title.innerText = "Dashboard";
                    studyData.subjects.forEach(sub => {
                        viewport.innerHTML += `
                            <div class="card" onclick="router.navigate('chapters', '${sub.id}')">
                                <h3>${sub.icon} ${sub.name || sub.title}</h3>
                                <p>Click to view chapters</p>
                            </div>`;
                    });
                } 
                else if (page === 'chapters') {
                    const subject = studyData.subjects.find(s => s.id === params);
                    title.innerText = subject.title;
                    subject.chapters.forEach(ch => {
                        viewport.innerHTML += `
                            <div class="card">
                                <h4>${ch}</h4>
                                <div style="font-size: 12px; color: var(--primary);">View Notes | Take Quiz</div>
                            </div>`;
                    });
                }
                else if (page === 'materials') {
                    title.innerText = "Study Materials";
                    studyData.materials.forEach(m => {
                        viewport.innerHTML += `
                            <div class="card" style="display:flex; justify-content:space-between; align-items:center;">
                                <div><strong>${m.title}</strong></div>
                                <button onclick="window.open('${m.link}')" style="padding:5px 10px;">${m.type}</button>
                            </div>`;
                    });
                }
                else if (page === 'score') {
                    title.innerText = "Performance";
                    viewport.innerHTML = `
                        <div class="card" style="text-align:center;">
                            <h1 style="font-size: 50px; color: #27ae60; margin:0;">88%</h1>
                            <p>Great job! You've completed 12 topics this week.</p>
                        </div>`;
                }
                else if (page === 'support') {
                    title.innerText = "Settings & Help";
                    viewport.innerHTML = `
                        <div class="card">
                            <h3>Feedback</h3>
                            <textarea id="fbText" style="width:100%; height:80px;" placeholder="Message..."></textarea>
                            <button onclick="submitFeedback()" style="width:100%; margin-top:10px; background:var(--primary); color:white; border:none; padding:10px; border-radius:5px;">Send via Email</button>
                        </div>`;
                }
            }
        };
        // Initialize the app on Home page
        window.onload = () => router.navigate('home');
        // Feedback Logic
        function submitFeedback() {
            const msg = document.getElementById('fbText').value;
            if(!msg) return alert("Please type a message");
            window.location.href = `mailto:admin@studypro.com?subject=AppFeedback&body=${encodeURIComponent(msg)}`;
        }
    </script>
</body>
</html>
