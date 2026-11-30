<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mustakim Mahmud Tusar | Official Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #060913;
            --card-bg: rgba(17, 25, 40, 0.75);
            --accent-cyan: #00f2fe;
            --accent-blue: #4facfe;
            --accent-purple: #a855f7;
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
                radial-gradient(at 0% 0%, rgba(79, 172, 254, 0.15) 0px, transparent 50%),
                radial-gradient(at 100% 100%, rgba(168, 85, 247, 0.15) 0px, transparent 50%);
            color: var(--text-main);
            line-height: 1.7;
            overflow-x: hidden;
        }

        /* Floating Navbar */
        nav {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(15, 23, 42, 0.8);
            backdrop-filter: blur(12px);
            padding: 10px 25px;
            border-radius: 50px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            z-index: 1000;
            display: flex;
            gap: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }

        nav a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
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
            padding: 100px 20px 60px;
        }

        .avatar-ring {
            position: relative;
            width: 190px;
            height: 190px;
            border-radius: 50%;
            padding: 5px;
            background: linear-gradient(45deg, var(--accent-cyan), var(--accent-purple), var(--accent-blue));
            box-shadow: 0 0 35px rgba(0, 242, 254, 0.4);
            margin-bottom: 25px;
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
            font-size: 0.85rem;
            letter-spacing: 1px;
            margin-bottom: 15px;
            text-transform: uppercase;
        }

        .hero h1 {
            font-size: clamp(2rem, 5vw, 3.5rem);
            font-weight: 700;
            background: linear-gradient(to right, #ffffff, #38bdf8, #c084fc);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }

        .hero p {
            max-width: 600px;
            color: var(--text-muted);
            font-size: 1.05rem;
            margin-bottom: 30px;
        }

        .btn-group {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--accent-blue), var(--accent-cyan));
            color: #060913;
            padding: 12px 28px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: 0.3s;
            box-shadow: 0 5px 20px rgba(0, 242, 254, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(0, 242, 254, 0.5);
        }

        .btn-outline {
            border: 1px solid rgba(255, 255, 255, 0.2);
            color: #fff;
            padding: 12px 28px;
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
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            margin-bottom: 40px;
            position: relative;
        }

        .section-title span {
            color: var(--accent-cyan);
        }

        /* About Split Card */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1.4fr;
            gap: 30px;
            background: var(--card-bg);
            backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 20px;
            padding: 30px;
            align-items: center;
            margin-bottom: 60px;
        }

        .about-photo {
            width: 100%;
            height: 360px;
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
            font-size: 1.6rem;
            margin-bottom: 12px;
            color: #fff;
        }

        .about-text p {
            color: var(--text-muted);
            margin-bottom: 20px;
        }

        /* Info Cards */
        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            margin-bottom: 60px;
        }

        .info-box {
            background: var(--card-bg);
            border: 1px solid rgba(255, 255, 255, 0.08);
            padding: 22px;
            border-radius: 16px;
            transition: 0.3s;
        }

        .info-box:hover {
            transform: translateY(-5px);
            border-color: var(--accent-cyan);
            box-shadow: 0 10px 25px rgba(0, 242, 254, 0.1);
        }

        .info-box small {
            color: var(--accent-cyan);
            text-transform: uppercase;
            font-size: 0.75rem;
            letter-spacing: 1px;
            display: block;
            margin-bottom: 5px;
        }

        .info-box h4 {
            font-size: 1.05rem;
            font-weight: 600;
        }

        /* Skills & Interests */
        .skills-wrap {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 12px;
            margin-bottom: 60px;
        }

        .skill-pill {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(0, 242, 254, 0.25);
            padding: 10px 22px;
            border-radius: 50px;
            font-size: 0.95rem;
            transition: 0.3s;
        }

        .skill-pill:hover {
            background: var(--accent-cyan);
            color: #060913;
            font-weight: 600;
            transform: scale(1.05);
        }

        /* Gallery Section */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin-bottom: 60px;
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
            font-size: 0.95rem;
            color: #fff;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 40px 20px;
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
                padding: 8px 18px;
                gap: 14px;
            }
            nav a {
                font-size: 0.8rem;
            }
        }
    </style>
</head>
<body>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#info">Details</a>
        <a href="#gallery">Photos</a>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="avatar-ring">
            <!-- Prothom chobi (Black Jacket) -->
            <img src="pic1.jpg" alt="Mustakim Mahmud Tusar">
        </div>
        <div class="badge">Personal Portfolio</div>
        <h1>Mustakim Mahmud Tusar</h1>
        <p>Higher Secondary Student at Rajshahi Cantonment Public School & College | Creative Video Editor & Digital Content Creator.</p>
        <div class="btn-group">
            <a href="https://youtube.com/@unsuccessful-4" target="_blank" class="btn-primary">Visit YouTube Channel</a>
            <a href="#about" class="btn-outline">Explore Profile</a>
        </div>
    </section>

    <div class="container">
        <!-- About Section -->
        <h2 class="section-title" id="about">About <span>Me</span></h2>
        <div class="about-grid">
            <div class="about-photo">
                <!-- Ditiyo chobi (Jersey) -->
                <img src="pic2.jpg" alt="Mustakim Mahmud Tusar Portrait">
            </div>
            <div class="about-text">
                <h3>Hello! I'm Tusar 👋</h3>
                <p>I am a passionate student from Rajshahi, Bangladesh, currently pursuing my Higher Secondary education (Class 11, Humanities Group) at <strong>Rajshahi Cantonment Public School & College</strong>.</p>
                <p>Beyond academics, I love storytelling through aesthetic video editing, crafting engaging digital content, and exploring modern web technologies like HTML & CSS. I believe in continuous learning and building things that stand out.</p>
            </div>
        </div>

        <!-- Academic & Personal Details -->
        <h2 class="section-title" id="info">Personal <span>Details</span></h2>
        <div class="info-grid">
            <div class="info-box">
                <small>Full Name</small>
                <h4>Mustakim Mahmud Tusar</h4>
            </div>
            <div class="info-box">
                <small>Institution</small>
                <h4>Rajshahi Cantonment Public School & College</h4>
            </div>
            <div class="info-box">
                <small>Class & Group</small>
                <h4>Class 11 — Arts (Humanities)</h4>
            </div>
            <div class="info-box">
                <small>Hometown</small>
                <h4>Rajshahi, Bangladesh</h4>
            </div>
        </div>

        <!-- Skills -->
        <h2 class="section-title">Skills & <span>Interests</span></h2>
        <div class="skills-wrap">
            <div class="skill-pill">🎬 Video Editing</div>
            <div class="skill-pill">📱 Content Creation</div>
            <div class="skill-pill">💻 HTML5 & CSS3</div>
            <div class="skill-pill">📸 Mobile Photography</div>
            <div class="skill-pill">🎧 Music & Aesthetics</div>
            <div class="skill-pill">🎨 Creative Typography</div>
        </div>

        <!-- Photo Showcase -->
        <h2 class="section-title" id="gallery">Featured <span>Moments</span></h2>
        <div class="gallery-grid">
            <div class="gallery-card">
                <img src="pic1.jpg" alt="Tusar Outdoor Shot 1">
                <div class="gallery-caption">Captured in Rajshahi — Casual Vibe</div>
            </div>
            <div class="gallery-card">
                <img src="pic2.jpg" alt="Tusar Outdoor Shot 2">
                <div class="gallery-caption">By the Riverside — Nature & Calm</div>
            </div>
        </div>
    </div>

    <footer>
        <p>Designed & Built by <strong>Mustakim Mahmud Tusar</strong> &copy; 2026</p>
    </footer>

</body>
</html>
