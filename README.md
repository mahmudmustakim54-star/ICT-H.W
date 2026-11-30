
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mustakim Mahmud Tusar | Official Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #060913;
            --card-bg: rgba(17, 25, 40, 0.8);
            --accent-cyan: #00f2fe;
            --accent-blue: #4facfe;
            --accent-purple: #a855f7;
            --fb-blue: #1877f2;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-dark);
            background-image: 
                radial-gradient(at 0% 0%, rgba(79, 172, 254, 0.16) 0px, transparent 50%),
                radial-gradient(at 100% 100%, rgba(168, 85, 247, 0.16) 0px, transparent 50%);
            color: var(--text-main);
            line-height: 1.7;
            overflow-x: hidden;
        }

        /* Floating Navbar */
        nav {
            position: fixed;
            top: 18px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(15, 23, 42, 0.88);
            backdrop-filter: blur(12px);
            padding: 10px 22px;
            border-radius: 50px;
            border: 1px solid rgba(255, 255, 255, 0.12);
            z-index: 1000;
            display: flex;
            gap: 16px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            max-width: 95vw;
            overflow-x: auto;
        }

        nav a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.84rem;
            font-weight: 500;
            white-space: nowrap;
            transition: 0.3s;
        }

        nav a:hover {
            color: var(--accent-cyan);
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 105px 20px 50px;
        }

        .avatar-ring {
            position: relative;
            width: 185px;
            height: 185px;
            border-radius: 50%;
            padding: 5px;
            background: linear-gradient(45deg, var(--accent-cyan), var(--accent-purple), var(--accent-blue));
            box-shadow: 0 0 35px rgba(0, 242, 254, 0.4);
            margin-bottom: 24px;
            animation: float 4s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        .avatar-ring img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: top;
            border-radius: 50%;
            border: 4px solid var(--bg-dark);
        }

        .badge {
            background: rgba(0, 242, 254, 0.1);
            color: var(--accent-cyan);
            border: 1px solid rgba(0, 242, 254, 0.3);
            padding: 5px 16px;
            border-radius: 20px;
            font-size: 0.8rem;
            letter-spacing: 1px;
            margin-bottom: 14px;
            text-transform: uppercase;
        }

        .hero h1 {
            font-size: clamp(2rem, 5vw, 3.4rem);
            font-weight: 700;
            background: linear-gradient(to right, #ffffff, #38bdf8, #c084fc);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }

        .hero p {
            max-width: 650px;
            color: var(--text-muted);
            font-size: 1.02rem;
            margin-bottom: 28px;
        }

        .btn-group {
            display: flex;
            gap: 14px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .btn-fb {
            background: linear-gradient(135deg, #1877f2, #38bdf8);
            color: #ffffff;
            padding: 12px 28px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: 0.3s;
            box-shadow: 0 5px 20px rgba(24, 119, 242, 0.4);
        }

        .btn-fb:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(24, 119, 242, 0.6);
        }

        .btn-outline {
            border: 1px solid rgba(255, 255, 255, 0.2);
            color: #fff;
            padding: 12px 26px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 500;
            transition: 0.3s;
            background: rgba(255, 255, 255, 0.03);
        }

        .btn-outline:hover {
            border-color: var(--accent-cyan);
            color: var(--accent-cyan);
        }

        /* Container & Sections */
        .container {
            max-width: 1020px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Quick Highlights Strip */
        .stats-bar {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 15px;
            margin-bottom: 40px;
        }

        .stat-item {
            background: var(--card-bg);
            border: 1px solid rgba(0, 242, 254, 0.18);
            border-radius: 16px;
            padding: 18px;
            text-align: center;
        }

        .stat-item h3 {
            font-size: 1.4rem;
            color: var(--accent-cyan);
            margin-bottom: 2px;
        }

        .stat-item span {
            font-size: 0.82rem;
            color: var(--text-muted);
        }

        .section-title {
            text-align: center;
            font-size: 1.95rem;
            margin: 50px 0 30px;
        }

        .section-title span {
            color: var(--accent-cyan);
        }

        /* About Split Card */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1.45fr;
            gap: 30px;
            background: var(--card-bg);
            backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 20px;
            padding: 28px;
            align-items: center;
        }

        .about-photo {
            width: 100%;
            height: 370px;
            border-radius: 15px;
            overflow: hidden;
            border: 2px solid rgba(0, 242, 254, 0.3);
        }

        .about-photo img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: top;
            transition: 0.5s;
        }

        .about-photo:hover img {
            transform: scale(1.05);
        }

        .about-text h3 {
            font-size: 1.55rem;
            margin-bottom: 12px;
            color: #fff;
        }

        .about-text p {
            color: var(--text-muted);
            margin-bottom: 14px;
            font-size: 0.95rem;
        }

        /* Info & Journey Cards */
        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 18px;
        }

        .info-box {
            background: var(--card-bg);
            border: 1px solid rgba(255, 255, 255, 0.08);
            padding: 20px;
            border-radius: 16px;
            transition: 0.3s;
        }

        .info-box:hover {
            transform: translateY(-4px);
            border-color: var(--accent-cyan);
            box-shadow: 0 10px 25px rgba(0, 242, 254, 0.12);
        }

        .info-box small {
            color: var(--accent-cyan);
            text-transform: uppercase;
            font-size: 0.72rem;
            letter-spacing: 1px;
            display: block;
            margin-bottom: 6px;
        }

        .info-box h4 {
            font-size: 1.05rem;
            font-weight: 600;
            margin-bottom: 4px;
        }

        .info-box p {
            color: var(--text-muted);
            font-size: 0.86rem;
        }

        /* Timeline Section */
        .timeline {
            border-left: 2px solid var(--accent-cyan);
            padding-left: 24px;
            margin: 0 auto;
            max-width: 760px;
        }

        .timeline-item {
            position: relative;
            background: var(--card-bg);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 14px;
            padding: 18px 22px;
            margin-bottom: 20px;
        }

        .timeline-item::before {
            content: '';
            position: absolute;
            left: -32px;
            top: 22px;
            width: 14px;
            height: 14px;
            border-radius: 50%;
            background: var(--accent-cyan);
            box-shadow: 0 0 12px var(--accent-cyan);
        }

        .timeline-item span {
            color: var(--accent-cyan);
            font-size: 0.8rem;
            font-weight: 600;
        }

        .timeline-item h4 {
            font-size: 1.1rem;
            margin: 4px 0;
        }

        .timeline-item p {
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        /* Feature Cards */
        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
            gap: 22px;
        }

        .feature-card {
            background: var(--card-bg);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 18px;
            padding: 24px;
            transition: 0.3s;
        }

        .feature-card:hover {
            border-color: var(--accent-purple);
            transform: translateY(-4px);
        }

        .feature-card h3 {
            color: #fff;
            font-size: 1.18rem;
            margin-bottom: 10px;
        }

        .feature-card p {
            color: var(--text-muted);
            font-size: 0.92rem;
            margin-bottom: 14px;
        }

        .tag-list {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .tag {
            background: rgba(56, 189, 248, 0.1);
            border: 1px solid rgba(56, 189, 248, 0.25);
            color: #e2e8f0;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
        }

        /* Skills & Interests */
        .skills-wrap {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 12px;
        }

        .skill-pill {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(0, 242, 254, 0.25);
            padding: 10px 20px;
            border-radius: 50px;
            font-size: 0.92rem;
            transition: 0.3s;
        }

        .skill-pill:hover {
            background: var(--accent-cyan);
            color: #060913;
            font-weight: 600;
            transform: scale(1.04);
        }

        /* Gallery Section */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 24px;
            margin-bottom: 50px;
        }

        .gallery-card {
            position: relative;
            border-radius: 18px;
            overflow: hidden;
            height: 380px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .gallery-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: top;
            transition: 0.5s;
        }

        .gallery-card:hover img {
            transform: scale(1.06);
        }

        .gallery-caption {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(6, 9, 19, 0.95));
            padding: 25px 20px 15px;
            font-size: 0.92rem;
            color: #fff;
        }

        /* Connect Card */
        .connect-card {
            background: linear-gradient(135deg, rgba(24, 119, 242, 0.15), rgba(168, 85, 247, 0.15));
            border: 1px solid rgba(56, 189, 248, 0.3);
            border-radius: 22px;
            padding: 36px 24px;
            text-align: center;
            margin-bottom: 40px;
        }

        .connect-card h2 {
            font-size: 1.7rem;
            margin-bottom: 10px;
        }

        .connect-card p {
            color: var(--text-muted);
            max-width: 550px;
            margin: 0 auto 22px;
            font-size: 0.95rem;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 36px 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.08);
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            .about-grid {
                grid-template-columns: 1fr;
            }
            .about-photo {
                height: 300px;
            }
            nav {
                padding: 8px 16px;
                gap: 12px;
            }
        }
    </style>
</head>
<body>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#lifestyle">Lifestyle</a>
        <a href="#gallery">Photos</a>
        <a href="#connect">Facebook</a>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="avatar-ring">
            <img src="pic1.jpg" alt="Mustakim Mahmud Tusar">
        </div>
        <div class="badge">Personal Portfolio • Rajshahi</div>
        <h1>Mustakim Mahmud Tusar</h1>
        <p>Class 11 Student at Rajshahi Cantonment Public School & College | Aesthetic Video Editor, Creative Thinker & Web Learner.</p>
        <div class="btn-group">
            <a href="https://www.facebook.com/share/1AMTy4hCxi/" target="_blank" class="btn-fb">Connect on Facebook</a>
            <a href="#about" class="btn-outline">Explore My Bio</a>
        </div>
    </section>

    <div class="container">
        <!-- Quick Stats -->
        <div class="stats-bar">
            <div class="stat-item">
                <h3>Class 11</h3>
                <span>Arts (Humanities)</span>
            </div>
            <div class="stat-item">
                <h3>GPA 4.33</h3>
                <span>SSC 2026 (937 Marks)</span>
            </div>
            <div class="stat-item">
                <h3>Rajshahi</h3>
                <span>Hometown, Bangladesh</span>
            </div>
            <div class="stat-item">
                <h3>Creator</h3>
                <span>Lyrical & Aesthetic Edits</span>
            </div>
        </div>

        <!-- About Section -->
        <h2 class="section-title" id="about">About <span>Me</span></h2>
        <div class="about-grid">
            <div class="about-photo">
                <img src="pic2.jpg" alt="Mustakim Mahmud Tusar Portrait">
            </div>
            <div class="about-text">
                <h3>Hello! I'm Mustakim Mahmud Tusar 👋</h3>
                <p>I live in a peaceful rural area in <strong>Rajshahi, Bangladesh</strong>. After completing my SSC in 2026 from the Science background, I chose the <strong>Humanities (Arts)</strong> group for my Higher Secondary studies at <strong>Rajshahi Cantonment Public School & College</strong> (Bangla Version, Shapla Section).</p>
                <p>My academic dream is to pursue an <strong>Honours degree in English</strong>. Outside the classroom, I am passionate about aesthetic video editing, clean typography, mobile photography, fitness routines, and learning modern web design using HTML & CSS.</p>
            </div>
        </div>

        <!-- Personal & Academic Details -->
        <h2 class="section-title" id="education">Personal & <span>Academic Info</span></h2>
        <div class="info-grid">
            <div class="info-box">
                <small>Full Name</small>
                <h4>Mustakim Mahmud Tusar</h4>
                <p>Also known as Tusar</p>
            </div>
            <div class="info-box">
                <small>Institution</small>
                <h4>Rajshahi Cantonment Public School & College</h4>
                <p>Higher Secondary • Shapla Section</p>
            </div>
            <div class="info-box">
                <small>SSC Result (2026)</small>
                <h4>GPA 4.33 (937 Marks)</h4>
                <p>Rajshahi Education Board</p>
            </div>
            <div class="info-box">
                <small>Future Ambition</small>
                <h4>Honours in English</h4>
                <p>Literature & Communication</p>
            </div>
            <div class="info-box">
                <small>Location</small>
                <h4>Rajshahi, Bangladesh</h4>
                <p>Tanore / Nakail Area</p>
            </div>
            <div class="info-box">
                <small>Languages</small>
                <h4>Bengali & English</h4>
                <p>Native Bengali, Fluent English Learner</p>
            </div>
        </div>

        <!-- Milestone Timeline -->
        <h2 class="section-title">My <span>Timeline</span></h2>
        <div class="timeline">
            <div class="timeline-item">
                <span>September 2026 — Present</span>
                <h4>Started College Life at RCPSC</h4>
                <p>Enrolled in Class 11 (Humanities Group, Shapla Section) at Rajshahi Cantonment Public School & College.</p>
            </div>
            <div class="timeline-item">
                <span>August 2026</span>
                <h4>Passed SSC Examinations</h4>
                <p>Successfully completed SSC under Rajshahi Board with GPA 4.33 and 937 total marks.</p>
            </div>
            <div class="timeline-item">
                <span>2025 — 2026</span>
                <h4>Creative Editing & Digital Journey</h4>
                <p>Started crafting aesthetic lyrical edits, nature visuals, and exploring mobile editing & HTML web development.</p>
            </div>
        </div>

        <!-- Creator & Lifestyle -->
        <h2 class="section-title" id="lifestyle">Interests & <span>Lifestyle</span></h2>
        <div class="feature-grid">
            <div class="feature-card">
                <h3>🎬 Creative Editing & Visuals</h3>
                <p>I love producing emotional lyrical overlay edits, calm nature clips, and aesthetic visual stories using clean fonts and smooth transitions.</p>
                <div class="tag-list">
                    <span class="tag">CapCut Editing</span>
                    <span class="tag">Aesthetic Visuals</span>
                    <span class="tag">Clean Typography</span>
                </div>
            </div>

            <div class="feature-card">
                <h3>🏋️ Fitness, Tech & Entertainment</h3>
                <p>I stay disciplined with daily home bodyweight workouts, enjoy troubleshooting gadgets and web code, and relax with soulful music and anime series.</p>
                <div class="tag-list">
                    <span class="tag">Home Workouts</span>
                    <span class="tag">HTML5 & CSS3</span>
                    <span class="tag">Anime & Soulful Music</span>
                </div>
            </div>
        </div>

        <!-- Skills & Interests -->
        <h2 class="section-title">Core <span>Skills</span></h2>
        <div class="skills-wrap">
            <div class="skill-pill">🎬 Video Editing</div>
            <div class="skill-pill">💻 HTML5 & CSS3</div>
            <div class="skill-pill">📸 Mobile Photography</div>
            <div class="skill-pill">✍️ Creative Typography</div>
            <div class="skill-pill">🏋️ Bodyweight Fitness</div>
            <div class="skill-pill">🎧 Music & Anime</div>
        </div>

        <!-- Photo Showcase -->
        <h2 class="section-title" id="gallery">Featured <span>Moments</span></h2>
        <div class="gallery-grid">
            <div class="gallery-card">
                <img src="pic1.jpg" alt="Tusar Outdoor Shot 1">
                <div class="gallery-caption">Rajshahi Diaries — Casual Outdoor Vibe</div>
            </div>
            <div class="gallery-card">
                <img src="pic2.jpg" alt="Tusar Outdoor Shot 2">
                <div class="gallery-caption">Calm & Nature — Peaceful Moments</div>
            </div>
        </div>

        <!-- Facebook Connect Section -->
        <div class="connect-card" id="connect">
            <h2>Let's Connect on Facebook 🌐</h2>
            <p>Want to stay in touch, share ideas, or check out my updates? Feel free to visit my official Facebook profile directly.</p>
            <a href="https://www.facebook.com/share/1AMTy4hCxi/" target="_blank" class="btn-fb">Open Facebook Profile</a>
        </div>
    </div>

    <footer>
        <p>Designed & Built with HTML & CSS by <strong>Mustakim Mahmud Tusar</strong> &copy; 2026</p>
    </footer>

</body>
</html>
