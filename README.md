<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bibliothèque Interactive d'Accords et Triades de Guitare</title>
    <!-- Bibliothèque légère pour générer le QR Code -->
    <script src="https://cloudflare.com"></script>
    <style>
        :root {
            --bg: #0f172a;
            --card: #1e293b;
            --text: #f8fafc;
            --muted: #94a3b8;
            --accent: #f59e0b;
            --accent-hover: #d97706;
            --border: #334155;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
            padding: 2rem 1rem;
        }
        .container {
            max-width: 900px;
            margin: 0 auto;
        }
        header {
            text-align: center;
            padding: 3rem 1.5rem;
            background: linear-gradient(145deg, #1e293b, #0f172a);
            border: 1px solid var(--border);
            border-radius: 16px;
            margin-bottom: 2rem;
        }
        header h1 {
            font-size: 2.2rem;
            margin-bottom: 0.75rem;
            color: #fff;
        }
        header p {
            color: var(--muted);
            font-size: 1.1rem;
            max-width: 650px;
            margin: 0 auto 1.5rem auto;
        }
        .btn {
            display: inline-block;
            background-color: var(--accent);
            color: #0f172a;
            font-weight: 700;
            padding: 0.85rem 1.75rem;
            border-radius: 8px;
            text-decoration: none;
            transition: background 0.2s, transform 0.1s;
        }
        .btn:hover {
            background-color: var(--accent-hover);
            transform: translateY(-2px);
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 1.25rem;
            margin-bottom: 2.5rem;
        }
        .card {
            background-color: var(--card);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 1.5rem;
        }
        .card h3 {
            font-size: 1.15rem;
            margin-bottom: 0.5rem;
            color: var(--accent);
        }
        .card p {
            color: var(--muted);
            font-size: 0.95rem;
        }
        .qr-section {
            background-color: var(--card);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 2rem;
            text-align: center;
        }
        .qr-section h2 {
            margin-bottom: 0.5rem;
        }
        .qr-section p {
            color: var(--muted);
            margin-bottom: 1.5rem;
            font-size: 0.95rem;
        }
        #qrcode-box {
            background: #ffffff;
            padding: 16px;
            border-radius: 12px;
            display: inline-block;
            margin-bottom: 1.25rem;
        }
        .url-input-group {
            max-width: 500px;
            margin: 0 auto;
            display: flex;
            gap: 0.5rem;
            flex-wrap: wrap;
            justify-content: center;
        }
        input[type="text"] {
            flex: 1;
            min-width: 220px;
            padding: 0.65rem 1rem;
            border-radius: 8px;
            border: 1px solid var(--border);
            background: var(--bg);
            color: var(--text);
            font-size: 0.9rem;
        }
        button.secondary {
            background: var(--border);
            color: var(--text);
            border: none;
            padding: 0.65rem 1.2rem;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
        }
        button.secondary:hover { background: #475569; }
        footer {
            text-align: center;
            margin-top: 2.5rem;
            color: var(--muted);
            font-size: 0.85rem;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>🎸 Bibliothèque Interactive d'Accords & Triades</h1>
        <p>Un outil complet pour guitaristes : explorez les intervalles, renversements, gammes, suites d'accords et créez vos propres tablatures directement depuis votre navigateur.</p>
        <!-- Remplacez le href ci-dessous par le lien direct vers votre application -->
        <a href="VOTRE_LIEN_GITHUB_PAGES" id="app-link" class="btn" target="_blank">🚀 Ouvrir l'application</a>
    </header>

    <div class="grid">
        <div class="card">
            <h3>📚 Bibliothèque & Triades</h3>
            <p>Visualisez les accords complets, triades et renversements par groupe de cordes avec affichage des notes et intervalles (R, 3, 5, 7, 9, 11, 13).</p>
        </div>
        <div class="card">
            <h3>🎼 Progressions & Tablature</h3>
            <p>Composez vos suites d'accords, écoutez le rendu audio (BPM réglable) et générez automatiquement la tablature en arpèges ou accords plaqués.</p>
        </div>
        <div class="card">
            <h3>🎶 Gammes sur le manche</h3>
            <p>Affichez les degrés ou les notes jusqu'à 22 cases, écoutez chaque note au clic et exportez vos planches en PDF, SVG ou PNG.</p>
        </div>
        <div class="card">
            <h3>🎹 Suites d'accords</h3>
            <p>Générez des progressions harmoniques en majeur ou mineur (triades ou septièmes) et envoyez-les directement vers l'éditeur de tablatures.</p>
        </div>
        <div class="card">
            <h3>✍ Éditeur de tablature</h3>
            <p>Cliquez directement sur le manche interactif (accordage standard Mi-La-Ré-Sol-Si-Mi) en choisissant la mesure et la durée des notes.</p>
        </div>
        <div class="card">
            <h3>💾 Export & Sauvegarde</h3>
            <p>Sauvegardez vos progressions en local ou exportez vos travaux aux formats JSON, TXT, SVG, PNG et PDF prêts à imprimer.</p>
        </div>
    </div>

    <section class="qr-section">
        <h2>📱 Accès rapide sur mobile / tablette</h2>
        <p>Scannez ce QR Code pour ouvrir l'outil sur votre téléphone ou partagez-le facilement.</p>
        <div id="qrcode-box">
            <div id="qrcode"></div>
        </div>
        <div class="url-input-group">
            <input type="text" id="url-input" placeholder="Collez l'URL de votre page GitHub ici...">
            <button class="secondary" onclick="updateQR()">Actualiser le QR</button>
        </div>
    </section>

    <footer>
        Hébergé sur GitHub Pages • Projet open-source pour guitaristes
    </footer>
</div>

<script>
    // URL par défaut : remplacez par le lien exact de votre application si différent de cette page
    const defaultAppUrl = "VOTRE_LIEN_GITHUB_PAGES";
    const activeUrl = (defaultAppUrl !== "VOTRE_LIEN_GITHUB_PAGES") ? defaultAppUrl : window.location.href;

    document.getElementById("url-input").value = activeUrl;
    document.getElementById("app-link").href = activeUrl;

    const qrContainer = document.getElementById("qrcode");
    let qr = new QRCode(qrContainer, {
        text: activeUrl,
        width: 180,
        height: 180,
        colorDark: "#0f172a",
        colorLight: "#ffffff",
        correctLevel: QRCode.CorrectLevel.H
    });

    function updateQR() {
        const newUrl = document.getElementById("url-input").value.trim();
        if (!newUrl) return;
        qrContainer.innerHTML = "";
        qr = new QRCode(qrContainer, {
            text: newUrl,
            width: 180,
            height: 180,
            colorDark: "#0f172a",
            colorLight: "#ffffff",
            correctLevel: QRCode.CorrectLevel.H
        });
        document.getElementById("app-link").href = newUrl;
    }
</script>

</body>
</html>
