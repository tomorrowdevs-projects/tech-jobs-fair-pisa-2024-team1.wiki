# App Web per la Gestione delle Aree Verdi - Documentazione Tecnica

## Indice
1. [Panoramica del Progetto](#panoramica-del-progetto)
2. [Analisi del Team](#analisi-del-team)
3. [Design dell'Architettura](#design-dellarchitettura)
4. [Giustificazione Stack Tecnico](#giustificazione-stack-tecnico)
5. [Design del Sistema](#design-del-sistema)
6. [Modelli di Dati](#modelli-di-dati)
7. [Piano di Implementazione](#piano-di-implementazione)
8. [Valutazione dei Rischi](#valutazione-dei-rischi)

## 1. Panoramica del Progetto

### 1.1 Scopo
Un'applicazione web per la gestione e il monitoraggio degli alberi e delle aree verdi urbane, che permette sia agli amministratori che ai cittadini di partecipare alla gestione delle foreste urbane attraverso un sistema di mappatura interattivo.

### 1.2 Caratteristiche Principali
- Visualizzazione interattiva della mappa delle aree verdi e degli alberi
- Gestione delle informazioni dettagliate degli alberi
- Sistema di segnalazione utente con caricamento foto e coordinate GPS
- Monitoraggio dello stato di salute degli alberi
- Dashboard amministrativa per la gestione della manutenzione

## 2. Analisi del Team

### 2.1 Composizione del Team e Punti di Forza
```
Team Frontend:
- Davide: ReactJS, TailwindCSS
- Omar: ReactJS, TailwindCSS
- Alice: JavaScript, ReactJS, Bootstrap

Team Backend:
- Rosa: Java, Spring, Database
- Gianpiero: PHP, Laravel, Database
- Michele: Full-stack (.NET, PHP, Angular, React, DB)

Supporto:
- Eduardo: Python, LaTeX, Markdown, C/C++
```

### 2.2 Struttura del Team
In base alla distribuzione delle competenze, raccomandiamo:
- Sviluppo Frontend: Davide (Lead), Omar, Alice
- Sviluppo Backend: Gianpiero (Lead), Rosa, Michele
- Documentazione & Supporto: Eduardo
- Supporto Full-stack: Michele (ponte tra i team)

## 3. Design dell'Architettura

```mermaid
graph TB
    subgraph Client
        A[Frontend React] --> B[Gestione Stato]
        B --> C[Layer Servizi API]
    end
    
    subgraph Server
        D[API Laravel] --> E[Controller]
        E --> F[Servizi]
        F --> G[Modelli]
        G --> H[(Database)]
    end
    
    C --> D
    
    subgraph Servizi Esterni
        I[Servizio Mappe]
        J[Storage File]
    end
    
    A --> I
    D --> J
```

3.1 Architettura Frontend

```mermaid
graph TD
    A[Componente App] --> B[Container Mappa]
    A --> C[Navigazione]
    A --> D[Container Auth]
    
    B --> E[VisualizzzazioneMappa]
    B --> F[MarcatoriAlberi]
    B --> G[PoligoniArea]
    
    D --> H[Login]
    D --> I[Registrazione]
    
    subgraph Gestione Alberi
        J[ListaAlberi]
        K[DettagliAlbero]
        L[FormAlbero]
    end
    
    B --> J
    J --> K
    K --> L
```

## 4. Giustificazione Stack Tecnico
### 4.1 Frontend

React.js:
- Competenza del team (3 sviluppatori)
- Forte riutilizzabilità dei componenti
- Grande ecosistema per librerie di mappatura
- Eccellenti prestazioni per applicazioni interattive

TailwindCSS:
- Competenza del team (2 sviluppatori)
- Sviluppo UI rapido
- Responsività incorporata
- Curva di apprendimento bassa per altri membri del team

### 4.2 Backend

Laravel:
- Forte competenza del team (Gianpiero, Michele)
- Eccellente per sviluppo rapido API
- Autenticazione e autorizzazione integrate
- ORM potente per operazioni database
- Buona documentazione e supporto della community

### 4.3 Database

MySQL:
- Familiarità del team
- Forte supporto per dati spaziali
- Buona integrazione con Laravel
- Eccellente documentazione

## 5. Design del Sistema
### 5.1 Flusso dei Dati

```mermaid
sequenceDiagram
    participant U as Utente
    participant F as Frontend
    participant A as API
    participant DB as Database
    
    U->>F: Visualizza Mappa
    F->>A: Richiesta Aree
    A->>DB: Query Aree
    DB-->>A: Restituisce Aree
    A-->>F: Restituisce JSON
    F-->>U: Mostra Mappa
    
    U->>F: Seleziona Albero
    F->>A: Ottiene Dettagli Albero
    A->>DB: Query Albero
    DB-->>A: Restituisce Dati Albero
    A-->>F: Restituisce JSON
    F-->>U: Mostra Info Albero
```

## 6. Modelli di Dati
### 6.1 Schema Database

```mermaid
erDiagram
    AreaVerde ||--o{ Albero : contiene
    Albero ||--o{ Segnalazione : ha
    Utente ||--o{ Segnalazione : crea
    
    AreaVerde {
        int id
        string nome
        text descrizione
        float latitudine
        float longitudine
        float area
        timestamp creato_il
        timestamp aggiornato_il
    }
    
    Albero {
        int id
        int area_verde_id
        string specie
        float altezza
        string stato_salute
        float latitudine
        float longitudine
        timestamp piantato_il
        timestamp creato_il
        timestamp aggiornato_il
    }
    
    Segnalazione {
        int id
        int albero_id
        int utente_id
        string descrizione
        string url_foto
        string stato
        timestamp creato_il
    }
```

## 7. Piano di Implementazione
### 7.1 Fase 1 (Settimane 1-2)
- Configurazione ambiente di sviluppo
- Implementazione schema database
- Endpoint API di base
- Integrazione mappa

### 7.2 Fase 2 (Settimane 3-4)
- Autenticazione utenti
- Funzionalità gestione alberi
- Funzionalità gestione aree

### 7.3 Fase 3 (Settimane 5-6)
- Sistema di segnalazione
- Caricamento foto
- Integrazione GPS

### 7.4 Fase 4 (Settimane 7-8)
- Testing
- Correzione bug
- Ottimizzazione prestazioni
- Documentazione

## 8. Valutazione dei Rischi
### 8.1 Rischi Tecnici

Prestazioni della mappa con grandi dataset:
- Mitigazione: Implementare paginazione e caricamento lazy

Compatibilità dispositivi mobili:
- Mitigazione: Approccio mobile-first con TailwindCSS

Scalabilità storage foto:
- Mitigazione: Utilizzo servizio cloud storage con CDN

### 8.2 Rischi del Team

Livelli di esperienza backend diversi:
- Mitigazione: Sessioni di pair programming e condivisione conoscenze

Sfide di integrazione tra frontend e backend