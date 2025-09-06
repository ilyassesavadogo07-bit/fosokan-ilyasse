<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fasokan - Plateforme Culturelle Burkinabè</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        :root {
            --burkina-red: #E31E24; --burkina-yellow: #FFD700; --burkina-green: #00B04F;
            --dark-bg: #1a1a1a; --card-bg: #2d2d2d; --text-light: #ffffff;
            --text-gray: #cccccc; --accent: #ff6b35;
        }
        body { font-family: 'Segoe UI', sans-serif; background: linear-gradient(135deg, var(--dark-bg) 0%, #2d1b1b 100%); color: var(--text-light); min-height: 100vh; }
        .header { background: linear-gradient(135deg, var(--burkina-red) 0%, var(--burkina-yellow) 50%, var(--burkina-green) 100%); padding: 1rem 0; position: sticky; top: 0; z-index: 100; box-shadow: 0 4px 20px rgba(0,0,0,0.3); }
        .nav-container { max-width: 1200px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; padding: 0 2rem; }
        .logo { font-size: 2rem; font-weight: bold; color: white; text-shadow: 2px 2px 4px rgba(0,0,0,0.5); }
        .hero-section { text-align: center; padding: 4rem 2rem; background: linear-gradient(45deg, rgba(227,30,36,0.1) 0%, rgba(255,215,0,0.1) 50%, rgba(0,176,79,0.1) 100%); border-radius: 20px; margin: 2rem; }
        .hero-title { font-size: 3rem; margin-bottom: 1rem; background: linear-gradient(45deg, var(--burkina-red), var(--burkina-yellow), var(--burkina-green)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
        .hero-subtitle { font-size: 1.2rem; color: var(--text-gray); margin-bottom: 2rem; }
        .btn { padding: 1rem 2rem; border: none; border-radius: 50px; font-weight: bold; cursor: pointer; transition: all 0.3s ease; text-decoration: none; display: inline-block; margin: 0.5rem; }
        .btn-primary { background: linear-gradient(45deg, var(--burkina-red), var(--accent)); color: white; }
        .btn:hover { transform: translateY(-3px); box-shadow: 0 10px 25px rgba(227,30,36,0.3); }
        .cards-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; margin: 2rem; }
        .card { background: var(--card-bg); padding: 2rem; border-radius: 15px; box-shadow: 0 8px 25px rgba(0,0,0,0.3); transition: all 0.3s ease; border-left: 4px solid var(--burkina-red); }
        .card:hover { transform: translateY(-5px); box-shadow: 0 15px 40px rgba(227,30,36,0.2); }
        .card-title { font-size: 1.5rem; margin-bottom: 1rem; color: var(--burkina-yellow); }
        .price { font-size: 2.5rem; font-weight: bold; color: var(--burkina-green); margin: 1rem 0; text-align: center; }
        .contact-info { background: var(--card-bg); padding: 3rem; border-radius: 20px; margin: 3rem 2rem; text-align: center; }
        .contact-numbers { font-size: 1.5rem; font-weight: bold; margin: 2rem 0; color: var(--burkina-yellow); }
        .footer { background: var(--dark-bg); padding: 3rem 0; margin-top: 4rem; text-align: center; border-top: 3px solid var(--burkina-yellow); }
        @media (max-width: 768px) { .hero-title { font-size: 2rem; } .cards-grid { grid-template-columns: 1fr; margin: 1rem; } }
    </style>
</head>
<body>
    <header class="header">
        <div class="nav-container">
            <div class="logo">🇧🇫 FASOKAN</div>
        </div>
    </header>

    <div class="hero-section">
        <h1 class="hero-title">Culture Burkinabè en Lumière</h1>
        <p class="hero-subtitle">Plateforme dédiée à la promotion des compagnies théâtrales et associations culturelles du Burkina Faso</p>
        <a href="#contact" class="btn btn-primary">Découvrir la Plateforme</a>
    </div>

    <div class="cards-grid">
        <div class="card">
            <h3 class="card-title">🎭 Compagnies Théâtrales</h3>
            <div class="price">15.000 FCFA</div>
            <p>Abonnement annuel pour promouvoir vos spectacles, gérer vos programmes et toucher un public plus large à travers le Burkina Faso et le monde entier.</p>
        </div>
        <div class="card">
            <h3 class="card-title">🏛️ Associations Culturelles</h3>
            <div class="price">10.000 FCFA</div>
            <p>Abonnement annuel pour les associations culturelles désireuses de partager leur passion, leurs événements et leurs activités avec la communauté burkinabè.</p>
        </div>
        <div class="card">
            <h3 class="card-title">👤 Artistes Particuliers</h3>
            <div class="price">10.000 FCFA</div>
            <p>Abonnement annuel pour les artistes individuels qui souhaitent présenter leurs créations, talents et se connecter avec d'autres passionnés de culture.</p>
        </div>
    </div>

    <div id="contact" class="contact-info">
        <h2 style="color: var(--burkina-yellow); margin-bottom: 2rem;">Rejoignez FASOKAN Aujourd'hui !</h2>
        <p style="margin-bottom: 2rem; font-size: 1.1rem;">
            Faites partie de la révolution numérique de la culture burkinabè. 
            Inscrivez-vous dès maintenant et donnez une visibilité internationale à vos créations !
        </p>
        <div class="contact-numbers">
            📱 Wave & Orange Money: 74 20 06 18<br>
            📧 Contact: ilyassesavadogo07@gmail.com
        </div>
        <p style="color: var(--text-gray); margin-top: 2rem;">
            <strong>Instructions:</strong><br>
            1. Effectuez votre paiement via Wave ou Orange Money<br>
            2. Envoyez-nous le numéro de transaction par WhatsApp ou email<br>
            3. Recevez vos identifiants d'accès dans les 24h<br>
            4. Commencez à promouvoir vos événements !
        </p>
        <a href="mailto:ilyassesavadogo07@gmail.com?subject=Inscription FASOKAN&body=Bonjour, je souhaite m'inscrire sur FASOKAN. Type d'abonnement souhaité: [Compagnie/Association/Particulier]. Numéro de transaction: [Votre numéro]" class="btn btn-primary" style="margin-top: 2rem;">
            S'inscrire Maintenant
        </a>
    </div>

    <footer class="footer">
        <h3>🇧🇫 FASOKAN - Culture Burkinabè</h3>
        <p>Plateforme dédiée à la promotion de nos richesses culturelles</p>
        <p style="margin-top: 1rem; color: var(--text-gray);">
            📱 74 20 06 18 | 📧 ilyassesavadogo07@gmail.com<br>
            Fait avec ❤️ pour le Burkina Faso
        </p>
    </footer>

    <script>
        console.log('🎭 FASOKAN - Plateforme Culturelle Burkinabè');
        console.log('📧 Admin: ilyassesavadogo07@gmail.com');
        console.log('📱 Paiements: 74 20 06 18');
        
        // Smooth scroll pour les liens d'ancrage
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
        
        // Animation au scroll
        window.addEventListener('scroll', () => {
            const cards = document.querySelectorAll('.card');
            cards.forEach(card => {
                const cardTop = card.getBoundingClientRect().top;
                if (cardTop < window.innerHeight - 100) {
                    card.style.opacity = '1';
                    card.style.transform = 'translateY(0)';
                }
            });
        });
    </script>
</body>
</html>
