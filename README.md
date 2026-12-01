# 📰🌍 News radar — by Gidi

**News radar** è una web app **single-file** (un solo `index.html`, zero installazioni, zero chiavi API) progettata per leggere le ultime notizie, esplorarle su una **mappa mondiale interattiva** e accedere rapidamente ai **servizi locali utili** intorno a te.

---

## ✨ Funzionalità principali

### 📰 1. Aggregatore Notizie
- **Fonti predefinite** italiane e internazionali (ANSA Cronaca/Mondo/Tech, Il Post, Euronews IT, BBC World).
- **Aggiunta rapida di siti e feed RSS** tramite il pulsante `+` (supporta sia URL RSS diretti sia semplici domini come `repubblica.it`, oltre a fonti consigliate con 1 tap).
- **Argomenti personalizzabili**: filtra per Tecnologia, AI, Economia, Scienza, Esteri, Sport o crea i tuoi filtri tematici.
- **Ricerca istantanea**, **articoli salvati** nei preferiti (`⭐ Salvate`), condivisione rapida e cache locale.

### 🌍 2. Mappa Mondiale Geolocalizzata
- **Geolocalizzazione automatica** delle notizie in base alle località citate nei titoli e nelle descrizioni.
- **Nessuna API key richiesta**: usa mappe gratuite **Esri** (Dark Gray / World Street) con failover automatico su **OpenStreetMap France**, **OpenStreetMap Standard** e **OpenTopoMap**, più pulsante **`🗺️ Stile`** per cambiare mappa al volo.
- Filtri per area (**Tutte**, **Italia**, **Europa**, **Resto del Mondo**), zoom rapido Italia/Mondo e pannello a comparsa con le notizie di ciascuna località.

### 📍 3. Sezione Locale (Servizi a Catena)
Imposta la tua posizione via **GPS** oppure cercando manualmente un comune/indirizzo, scegliendo il raggio di ricerca (**10 / 20 / 30 km**):
1. **⚠️ Allerte Locali**: meteo in tempo reale, qualità dell'aria (Open-Meteo), terremoti recenti entro 100 km (INGV), segnalazioni locali e accesso rapido al bollettino della Protezione Civile.
2. **⛽ Carburante più Basso**: ricerca dei distributori più economici per **Benzina, Gasolio, GPL e Metano** (con filtro *Solo Self-Service*) tramite dati ufficiali **MIMIT Osservaprezzi** e fallback OpenStreetMap.
3. **🏛️ Luoghi di Interesse**: musei, monumenti, castelli, natura e voci enciclopediche vicine tramite **Wikipedia Geosearch** e **OpenStreetMap**.
4. **🏥 Edifici Utili Vicini**: ospedali, farmacie, forze dell'ordine, poste, banche/ATM, stazioni, supermercati e colonnine di ricarica EV con indicazioni stradali e chiamata rapida.

### 🎨 Interfaccia & Extra
- **Splash screen animato** *"News radar by Gidi"* (chiudibile anche subito con un tocco/clic).
- **Tema Scuro / Chiaro** commutabile dall'header.
- **Mobile-first & PWA-friendly**: utilizzabile comodamente da smartphone e desktop senza alcun backend.

---

## 🚀 Come usarlo

### Opzione 1 — GitHub Pages (consigliato)
1. Carica `index.html` e questo `README.md` nel tuo repository GitHub.
2. Vai in **Settings → Pages**.
3. In **Build and deployment**, scegli **Deploy from a branch**, seleziona il branch `main` (cartella `/root`) e salva.
4. Dopo qualche istante l'app sarà raggiungibile online all'indirizzo `https://<tuo-username>.github.io/<nome-repo>/` (e su smartphone potrai aggiungerla alla schermata Home!).

### Opzione 2 — Uso locale
- Apri direttamente il file `index.html` nel browser, oppure avvia un piccolo server locale:
  ```bash
  python3 -m http.server 8000
  ```
  e visita `http://localhost:8000`.

---

## 🌐 Fonti dati e servizi utilizzati

News radar utilizza esclusivamente servizi gratuiti e Open Data:
- **Mappe**: [Leaflet](https://leafletjs.com/), Esri ArcGIS Online, [OpenStreetMap](https://www.openstreetmap.org/), OpenTopoMap
- **Meteo & Qualità Aria**: [Open-Meteo](https://open-meteo.com/)
- **Terremoti**: [INGV](https://www.ingv.it/)
- **Prezzi Carburanti**: [Osservaprezzi Carburanti — MIMIT](https://carburanti.mise.gov.it/)
- **Luoghi & Servizi Vicini**: [Wikipedia](https://it.wikipedia.org/), [Overpass API](https://overpass-api.de/) / [Nominatim](https://nominatim.org/)

> **Nota tecnica**: trattandosi di un'app 100% lato client (senza server backend), alcune chiamate RSS o ai dati MIMIT passano attraverso proxy CORS pubblici gratuiti. Se un proxy risultasse temporaneamente occupato, l'app attiva automaticamente i relativi fallback.

---

## 📄 Licenza

Questo progetto è distribuito gratuitamente come software open source. Consulta il file `LICENSE` nel repository per i dettagli.

---

Realizzato con passione **by Gidi**.
