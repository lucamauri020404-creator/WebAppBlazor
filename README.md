# WebAppBlazor - Cyberpunk Terminal App

Un'applicazione Full-Stack disaccoppiata (decoupled) che dimostra l'integrazione e la comunicazione sicura tra un backend in **ASP.NET Core Web API** e un frontend client-side in **Blazor WebAssembly Standalone**.

L'interfaccia grafica della sezione diagnostica è stata completamente riprogettata tramite *CSS Isolation*, traendo ispirazione dall'HUD oro/nero di *Deus Ex: Human Revolution* e dalle atmosfere sci-fi di *Cyberpunk*.

## Architettura e Caratteristiche Tecniche

### Backend (Web API)
- **Tecnologia:** ASP.NET Core
- **Funzionalità:** Esposizione di endpoint RESTful per l'invio di dati strutturati in formato JSON.
- **Sicurezza:** Implementazione e configurazione di policy **CORS (Cross-Origin Resource Sharing)** personalizzate per consentire lo scambio sicuro di risorse inter-dominio verso il client Blazor.

### Frontend (Blazor WebAssembly)
- **Tecnologia:** Blazor WebAssembly Standalone (Client-Side puro).
- **Comunicazione:** Consumazione asincrona delle API tramite `HttpClient` configurato su istanze dedicate.
- **UI/UX Custom:** Applicazione del pattern *CSS Isolation* sul componente `Weather.razor` per sovrascrivere lo stile standard aziendale, introducendo un tema hacker con effetti neon, font a spaziatura fissa e animazioni di glitch/hover.

## Come avviare il progetto

Per testare l'applicazione in locale su Visual Studio:

1. Fare click destro sulla **Soluzione** -> **Proprietà**.
2. Selezionare **Progetti di avvio multipli** (Multiple startup projects).
3. Impostare l'azione su **Avvia** (Start) sia per il progetto `WebAppBlazor` (API) sia per `WebAppBlazor.Client`.
4. Premere **Avvia** nella barra degli strumenti per l'esecuzione simultane