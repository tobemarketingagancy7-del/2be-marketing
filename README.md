[index.html](https://github.com/user-attachments/files/29933035/index.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2BE Marketing Agency | وكالة نمو</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800;900&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        :root {
            --primary-blue: #1a1f3c;
            --accent-blue: #2563eb;
            --bright-blue: #3b82f6;
            --electric-blue: #1d4ed8;
            --white: #ffffff;
            --off-white: #f8fafc;
            --light-gray: #e2e8f0;
            --medium-gray: #94a3b8;
            --dark-gray: #1e293b;
            --text-primary: #0f172a;
            --text-secondary: #475569;
            --success: #10b981;
            --gradient-1: linear-gradient(135deg, #1a1f3c 0%, #1e3a5f 50%, #2563eb 100%);
            --gradient-2: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
            --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
            --shadow-md: 0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -2px rgba(0,0,0,0.1);
            --shadow-lg: 0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -4px rgba(0,0,0,0.1);
            --shadow-xl: 0 20px 25px -5px rgba(0,0,0,0.1), 0 8px 10px -6px rgba(0,0,0,0.1);
            --shadow-glow: 0 0 40px rgba(37, 99, 235, 0.15);
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        body {
            font-family: 'Cairo', 'Inter', sans-serif;
            background: var(--white);
            color: var(--text-primary);
            line-height: 1.7;
            overflow-x: hidden;
        }
        .navbar {
            position: fixed;
            top: 0; left: 0; right: 0;
            z-index: 1000;
            padding: 1rem 2rem;
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            background: transparent;
        }
        .navbar.scrolled {
            background: rgba(26, 31, 60, 0.95);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            box-shadow: var(--shadow-md);
            padding: 0.75rem 2rem;
        }
        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .nav-logo {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            text-decoration: none;
        }
        .nav-logo img {
            height: 45px;
            width: auto;
            filter: brightness(0) invert(1);
            transition: transform 0.3s ease;
        }
        .nav-logo:hover img { transform: scale(1.05); }
        .nav-logo span {
            color: var(--white);
            font-weight: 700;
            font-size: 1.2rem;
            letter-spacing: 0.5px;
        }
        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }
        .nav-links a {
            color: rgba(255,255,255,0.85);
            text-decoration: none;
            font-weight: 500;
            font-size: 0.95rem;
            transition: all 0.3s ease;
            position: relative;
            padding: 0.5rem 0;
        }
        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: 0; right: 0;
            width: 0; height: 2px;
            background: var(--bright-blue);
            transition: width 0.3s ease;
        }
        .nav-links a:hover { color: var(--white); }
        .nav-links a:hover::after { width: 100%; }
        .nav-cta {
            background: var(--gradient-2);
            color: var(--white);
            padding: 0.65rem 1.75rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(37, 99, 235, 0.3);
            border: none;
            cursor: pointer;
        }
        .nav-cta:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(37, 99, 235, 0.4);
        }
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--white);
            font-size: 1.5rem;
            cursor: pointer;
        }
        .hero {
            min-height: 100vh;
            background: var(--gradient-1);
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            padding: 8rem 2rem 4rem;
        }
        .hero::before {
            content: '';
            position: absolute;
            top: -50%; right: -20%;
            width: 800px; height: 800px;
            background: radial-gradient(circle, rgba(59, 130, 246, 0.15) 0%, transparent 70%);
            border-radius: 50%;
            animation: pulse-glow 6s ease-in-out infinite;
        }
        .hero::after {
            content: '';
            position: absolute;
            bottom: -30%; left: -10%;
            width: 600px; height: 600px;
            background: radial-gradient(circle, rgba(37, 99, 235, 0.1) 0%, transparent 70%);
            border-radius: 50%;
            animation: pulse-glow 8s ease-in-out infinite reverse;
        }
        @keyframes pulse-glow {
            0%, 100% { transform: scale(1); opacity: 0.5; }
            50% { transform: scale(1.2); opacity: 0.8; }
        }
        .hero-grid {
            position: absolute;
            inset: 0;
            background-image: linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
            background-size: 60px 60px;
            opacity: 0.3;
        }
        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 900px;
            text-align: center;
        }
        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.15);
            padding: 0.5rem 1.25rem;
            border-radius: 50px;
            color: var(--white);
            font-size: 0.85rem;
            font-weight: 500;
            margin-bottom: 2rem;
            animation: fadeInDown 0.8s ease;
        }
        .hero-badge i { color: var(--bright-blue); }
        .hero-title {
            font-size: clamp(2.5rem, 5vw, 4.5rem);
            font-weight: 900;
            color: var(--white);
            line-height: 1.15;
            margin-bottom: 1.5rem;
            animation: fadeInUp 0.8s ease 0.2s both;
        }
        .hero-title .highlight {
            background: linear-gradient(135deg, #60a5fa, #3b82f6, #2563eb);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .hero-subtitle {
            font-size: clamp(1.1rem, 2vw, 1.4rem);
            color: rgba(255,255,255,0.75);
            max-width: 650px;
            margin: 0 auto 2.5rem;
            font-weight: 400;
            animation: fadeInUp 0.8s ease 0.4s both;
        }
        .hero-cta-group {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
            animation: fadeInUp 0.8s ease 0.6s both;
        }
        .btn-primary {
            background: var(--white);
            color: var(--primary-blue);
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            font-size: 1rem;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            border: none;
            cursor: pointer;
        }
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.3);
        }
        .btn-secondary {
            background: transparent;
            color: var(--white);
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1rem;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            border: 2px solid rgba(255,255,255,0.3);
        }
        .btn-secondary:hover {
            background: rgba(255,255,255,0.1);
            border-color: rgba(255,255,255,0.5);
            transform: translateY(-3px);
        }
        .hero-stats {
            display: flex;
            justify-content: center;
            gap: 3rem;
            margin-top: 4rem;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            animation: fadeInUp 0.8s ease 0.8s both;
        }
        .stat-item { text-align: center; }
        .stat-number {
            font-size: 2rem;
            font-weight: 800;
            color: var(--white);
            display: block;
        }
        .stat-label {
            font-size: 0.85rem;
            color: rgba(255,255,255,0.6);
            margin-top: 0.25rem;
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        section { padding: 6rem 2rem; position: relative; }
        .section-header {
            text-align: center;
            max-width: 700px;
            margin: 0 auto 4rem;
        }
        .section-tag {
            display: inline-block;
            background: linear-gradient(135deg, rgba(37, 99, 235, 0.1), rgba(29, 78, 216, 0.05));
            color: var(--accent-blue);
            padding: 0.4rem 1.2rem;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 1rem;
            border: 1px solid rgba(37, 99, 235, 0.15);
        }
        .section-title {
            font-size: clamp(1.8rem, 3.5vw, 2.8rem);
            font-weight: 800;
            color: var(--text-primary);
            margin-bottom: 1rem;
            line-height: 1.2;
        }
        .section-desc {
            color: var(--text-secondary);
            font-size: 1.1rem;
        }
        .about { background: var(--off-white); }
        .about-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }
        .about-image-wrapper { position: relative; }
        .about-image {
            width: 100%;
            max-width: 450px;
            border-radius: 20px;
            box-shadow: var(--shadow-xl);
            position: relative;
            z-index: 2;
        }
        .about-image-bg {
            position: absolute;
            top: 30px; right: -30px;
            width: 100%; height: 100%;
            background: var(--gradient-2);
            border-radius: 20px;
            z-index: 1;
            opacity: 0.3;
        }
        .about-content h3 {
            font-size: 2rem;
            font-weight: 800;
            color: var(--text-primary);
            margin-bottom: 1rem;
        }
        .about-content .quote {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--accent-blue);
            margin-bottom: 1.5rem;
            padding-right: 1rem;
            border-right: 4px solid var(--accent-blue);
        }
        .about-content p {
            color: var(--text-secondary);
            margin-bottom: 1rem;
            font-size: 1.05rem;
        }
        .about-founder {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-top: 2rem;
            padding: 1.5rem;
            background: var(--white);
            border-radius: 16px;
            box-shadow: var(--shadow-sm);
        }
        .about-founder img {
            width: 60px; height: 60px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid var(--accent-blue);
        }
        .about-founder-info h4 {
            font-weight: 700;
            color: var(--text-primary);
            font-size: 1rem;
        }
        .about-founder-info span {
            color: var(--text-secondary);
            font-size: 0.9rem;
        }
        .methodology { background: var(--white); }
        .method-grid {
            max-width: 1100px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 1.5rem;
        }
        .method-card {
            background: var(--white);
            border: 1px solid var(--light-gray);
            border-radius: 20px;
            padding: 2rem 1.5rem;
            text-align: center;
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
        }
        .method-card::before {
            content: '';
            position: absolute;
            top: 0; left: 0; right: 0;
            height: 4px;
            background: var(--gradient-2);
            transform: scaleX(0);
            transition: transform 0.4s ease;
        }
        .method-card:hover::before { transform: scaleX(1); }
        .method-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-xl);
            border-color: transparent;
        }
        .method-icon {
            width: 60px; height: 60px;
            background: linear-gradient(135deg, rgba(37, 99, 235, 0.1), rgba(29, 78, 216, 0.05));
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1.25rem;
            font-size: 1.5rem;
            color: var(--accent-blue);
        }
        .method-card h3 {
            font-size: 1.1rem;
            font-weight: 700;
            color: var(--text-primary);
            margin-bottom: 0.5rem;
        }
        .method-card p {
            font-size: 0.85rem;
            color: var(--text-secondary);
        }
        .services { background: var(--off-white); }
        .services-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 2rem;
        }
        .service-card {
            background: var(--white);
            border-radius: 24px;
            padding: 2.5rem;
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
            border: 1px solid transparent;
        }
        .service-card::after {
            content: '';
            position: absolute;
            bottom: 0; left: 0; right: 0;
            height: 0;
            background: var(--gradient-2);
            transition: height 0.4s ease;
            z-index: 0;
        }
        .service-card:hover::after { height: 100%; opacity: 0.03; }
        .service-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-xl);
            border-color: rgba(37, 99, 235, 0.1);
        }
        .service-card > * { position: relative; z-index: 1; }
        .service-icon {
            width: 70px; height: 70px;
            background: var(--gradient-2);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 1.5rem;
            font-size: 1.75rem;
            color: var(--white);
            box-shadow: 0 10px 30px rgba(37, 99, 235, 0.3);
        }
        .service-card h3 {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--text-primary);
            margin-bottom: 0.75rem;
        }
        .service-card p {
            color: var(--text-secondary);
            font-size: 0.95rem;
            margin-bottom: 1.5rem;
        }
        .service-features { list-style: none; }
        .service-features li {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 0.9rem;
            color: var(--text-secondary);
            margin-bottom: 0.5rem;
        }
        .service-features li i { color: var(--success); font-size: 0.8rem; }
        .pricing { background: var(--white); }
        .pricing-grid {
            max-width: 1000px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
        }
        .pricing-card {
            background: var(--white);
            border-radius: 24px;
            padding: 3rem 2.5rem;
            border: 2px solid var(--light-gray);
            transition: all 0.4s ease;
            position: relative;
        }
        .pricing-card.featured {
            border-color: var(--accent-blue);
            box-shadow: var(--shadow-glow);
            transform: scale(1.02);
        }
        .pricing-card.featured::before {
            content: 'الأكثر طلباً';
            position: absolute;
            top: -12px; left: 50%;
            transform: translateX(-50%);
            background: var(--gradient-2);
            color: var(--white);
            padding: 0.4rem 1.5rem;
            border-radius: 50px;
            font-size: 0.8rem;
            font-weight: 700;
        }
        .pricing-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-xl);
        }
        .pricing-card.featured:hover { transform: scale(1.02) translateY(-5px); }
        .pricing-name {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--text-primary);
            margin-bottom: 0.5rem;
        }
        .pricing-desc {
            color: var(--text-secondary);
            font-size: 0.95rem;
            margin-bottom: 1.5rem;
        }
        .pricing-price {
            font-size: 3rem;
            font-weight: 900;
            color: var(--accent-blue);
            line-height: 1;
            margin-bottom: 0.25rem;
        }
        .pricing-price span {
            font-size: 1rem;
            color: var(--text-secondary);
            font-weight: 400;
        }
        .pricing-duration {
            color: var(--medium-gray);
            font-size: 0.9rem;
            margin-bottom: 2rem;
        }
        .pricing-features { list-style: none; margin-bottom: 2rem; }
        .pricing-features li {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            padding: 0.75rem 0;
            border-bottom: 1px solid var(--light-gray);
            font-size: 0.95rem;
            color: var(--text-secondary);
        }
        .pricing-features li:last-child { border-bottom: none; }
        .pricing-features li i { color: var(--success); font-size: 1rem; }
        .pricing-features li i.fa-xmark { color: var(--medium-gray); }
        .pricing-btn {
            width: 100%;
            padding: 1rem;
            border-radius: 12px;
            font-weight: 700;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            border: none;
            text-align: center;
            text-decoration: none;
            display: inline-block;
        }
        .pricing-btn-outline {
            background: transparent;
            color: var(--accent-blue);
            border: 2px solid var(--accent-blue);
        }
        .pricing-btn-outline:hover {
            background: var(--accent-blue);
            color: var(--white);
        }
        .pricing-btn-solid {
            background: var(--gradient-2);
            color: var(--white);
            box-shadow: 0 4px 15px rgba(37, 99, 235, 0.3);
        }
        .pricing-btn-solid:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(37, 99, 235, 0.4);
        }
        .pricing-note {
            text-align: center;
            margin-top: 2rem;
            color: var(--text-secondary);
            font-size: 0.9rem;
        }
        .pricing-note i { color: var(--accent-blue); margin-left: 0.5rem; }
        .catalog { background: var(--off-white); }
        .catalog-grid {
            max-width: 1000px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 1rem;
        }
        .catalog-item {
            background: var(--white);
            border-radius: 16px;
            padding: 1.25rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.3s ease;
            border: 1px solid var(--light-gray);
        }
        .catalog-item:hover {
            border-color: var(--accent-blue);
            box-shadow: var(--shadow-md);
            transform: translateX(-5px);
        }
        .catalog-name {
            font-weight: 600;
            color: var(--text-primary);
            font-size: 0.95rem;
        }
        .catalog-price {
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            gap: 0.25rem;
        }
        .catalog-price .outside {
            font-size: 0.75rem;
            color: var(--medium-gray);
            text-decoration: line-through;
        }
        .catalog-price .inside {
            font-size: 1.1rem;
            font-weight: 700;
            color: var(--accent-blue);
        }
        .contact {
            background: var(--gradient-1);
            position: relative;
            overflow: hidden;
        }
        .contact::before {
            content: '';
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
            opacity: 0.5;
        }
        .contact-container {
            max-width: 1000px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
        }
        .contact-header { text-align: center; margin-bottom: 3rem; }
        .contact-header .section-tag {
            background: rgba(255,255,255,0.1);
            color: var(--white);
            border-color: rgba(255,255,255,0.2);
        }
        .contact-header .section-title { color: var(--white); }
        .contact-header .section-desc { color: rgba(255,255,255,0.75); }
        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 3rem;
            align-items: start;
        }
        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }
        .contact-card {
            background: rgba(255,255,255,0.08);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 20px;
            padding: 1.5rem;
            display: flex;
            align-items: center;
            gap: 1rem;
            transition: all 0.3s ease;
        }
        .contact-card:hover {
            background: rgba(255,255,255,0.12);
            transform: translateX(-5px);
        }
        .contact-card-icon {
            width: 50px; height: 50px;
            background: var(--gradient-2);
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            font-size: 1.25rem;
            flex-shrink: 0;
        }
        .contact-card-content h4 {
            color: var(--white);
            font-size: 1rem;
            font-weight: 700;
            margin-bottom: 0.25rem;
        }
        .contact-card-content p,
        .contact-card-content a {
            color: rgba(255,255,255,0.7);
            font-size: 0.9rem;
            text-decoration: none;
            transition: color 0.3s ease;
        }
        .contact-card-content a:hover { color: var(--white); }
        .contact-form-wrapper {
            background: var(--white);
            border-radius: 24px;
            padding: 2.5rem;
            box-shadow: var(--shadow-xl);
        }
        .contact-form-wrapper h3 {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--text-primary);
            margin-bottom: 0.5rem;
        }
        .contact-form-wrapper > p {
            color: var(--text-secondary);
            font-size: 0.95rem;
            margin-bottom: 2rem;
        }
        .form-group { margin-bottom: 1.25rem; }
        .form-group label {
            display: block;
            font-weight: 600;
            color: var(--text-primary);
            margin-bottom: 0.5rem;
            font-size: 0.9rem;
        }
        .form-group label span { color: var(--accent-blue); }
        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 0.875rem 1rem;
            border: 2px solid var(--light-gray);
            border-radius: 12px;
            font-family: inherit;
            font-size: 0.95rem;
            color: var(--text-primary);
            transition: all 0.3s ease;
            background: var(--white);
        }
        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--accent-blue);
            box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.1);
        }
        .form-group textarea {
            min-height: 120px;
            resize: vertical;
        }
        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }
        .form-submit {
            width: 100%;
            padding: 1rem;
            background: var(--gradient-2);
            color: var(--white);
            border: none;
            border-radius: 12px;
            font-family: inherit;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
            box-shadow: 0 4px 15px rgba(37, 99, 235, 0.3);
        }
        .form-submit:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(37, 99, 235, 0.4);
        }
        .whatsapp-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.75rem;
            width: 100%;
            padding: 1rem;
            background: #25d366;
            color: var(--white);
            border-radius: 12px;
            text-decoration: none;
            font-weight: 700;
            font-size: 1rem;
            margin-top: 1rem;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(37, 211, 102, 0.3);
        }
        .whatsapp-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(37, 211, 102, 0.4);
        }
        .whatsapp-btn i { font-size: 1.25rem; }
        .form-divider {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin: 1.5rem 0;
            color: var(--medium-gray);
            font-size: 0.85rem;
        }
        .form-divider::before,
        .form-divider::after {
            content: '';
            flex: 1;
            height: 1px;
            background: var(--light-gray);
        }
        .footer {
            background: var(--primary-blue);
            padding: 4rem 2rem 2rem;
            color: var(--white);
        }
        .footer-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 3rem;
            margin-bottom: 3rem;
        }
        .footer-brand img {
            height: 50px;
            margin-bottom: 1rem;
            filter: brightness(0) invert(1);
        }
        .footer-brand p {
            color: rgba(255,255,255,0.7);
            font-size: 0.95rem;
            line-height: 1.7;
        }
        .footer-col h4 {
            font-size: 1rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
            color: var(--white);
        }
        .footer-col ul { list-style: none; }
        .footer-col li { margin-bottom: 0.75rem; }
        .footer-col a {
            color: rgba(255,255,255,0.7);
            text-decoration: none;
            font-size: 0.9rem;
            transition: color 0.3s ease;
        }
        .footer-col a:hover { color: var(--white); }
        .footer-bottom {
            max-width: 1200px;
            margin: 0 auto;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }
        .footer-bottom p { color: rgba(255,255,255,0.5); font-size: 0.85rem; }
        .footer-social {
            display: flex;
            gap: 1rem;
        }
        .footer-social a {
            width: 40px; height: 40px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            text-decoration: none;
            transition: all 0.3s ease;
        }
        .footer-social a:hover {
            background: var(--accent-blue);
            transform: translateY(-3px);
        }
        .reveal {
            opacity: 0;
            transform: translateY(40px);
            transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }
        .float-whatsapp {
            position: fixed;
            bottom: 2rem; left: 2rem;
            z-index: 999;
            width: 60px; height: 60px;
            background: #25d366;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            font-size: 1.75rem;
            box-shadow: 0 4px 20px rgba(37, 211, 102, 0.4);
            text-decoration: none;
            transition: all 0.3s ease;
            animation: float-bounce 2s ease-in-out infinite;
        }
        .float-whatsapp:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 30px rgba(37, 211, 102, 0.5);
        }
        @keyframes float-bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-8px); }
        }
        @media (max-width: 1024px) {
            .about-grid { grid-template-columns: 1fr; text-align: center; }
            .about-image-wrapper { order: -1; }
            .about-image { margin: 0 auto; }
            .about-content .quote {
                border-right: none;
                border-bottom: 4px solid var(--accent-blue);
                padding-right: 0;
                padding-bottom: 1rem;
            }
            .about-founder { justify-content: center; }
            .method-grid { grid-template-columns: repeat(3, 1fr); }
            .services-grid { grid-template-columns: repeat(2, 1fr); }
            .footer-grid { grid-template-columns: repeat(2, 1fr); }
        }
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                position: absolute;
                top: 100%; left: 0; right: 0;
                background: var(--primary-blue);
                flex-direction: column;
                padding: 1.5rem;
                gap: 1rem;
            }
            .nav-links.active { display: flex; }
            .mobile-menu-btn { display: block; }
            .hero-stats { flex-direction: column; gap: 1.5rem; }
            .method-grid { grid-template-columns: repeat(2, 1fr); }
            .services-grid { grid-template-columns: 1fr; }
            .pricing-grid { grid-template-columns: 1fr; }
            .pricing-card.featured { transform: none; }
            .pricing-card.featured:hover { transform: translateY(-5px); }
            .catalog-grid { grid-template-columns: 1fr; }
            .contact-grid { grid-template-columns: 1fr; }
            .form-row { grid-template-columns: 1fr; }
            .footer-grid { grid-template-columns: 1fr; text-align: center; }
            .footer-bottom { flex-direction: column; text-align: center; }
            .footer-social { justify-content: center; }
        }
        @media (max-width: 480px) {
            .hero { padding: 7rem 1.5rem 3rem; }
            .hero-cta-group { flex-direction: column; width: 100%; }
            .btn-primary, .btn-secondary { width: 100%; justify-content: center; }
            section { padding: 4rem 1.5rem; }
            .method-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="nav-container">
            <a href="#" class="nav-logo">
                <img src="logo.jpg" alt="2BE Logo">
                <span>2BE Marketing</span>
            </a>
            <ul class="nav-links" id="navLinks">
                <li><a href="#about">من نحن</a></li>
                <li><a href="#methodology">المنهجية</a></li>
                <li><a href="#services">الخدمات</a></li>
                <li><a href="#pricing">الباقات</a></li>
                <li><a href="#catalog">الأسعار</a></li>
                <li><a href="#contact">تواصل معانا</a></li>
            </ul>
            <a href="#contact" class="nav-cta">ابدأ النمو دلوقتي</a>
            <button class="mobile-menu-btn" id="mobileMenuBtn"><i class="fas fa-bars"></i></button>
        </div>
    </nav>

    <!-- Hero -->
    <section class="hero" id="home">
        <div class="hero-grid"></div>
        <div class="hero-content">
            <div class="hero-badge">
                <i class="fas fa-rocket"></i>
                وكالة نمو — مش شركة محتوى
            </div>
            <h1 class="hero-title">
                إحنا مش بنبيع بوستات<br>
                <span class="highlight">إحنا بنبني نمو</span>
            </h1>
            <p class="hero-subtitle">
                2BE Marketing Agency — وكالة نمو متكاملة بتقيسك بالنتيجة مش بعدد البوستات. 
                نبني strategies حقيقية، وننفذها بـ AI-powered content، ونقيس كل خطوة بالبيانات.
            </p>
            <div class="hero-cta-group">
                <a href="#contact" class="btn-primary">
                    <i class="fas fa-paper-plane"></i>
                    اطلب استشارتك المجانية
                </a>
                <a href="#services" class="btn-secondary">
                    <i class="fas fa-play"></i>
                    شوف خدماتنا
                </a>
            </div>
            <div class="hero-stats">
                <div class="stat-item">
                    <span class="stat-number">5</span>
                    <span class="stat-label">خطوات منهجية</span>
                </div>
                <div class="stat-item">
                    <span class="stat-number">100K</span>
                    <span class="stat-label">هدف الربح (90 يوم)</span>
                </div>
                <div class="stat-item">
                    <span class="stat-number">7+</span>
                    <span class="stat-label">دول مستهدفة</span>
                </div>
            </div>
        </div>
    </section>

    <!-- About -->
    <section class="about" id="about">
        <div class="about-grid">
            <div class="about-image-wrapper reveal">
                <div class="about-image-bg"></div>
                <img src="founder4.png" alt="ممدوح السقا - مؤسس 2BE" class="about-image">
            </div>
            <div class="about-content reveal">
                <span class="section-tag">من نحن</span>
                <h3>2BE Marketing Agency</h3>
                <p class="quote">&quot;إحنا مش بنبيع بوستات، إحنا بنبني نمو.&quot;</p>
                <p>
                    2BE مش شركة محتوى تقليدية — هي <strong>وكالة نمو (Growth Agency)</strong> متكاملة. 
                    الفرق الجوهري: شركة المحتوى بتقيسك بعدد البوستات، ووكالة النمو بتقيسك بالنتيجة.
                </p>
                <p>
                    بنشتغل مع شركات خدمية وأصحاب براند شخصي (استشاريين، مقدمي خدمات) 
                    وكمان عيادات ومطاعم وكافيهات. مقرنا مصر، وعندنا خطة توسع للخليج.
                </p>
                <div class="about-founder">
                    <img src="founder1.jpg" alt="ممدوح السقا">
                    <div class="about-founder-info">
                        <h4>ممدوح السقا</h4>
                        <span>مؤسس &amp; Growth Strategist &amp; Account Manager</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Methodology -->
    <section class="methodology" id="methodology">
        <div class="section-header reveal">
            <span class="section-tag">منهجية العمل</span>
            <h2 class="section-title">دورة 2BE للنمو</h2>
            <p class="section-desc">كل مشروع بيمشي على 5 خطوات مترابطة — من التشخيص لحد التحسين المستمر</p>
        </div>
        <div class="method-grid">
            <div class="method-card reveal">
                <div class="method-icon"><i class="fas fa-stethoscope"></i></div>
                <h3>تشخيص</h3>
                <p>Diagnosis</p>
            </div>
            <div class="method-card reveal">
                <div class="method-icon"><i class="fas fa-chess-knight"></i></div>
                <h3>استراتيجية</h3>
                <p>Strategy</p>
            </div>
            <div class="method-card reveal">
                <div class="method-icon"><i class="fas fa-rocket"></i></div>
                <h3>تنفيذ</h3>
                <p>Execution</p>
            </div>
            <div class="method-card reveal">
                <div class="method-icon"><i class="fas fa-chart-line"></i></div>
                <h3>قياس</h3>
                <p>Measurement</p>
            </div>
            <div class="method-card reveal">
                <div class="method-icon"><i class="fas fa-sync-alt"></i></div>
                <h3>تحسين</h3>
                <p>Optimization</p>
            </div>
        </div>
    </section>

    <!-- Services -->
    <section class="services" id="services">
        <div class="section-header reveal">
            <span class="section-tag">خدماتنا</span>
            <h2 class="section-title">حلول نمو متكاملة</h2>
            <p class="section-desc">من التشخيص لحد التنفيذ — كل الخدمات اللي تحتاجها عشان تبني presence رقمي قوي</p>
        </div>
        <div class="services-grid">
            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-search-dollar"></i></div>
                <h3>Audit Hub</h3>
                <p>التشخيص وبناء خطة النمو — أول خطوة إلزامية قبل أي تنفيذ. بنحلل وضعك الحالي ونحدد الفرص.</p>
                <ul class="service-features">
                    <li><i class="fas fa-check"></i> تحليل شامل للحضور الرقمي</li>
                    <li><i class="fas fa-check"></i> خطة نمو مخصصة</li>
                    <li><i class="fas fa-check"></i> تحديد KPIs واضحة</li>
                </ul>
            </div>
            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-robot"></i></div>
                <h3>AI Content Engine</h3>
                <p>إنتاج محتوى ذكي باستخدام AI — سكريبتات، تصاميم، فيديوهات، وريلز بجودة عالية.</p>
                <ul class="service-features">
                    <li><i class="fas fa-check"></i> سكريبتات مخصصة</li>
                    <li><i class="fas fa-check"></i> تصاميم بروفيشنال</li>
                    <li><i class="fas fa-check"></i> فيديو AI وريلز</li>
                </ul>
            </div>
            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-qrcode"></i></div>
                <h3>Smart Matrix</h3>
                <p>طبقة رقمية ذكية — بديل عصري لفكرة QR التقليدي. بتخلي العميل يوصللك بسهولة.</p>
                <ul class="service-features">
                    <li><i class="fas fa-check"></i> تجربة مستخدم سلسة</li>
                    <li><i class="fas fa-check"></i> تتبع البيانات</li>
                    <li><i class="fas fa-check"></i> تخصيص كامل</li>
                </ul>
            </div>
            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-paint-brush"></i></div>
                <h3>تصميم &amp; فيديو</h3>
                <p>تصميمات احترافية، فيديوهات AI كاملة، ريلز، تصوير شخصي، ومونتاج بجودة سينمائية.</p>
                <ul class="service-features">
                    <li><i class="fas fa-check"></i> تصميم سوشيال ميديا</li>
                    <li><i class="fas fa-check"></i> فيديوهات AI</li>
                    <li><i class="fas fa-check"></i> تصوير ومونتاج</li>
                </ul>
            </div>
            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-bullhorn"></i></div>
                <h3>إدارة صفحات &amp; إعلانات</h3>
                <p>إدارة كاملة لصفحاتك على السوشيال ميديا مع إعلانات ممولة بشفافية تامة في الميزانية.</p>
                <ul class="service-features">
                    <li><i class="fas fa-check"></i> إدارة يومية للصفحات</li>
                    <li><i class="fas fa-check"></i> إعلانات ممولة</li>
                    <li><i class="fas fa-check"></i> رد على الميسجات</li>
                </ul>
            </div>
            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-user-tie"></i></div>
                <h3>براند شخصي</h3>
                <p>بناء براند شخصي قوي للاستشاريين وأصحاب الخدمات — من المحتوى لحد الـ authority.</p>
                <ul class="service-features">
                    <li><i class="fas fa-check"></i> استراتيجية محتوى</li>
                    <li><i class="fas fa-check"></i> سكريبتات ريلز</li>
                    <li><i class="fas fa-check"></i> بناء سلطة وثقة</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Pricing -->
    <section class="pricing" id="pricing">
        <div class="section-header reveal">
            <span class="section-tag">الباقات</span>
            <h2 class="section-title">اختار باقتك وابدأ النمو</h2>
            <p class="section-desc">باقات مرنة تناسب كل مرحلة — من التجربة لحد التنفيذ الشامل</p>
        </div>
        <div class="pricing-grid">
            <div class="pricing-card reveal">
                <div class="pricing-name">Trial Package</div>
                <p class="pricing-desc">باقة تجربة قصيرة — عشان تشوف الفرق بنفسك</p>
                <div class="pricing-price">7,500 <span>ج.م</span></div>
                <div class="pricing-duration">تجربة قصيرة</div>
                <ul class="pricing-features">
                    <li><i class="fas fa-check"></i> Audit Hub كامل</li>
                    <li><i class="fas fa-check"></i> AI Content Engine</li>
                    <li><i class="fas fa-check"></i> 12 تصميم سوشيال</li>
                    <li><i class="fas fa-check"></i> 4 ريلز AI</li>
                    <li><i class="fas fa-check"></i> إدارة صفحة (شهر)</li>
                    <li><i class="fas fa-xmark"></i> إعلانات ممولة</li>
                    <li><i class="fas fa-xmark"></i> Smart Matrix</li>
                </ul>
                <a href="#contact" class="pricing-btn pricing-btn-outline">اطلب الباقة</a>
            </div>
            <div class="pricing-card featured reveal">
                <div class="pricing-name">Core Package</div>
                <p class="pricing-desc">باقة النمو الشاملة — 3 شهور من التنفيذ المكثف</p>
                <div class="pricing-price">18,000 <span>ج.م</span></div>
                <div class="pricing-duration">3 شهور</div>
                <ul class="pricing-features">
                    <li><i class="fas fa-check"></i> Audit Hub كامل</li>
                    <li><i class="fas fa-check"></i> AI Content Engine مفتوح</li>
                    <li><i class="fas fa-check"></i> 36 تصميم سوشيال</li>
                    <li><i class="fas fa-check"></i> 12 ريلز AI</li>
                    <li><i class="fas fa-check"></i> إدارة صفحة (3 شهور)</li>
                    <li><i class="fas fa-check"></i> إعلانات ممولة (منفصلة)</li>
                    <li><i class="fas fa-check"></i> Smart Matrix</li>
                </ul>
                <a href="#contact" class="pricing-btn pricing-btn-solid">ابدأ النمو دلوقتي</a>
            </div>
        </div>
        <p class="pricing-note reveal">
            <i class="fas fa-info-circle"></i>
            الإعلانات الممولة تُحسب دائمًا منفصلة عن سعر الباقة — حفاظًا على شفافية الميزانية
        </p>
    </section>

    <!-- Catalog -->
    <section class="catalog" id="catalog">
        <div class="section-header reveal">
            <span class="section-tag">كتالوج الأسعار</span>
            <h2 class="section-title">خدمات منفردة</h2>
            <p class="section-desc">عايز حاجة محددة؟ اختار من الكتالوج — أسعار داخل وخارج الباقة</p>
        </div>
        <div class="catalog-grid">
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-palette" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> تصميم (Design)</span>
                <div class="catalog-price">
                    <span class="outside">250 ج</span>
                    <span class="inside">200 ج</span>
                </div>
            </div>
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-image" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> فريمات (Frames)</span>
                <div class="catalog-price">
                    <span class="outside">200 ج</span>
                    <span class="inside">150 ج</span>
                </div>
            </div>
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-video" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> فيديو كامل AI</span>
                <div class="catalog-price">
                    <span class="outside">800 ج</span>
                    <span class="inside">650 ج</span>
                </div>
            </div>
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-mobile-alt" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> فيديو ريلز AI</span>
                <div class="catalog-price">
                    <span class="outside">500 ج</span>
                    <span class="inside">450 ج</span>
                </div>
            </div>
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-camera" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> تصوير ريلز شخصي</span>
                <div class="catalog-price">
                    <span class="outside">800 ج</span>
                    <span class="inside">650 ج</span>
                </div>
            </div>
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-film" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> تصوير سينمائي</span>
                <div class="catalog-price">
                    <span class="outside">1,500 ج</span>
                    <span class="inside">1,000 ج</span>
                </div>
            </div>
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-cut" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> مونتاج (بالدقيقة)</span>
                <div class="catalog-price">
                    <span class="outside">500 ج</span>
                    <span class="inside">400 ج</span>
                </div>
            </div>
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-cogs" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> إدارة صفحة</span>
                <div class="catalog-price">
                    <span class="outside">1,200 ج</span>
                    <span class="inside">1,000 ج</span>
                </div>
            </div>
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-ad" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> إدارة ممول (Ads)</span>
                <div class="catalog-price">
                    <span class="outside">20% عمولة</span>
                    <span class="inside">16% عمولة</span>
                </div>
            </div>
            <div class="catalog-item reveal">
                <span class="catalog-name"><i class="fas fa-reply" style="color: var(--accent-blue); margin-left: 0.5rem;"></i> رد على الصفحة</span>
                <div class="catalog-price">
                    <span class="outside">6 ج</span>
                    <span class="inside">4 ج</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section class="contact" id="contact">
        <div class="contact-container">
            <div class="contact-header reveal">
                <span class="section-tag">تواصل معانا</span>
                <h2 class="section-title">ابدأ رحلة النمو بتاعتك</h2>
                <p class="section-desc">سيب بياناتك وهنرجعلك في أقل من 24 ساعة — أو تواصل مباشرة على واتساب</p>
            </div>
            <div class="contact-grid">
                <div class="contact-info reveal">
                    <div class="contact-card">
                        <div class="contact-card-icon"><i class="fab fa-whatsapp"></i></div>
                        <div class="contact-card-content">
                            <h4>واتساب مباشر</h4>
                            <a href="https://wa.me/201279994490" target="_blank">0127 999 4490</a>
                        </div>
                    </div>
                    <div class="contact-card">
                        <div class="contact-card-icon"><i class="fas fa-map-marker-alt"></i></div>
                        <div class="contact-card-content">
                            <h4>المقر</h4>
                            <p>مصر — مع خدمة عملاء في الخليج</p>
                        </div>
                    </div>
                    <div class="contact-card">
                        <div class="contact-card-icon"><i class="fas fa-clock"></i></div>
                        <div class="contact-card-content">
                            <h4>وقت الرد</h4>
                            <p>نرد في أقل من 24 ساعة</p>
                        </div>
                    </div>
                    <div class="contact-card">
                        <div class="contact-card-icon"><i class="fas fa-shield-alt"></i></div>
                        <div class="contact-card-content">
                            <h4>الشفافية</h4>
                            <p>تسعير واضح — مفيش hidden fees</p>
                        </div>
                    </div>
                </div>
                <div class="contact-form-wrapper reveal">
                    <h3>اطلب استشارتك المجانية</h3>
                    <p>املأ البيانات دي وهنبعتلك خطة مبدئية مخصصة ليك</p>
                    <form id="contactForm" onsubmit="handleSubmit(event)">
                        <div class="form-row">
                            <div class="form-group">
                                <label>الاسم الكامل <span>*</span></label>
                                <input type="text" name="fullName" placeholder="مثال: أحمد محمد" required>
                            </div>
                            <div class="form-group">
                                <label>رقم الواتساب <span>*</span></label>
                                <input type="tel" name="phone" placeholder="مثال: 01xxxxxxxx" required>
                            </div>
                        </div>
                        <div class="form-group">
                            <label>اسم البراند / الشركة</label>
                            <input type="text" name="brandName" placeholder="اسم البراند أو الشركة بتاعتك">
                        </div>
                        <div class="form-row">
                            <div class="form-group">
                                <label>نوع النشاط <span>*</span></label>
                                <select name="businessType" required>
                                    <option value="">اختار نوع النشاط</option>
                                    <option value="service">شركة خدمية</option>
                                    <option value="personal">براند شخصي</option>
                                    <option value="clinic">عيادة / صحة</option>
                                    <option value="restaurant">مطعم / كافيه</option>
                                    <option value="other">أخرى</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>لينك صفحاتك</label>
                                <input type="url" name="pageLink" placeholder="https://instagram.com/...">
                            </div>
                        </div>
                        <div class="form-group">
                            <label>الخدمة المطلوبة <span>*</span></label>
                            <select name="serviceNeeded" required>
                                <option value="">اختار الخدمة</option>
                                <option value="audit">Audit Hub (تشخيص)</option>
                                <option value="trial">Trial Package</option>
                                <option value="core">Core Package</option>
                                <option value="content">AI Content Engine</option>
                                <option value="ads">إدارة صفحات &amp; إعلانات</option>
                                <option value="brand">براند شخصي</option>
                                <option value="custom">خدمة مخصصة</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>الميزانية المتوقعة</label>
                            <select name="budget">
                                <option value="">اختار الميزانية</option>
                                <option value="under5k">أقل من 5,000 ج.م</option>
                                <option value="5k-10k">5,000 - 10,000 ج.م</option>
                                <option value="10k-20k">10,000 - 20,000 ج.م</option>
                                <option value="20k-50k">20,000 - 50,000 ج.م</option>
                                <option value="above50k">أكثر من 50,000 ج.م</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>تفاصيل الاستفسار أو الطلب</label>
                            <textarea name="message" placeholder="اكتب هنا أي تفاصيل إضافية عن اللي محتاجه... مثال: عايز أبدأ براند شخصي في مجال الاستشارات المالية، ومحتاج خطة محتوى لمدة 3 شهور"></textarea>
                        </div>
                        <button type="submit" class="form-submit">
                            <i class="fas fa-paper-plane"></i>
                            أرسل الطلب
                        </button>
                        <div class="form-divider">أو</div>
                        <a href="https://wa.me/201279994490" class="whatsapp-btn" target="_blank">
                            <i class="fab fa-whatsapp"></i>
                            تواصل مباشرة على واتساب
                        </a>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="footer-grid">
            <div class="footer-brand">
                <img src="logo.jpg" alt="2BE Logo">
                <p>2BE Marketing Agency — وكالة نمو متكاملة. إحنا مش بنبيع بوستات، إحنا بنبني نمو. نشتغل بالبيانات والشفافية عشان نحقق نتائج حقيقية لعملائنا.</p>
            </div>
            <div class="footer-col">
                <h4>روابط سريعة</h4>
                <ul>
                    <li><a href="#about">من نحن</a></li>
                    <li><a href="#services">الخدمات</a></li>
                    <li><a href="#pricing">الباقات</a></li>
                    <li><a href="#catalog">الأسعار</a></li>
                    <li><a href="#contact">تواصل معانا</a></li>
                </ul>
            </div>
            <div class="footer-col">
                <h4>الخدمات</h4>
                <ul>
                    <li><a href="#services">Audit Hub</a></li>
                    <li><a href="#services">AI Content Engine</a></li>
                    <li><a href="#services">Smart Matrix</a></li>
                    <li><a href="#services">إدارة صفحات</a></li>
                    <li><a href="#services">براند شخصي</a></li>
                </ul>
            </div>
            <div class="footer-col">
                <h4>تواصل معانا</h4>
                <ul>
                    <li><a href="https://wa.me/201279994490" target="_blank">واتساب: 0127 999 4490</a></li>
                    <li><a href="#">مصر</a></li>
                    <li><a href="#contact">استشارة مجانية</a></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <p>2026 2BE Marketing Agency. جميع الحقوق محفوظة.</p>
            <div class="footer-social">
                <a href="#" title="Instagram"><i class="fab fa-instagram"></i></a>
                <a href="#" title="Facebook"><i class="fab fa-facebook-f"></i></a>
                <a href="#" title="LinkedIn"><i class="fab fa-linkedin-in"></i></a>
                <a href="#" title="TikTok"><i class="fab fa-tiktok"></i></a>
            </div>
        </div>
    </footer>

    <!-- Floating WhatsApp -->
    <a href="https://wa.me/201279994490" class="float-whatsapp" target="_blank" title="تواصل على واتساب">
        <i class="fab fa-whatsapp"></i>
    </a>

    <script>
        // Navbar scroll effect
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Mobile menu toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const navLinks = document.getElementById('navLinks');
        mobileMenuBtn.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Close mobile menu on link click
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
            });
        });

        // Scroll reveal animation
        const revealElements = document.querySelectorAll('.reveal');
        const revealObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

        revealElements.forEach(el => revealObserver.observe(el));

        // Form submission handler
        function handleSubmit(e) {
            e.preventDefault();
            const form = e.target;
            const formData = new FormData(form);
            const data = Object.fromEntries(formData.entries());

            // Build WhatsApp message
            let message = "*طلب استشارة جديد من 2BE Marketing Agency*%0A%0A";
            message += "*الاسم:* " + (data.fullName || "غير محدد") + "%0A";
            message += "*رقم الواتساب:* " + (data.phone || "غير محدد") + "%0A";
            message += "*البراند:* " + (data.brandName || "غير محدد") + "%0A";
            message += "*نوع النشاط:* " + (data.businessType || "غير محدد") + "%0A";
            message += "*لينك الصفحات:* " + (data.pageLink || "غير محدد") + "%0A";
            message += "*الخدمة المطلوبة:* " + (data.serviceNeeded || "غير محدد") + "%0A";
            message += "*الميزانية:* " + (data.budget || "غير محدد") + "%0A";
            message += "*التفاصيل:* " + (data.message || "غير محدد") + "%0A";

            const whatsappUrl = "https://wa.me/201279994490?text=" + message;
            window.open(whatsappUrl, '_blank');
        }

        // Smooth scroll for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });

        // Add animation delay to method cards
        document.querySelectorAll('.method-card').forEach((card, index) => {
            card.style.transitionDelay = (index * 0.1) + 's';
        });

        // Add animation delay to service cards
        document.querySelectorAll('.service-card').forEach((card, index) => {
            card.style.transitionDelay = (index * 0.1) + 's';
        });

        // Add animation delay to catalog items
        document.querySelectorAll('.catalog-item').forEach((item, index) => {
            item.style.transitionDelay = (index * 0.05) + 's';
        });
    </script>
</body>
</html>
