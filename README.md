# Malta Blog Automation — Deploy su Vercel

## Struttura progetto
```
malta-blog-app/
├── api/
│   ├── generate.js   ← Proxy per Claude AI
│   └── publish.js    ← Proxy per Make.com webhook
├── public/
│   └── index.html    ← App web completa
├── vercel.json       ← Configurazione Vercel
└── package.json
```

## Deploy su Vercel (gratis, ~3 minuti)

### 1. Crea account GitHub
Vai su github.com → Sign up (gratis)

### 2. Crea repository
- Clicca "+" → "New repository"
- Nome: `malta-blog-automation`
- Clicca "Create repository"
- Carica tutti i file di questa cartella

### 3. Collega a Vercel
- Vai su vercel.com → Sign up con GitHub
- "Add New Project" → seleziona `malta-blog-automation`
- Clicca "Deploy"

### 4. Aggiungi variabile ambiente
In Vercel → Settings → Environment Variables:
- Nome: `CLAUDE_API_KEY`
- Valore: la tua API key di Anthropic

### 5. Usa l'app
Vercel ti darà un URL tipo: `https://malta-blog-automation.vercel.app`
Aprilo nel browser e funziona senza CORS!

## Note
- Il webhook Make.com è già configurato nel file api/publish.js
- La chiave API Make è già configurata
- Basta aggiungere solo la CLAUDE_API_KEY nelle variabili Vercel
