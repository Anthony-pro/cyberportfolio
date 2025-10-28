# ⚡ QUICK START GUIDE

## 🚀 Déploiement en 5 Minutes

### Étape 1: Personnalisez Vos Infos (2 min)

Ouvrez `index.html` et remplacez :

```html
<!-- Ligne ~70 environ -->
[Email] → votre.email@example.com
[Phone Number] → +230 XXXX XXXX
[LinkedIn Profile] → linkedin.com/in/votre-profil
https://linkedin.com/in/anthony-salomon → VOTRE URL LinkedIn
https://github.com/anthonysalomon → VOTRE URL GitHub
anthony.salomon@email.com → VOTRE EMAIL
```

### Étape 2: Ajoutez Votre Photo (30 sec)

Dans `index.html`, section `.profile-placeholder` (ligne ~110), remplacez par :

```html
<div class="profile-placeholder">
    <img src="votre-photo.jpg" alt="Anthony Salomon" style="width: 100%; height: 100%; object-fit: cover; border-radius: 15px;">
</div>
```

### Étape 3: Ajoutez Votre CV (30 sec)

1. Renommez votre CV : `CV_Anthony_Salomon_IT_Security_Operations_Lead.pdf`
2. Placez-le dans le dossier `portfolio/`

### Étape 4: Déployez sur Vercel (2 min)

**Option A - Via GitHub (Recommandé)** :

```bash
# 1. Push sur GitHub
git init
git add .
git commit -m "Portfolio Anthony Salomon"
git remote add origin https://github.com/VOTRE_USERNAME/portfolio.git
git push -u origin main

# 2. Allez sur vercel.com
# 3. Cliquez "New Project"
# 4. Importez votre repo
# 5. Cliquez "Deploy"
```

**Option B - Direct** :

```bash
# Installez Vercel CLI
npm install -g vercel

# Déployez
cd portfolio
vercel --prod
```

### Étape 5: Générez Votre QR Code (1 min)

1. Allez sur https://www.qr-code-generator.com
2. Entrez votre URL Vercel : `https://VOTRE_URL.vercel.app`
3. Téléchargez en haute résolution
4. Sauvegardez dans le dossier `portfolio/`

---

## ✅ C'est Tout !

Votre portfolio est en ligne : `https://VOTRE_URL.vercel.app`

### Prochaines Étapes :

1. ✅ Partagez sur LinkedIn
2. ✅ Mettez à jour votre CV avec le lien
3. ✅ Imprimez vos cartes de visite
4. ✅ Commencez à postuler !

---

## 🆘 Besoin d'Aide ?

- 📖 Guide complet : [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)
- 📧 Templates emails : [EMAIL_TEMPLATES.md](EMAIL_TEMPLATES.md)
- 🔧 Troubleshooting : Voir section dans DEPLOYMENT_GUIDE.md

---

## 📝 Personnalisation Avancée (Optionnel)

### Changer les Couleurs :

Dans `style.css` (ligne 5-10) :

```css
:root {
    --primary-color: #00d4ff;  /* Bleu principal */
    --secondary-color: #0099ff; /* Bleu secondaire */
    --accent-color: #00ffaa;    /* Vert accent */
}
```

### Ajouter Google Analytics :

Dans `index.html`, avant `</head>` :

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Domaine Personnalisé :

1. Achetez un domaine (ex: anthonysalomon.me sur Namecheap)
2. Dans Vercel : Settings > Domains > Add Domain
3. Suivez les instructions DNS

---

## 🎨 Fichiers Inclus

```
portfolio/
├── index.html              ← Page principale ⭐
├── style.css               ← Styles
├── script.js               ← Interactivité
├── business-card.html      ← Carte de visite
├── README.md               ← Pour GitHub
├── EMAIL_TEMPLATES.md      ← 6 templates d'emails
├── DEPLOYMENT_GUIDE.md     ← Guide complet
├── QUICK_START.md          ← Ce fichier
├── vercel.json             ← Config Vercel
└── .gitignore              ← Git config
```

---

## 🎯 Checklist Minimale

Avant de déployer, vérifiez :

- [ ] Nom, email, téléphone mis à jour
- [ ] LinkedIn et GitHub URLs corrects
- [ ] Photo de profil ajoutée
- [ ] CV PDF dans le dossier
- [ ] Testé localement (ouvrir index.html)
- [ ] Git commit & push
- [ ] Déployé sur Vercel
- [ ] QR code généré

---

**Temps total : 5-10 minutes maximum ! 🚀**

**Bon lancement ! 🎉**
