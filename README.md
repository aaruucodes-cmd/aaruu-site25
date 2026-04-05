# aaruu-site25
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ARYAN CODES - Template SALE! | Responsive Web Templates</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: system-ui, sans-serif; line-height: 1.6; color: #fff; background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%); overflow-x: hidden; }
        .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }
        /* Fixed Header */
        header { position: fixed; top: 0; width: 100%; background: rgba(10,10,10,0.95); backdrop-filter: blur(10px); z-index: 100; padding: 1rem 0; }
        nav { display: flex; justify-content: space-between; align-items: center; }
        .logo { font-size: 1.8rem; font-weight: 700; background: linear-gradient(45deg, #00ff88, #ff00ff); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .nav-links { display: flex; list-style: none; gap: 2rem; }
        .nav-links a { color: #fff; text-decoration: none; transition: color 0.3s; }
        .nav-links a:hover { color: #00ff88; }
        .hamburger { display: none; flex-direction: column; cursor: pointer; }
        .hamburger span { width: 25px; height: 3px; background: #fff; margin: 3px 0; transition: 0.3s; }
        /* Instagram Icon */
        .insta-icon { 
            position: fixed; bottom: 20px; right: 20px; width: 60px; height: 60px; background: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888); border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 2rem; cursor: pointer; box-shadow: 0 8px 25px rgba(244,148,51,0.4); transition: all 0.3s; z-index: 1000; color: #fff; text-decoration: none; }
        .insta-icon:hover { transform: scale(1.1); box-shadow: 0 12px 35px rgba(244,148,51,0.6); }
        /* Sale Banner */
        .sale-banner { background: linear-gradient(45deg, #ff0000, #ff4444); color: #fff; text-align: center; padding: 1rem; z-index: 99; position: relative; }
        .countdown { font-size: 1.5rem; font-weight: bold; margin: 0.5rem 0; }
        .countdown span { background: #000; padding: 0.5rem 1rem; border-radius: 10px; margin: 0 0.2rem; }
        .expired { opacity: 0.5; }
        /* Sections */
        section { padding: 120px 0 100px; min-height: 100vh; display: flex; align-items: center; }
        h1 { font-size: clamp(3rem, 8vw, 6rem); font-weight: 700; margin-bottom: 1rem; background: linear-gradient(45deg, #00ff88, #ff00ff); -webkit-background-clip: text; -webkit-text-fill-color: transparent; text-align: center; }
        h2 { font-size: clamp(2rem, 5vw, 3.5rem); text-align: center; margin-bottom: 4rem; opacity: 0.9; }
        p { font-size: 1.2rem; max-width: 600px; margin: 0 auto 2rem; text-align: center; opacity: 0.9; }
        .profile-photo { width: 150px; height: 150px; border-radius: 50%; background: linear-gradient(45deg, #00ff88, #ff00ff); margin: 2rem auto; display: flex; align-items: center; justify-content: center; font-size: 3rem; font-weight: 700; box-shadow: 0 10px 30px rgba(0,255,136,0.4); transition: all 0.3s; animation: float 3s ease-in-out infinite; }
        @keyframes float { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
        /* Buttons */
        .btn { display: inline-block; padding: 15px 40px; background: linear-gradient(45deg, #00ff88, #00cc66); color: #000; text-decoration: none; border-radius: 50px; font-weight: 600; transition: all 0.3s; box-shadow: 0 10px 30px rgba(0,255,136,0.3); margin: 0 1rem; }
        .btn:hover { transform: translateY(-5px); box-shadow: 0 15px 40px rgba(0,255,136,0.5); }
        .whatsapp-btn { background: #25D366; color: #fff !important; }
        /* Portfolio */
        .portfolio-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; margin-top: 2rem; }
        .portfolio-item { position: relative; border-radius: 20px; overflow: hidden; height: 350px; cursor: pointer; transition: transform 0.3s; background-size: cover; background-position: center; }
        .portfolio-item:hover { transform: scale(1.05); }
        .portfolio-overlay { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); z-index: 2; text-align: center; color: #fff; width: 90%; background: rgba(0,0,0,0.6); padding: 1rem; border-radius: 10px; }
        /* Sale Badge */
        .sale-badge { position: absolute; top: 15px; left: 15px; background: linear-gradient(45deg, #ff4444, #ff6666); color: #fff; padding: 0.8rem 1.2rem; border-radius: 25px; font-weight: bold; font-size: 1.1rem; z-index: 3; box-shadow: 0 5px 15px rgba(255,68,68,0.4); }
        .old-price { display: block; font-size: 0.8rem; opacity: 0.8; text-decoration: line-through; }
        /* Contact */
        .contact-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 2rem; margin-top: 3rem; }
        .contact-item { text-align: center; padding: 2rem; background: rgba(255,255,255,0.05); border-radius: 20px; }
        /* Responsive */
        @media (max-width: 768px) { .hamburger { display: flex; } .nav-links { position: fixed; left: -100%; top: 70px; flex-direction: column; background: #0a0a0a; width: 100%; transition: left 0.3s; padding: 2rem; } .nav-links.active { left: 0; } .portfolio-grid { grid-template-columns: 1fr; } .btn { display: block; margin: 1rem auto; } }
        @media (max-width: 480px) { section { padding: 100px 0 80px; } }
        /* Animations */
        @keyframes fadeInUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
        .fade-in { animation: fadeInUp 1s ease forwards; opacity: 0; }
    </style>
</head>
<body>
    <!-- Sale Banner -->
    <div class="sale-banner" id="saleBanner">
        <h3>🚀 FLASH SALE! HTML Templates 70% OFF</h3>
        <div class="countdown" id="countdown"></div>
    </div>

    <header>
        <nav class="container">
            <div class="logo">ARYAN CODES</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#portfolio">Templates</a></li>
                <li><a href="#contact">Buy Now</a></li>
            </ul>
            <div class="hamburger">
                <span></span><span></span><span></span>
            </div>
        </nav>
    </header>

    <!-- Instagram Icon -->
    <a href="https://www.instagram.com/aaruu_codes" class="insta-icon" target="_blank" title="@aaruu_codes">📸</a>

    <!-- Hero -->
    <section id="home" class="hero">
        <div class="container">
            <h1>Template Super SALE! 🔥</h1>
            <div class="profile-photo">AC</div>
            <p>Premium Responsive HTML Templates for Anniversaries, Birthdays, Festivals & Proposals. Instant Download!</p>
            <div>
                <a href="#portfolio" class="btn">View Templates</a>
                <a href="https://wa.me/917772075898" class="whatsapp-btn">Buy on WhatsApp</a>
            </div>
        </div>
    </section>

    <!-- Portfolio -->
    <section id="portfolio">
        <div class="container">
            <h2>Grab Your Template Now - LIMITED TIME!</h2>
            <p>Click to preview, DM Instagram to purchase instantly!</p>
            <div class="portfolio-grid">
                <div class="portfolio-item fade-in" onclick="window.open('templates/anniversary.html','_blank')" style="background: linear-gradient(45deg, #ee7752, #e73c7e);">
                    <div class="sale-badge">
                        ₹199<br><span class="old-price">was ₹799</span>
                    </div>
                    <div class="portfolio-overlay">
                        <h3>💕 Anniversary</h3>
                        <p>Romantic timeline, music player, floating hearts</p>
                    </div>
                </div>
                <div class="portfolio-item fade-in" onclick="window.open('templates/birthday-festival.html','_blank')" style="background: linear-gradient(45deg, #f093fb, #fa709a);">
                    <div class="sale-badge">
                        ₹299<br><span class="old-price">was ₹999</span>
                    </div>
                    <div class="portfolio-overlay">
                        <h3>🎂 Birthday / Festival</h3>
                        <p>Diwali Holi wishes, fireworks, cake, custom names</p>
                    </div>
                </div>
                <div class="portfolio-item fade-in" onclick="window.open('templates/love-proposal.html','_blank')" style="background: linear-gradient(45deg, #667eea, #764ba2);">
                    <div class="sale-badge">
                        ₹499<br><span class="old-price">was ₹999</span>
                    </div>
                    <div class="portfolio-overlay">
                        <h3>💖 Love Proposal</h3>
                        <p>Typing animation, heartbeat, confetti, yes/no modals</p>
                    </div>
                </div>
            </div>
            <div style="text-align: center; margin-top: 4rem;">
                <a href="https://wa.me/917772075898?text=Hi! I want the template" class="btn whatsapp-btn" style="font-size: 1.5rem; padding: 20px 50px;">📩 Order on WhatsApp Now</a>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section id="contact">
        <div class="container">
            <h2>Instant Purchase</h2>
            <p>Pay & get files immediately via WhatsApp/Email. Fully customizable!</p>
            <div class="contact-grid">
                <div class="contact-item fade-in">
                    <h3>📱 WhatsApp</h3>
                    <p>Fastest - Pay & Download</p>
                    <a href="https://wa.me/917772075898" class="btn whatsapp-btn">Chat Now</a>
                </div>
                <div class="contact-item fade-in">
                    <h3>📸 Instagram</h3>
                    <p>DM for demos & offers</p>
                    <a href="https://instagram.com/aaruu_codes" class="btn" target="_blank">Message @aaruu_codes</a>
                </div>
                <div class="contact-item fade-in">
                    <h3>✉️ Email</h3>
                    <p>aryanjaiswalji25@gmail.com</p>
                </div>
            </div>
        </div>
    </section>

    <footer style="background: rgba(0,0,0,0.8); text-align: center; padding: 2rem;">
        <p>&copy; 2025 ARYAN CODES | Flash Sale Active | <a href="#portfolio" style="color: #00ff88;">Templates ↑</a></p>
    </footer>

    <script>
        // Countdown (10 days)
        function updateCountdown() {
            let endTime = parseInt(localStorage.getItem('saleEnd') || (Date.now() + 10 * 24 * 60 * 60 * 1000));
            const distance = endTime - Date.now();
            const banner = document.getElementById('saleBanner');
            
            if (distance < 0) {
                banner.innerHTML = '<h3>SALE ENDED! Regular prices restored.</h3>';
                banner.classList.add('expired');
                return;
            }
            
            const days = Math.floor(distance / (86400000));
            const hours = Math.floor((distance % 86400000) / 3600000);
            const minutes = Math.floor((distance % 3600000) / 60000);
            const seconds = Math.floor((distance % 60000) / 1000);
            
            document.getElementById('countdown').innerHTML = `<span>${days}d</span> <span>${hours}h</span> <span>${minutes}m</span> <span>${seconds}s</span>`;
        }
        setInterval(updateCountdown, 1000);
        updateCountdown();

        // Mobile Menu
        document.querySelector('.hamburger').onclick = () => document.querySelector('.nav-links').classList.toggle('active');
        localStorage.saleEnd = Date.now() + 10 * 86400000; // Persist end time

        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(a => a.onclick = e => {
            e.preventDefault();
            document.querySelector(a.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
        });

        // Portfolio Hover Text - already in CSS
        // Smooth animations on load
        window.addEventListener('load', () => {
            document.querySelectorAll('.fade-in').forEach((el, index) => {
                el.style.animationDelay = `${index * 0.2}s`;
                el.style.opacity = '1';
            });
        });
    </script>
</body>
</html>
