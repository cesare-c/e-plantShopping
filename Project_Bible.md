# La Bibbia del Progetto: Paradise Nursery Shopping Application

Benvenuto nella guida definitiva per replicare e comprendere da zero l'applicazione **Paradise Nursery**. Questo documento ti guiderà passo-passo nella creazione del progetto in completa autonomia, analizzando l'architettura dei componenti, il funzionamento del design system e la gestione dello stato globale con **Redux Toolkit**.

---

## Indice
1. [Guida ai Concetti per Principianti (Glossario Semplificato)](#1-guida-ai-concetti-per-principianti-glossario-semplificato)
2. [Requisiti e Prerequisiti](#2-requisiti-e-prerequisiti)
3. [Architettura del Progetto e Flusso Dati](#3-architettura-del-progetto-e-flusso-dati)
4. [Configurazione Iniziale dell'Ambiente](#4-configurazione-iniziale-dellambiente)
5. [Gestione dello Stato Globale con Redux Toolkit](#5-gestione-dello-stato-globale-con-redux-toolkit)
6. [Sviluppo dei Componenti UI](#6-sviluppo-dei-componenti-ui)
7. [Analisi dei Flussi di Sincronizzazione dello Stato](#7-analisi-dei-flussi-di-sincronizzazione-dello-stato)
8. [Fase di Build e Deploy (GitHub Pages)](#8-fase-di-build-e-deploy-github-pages)
9. [Design System e Dettagli Stilistici (CSS)](#9-design-system-e-dettagli-stilistici-css)
10. [Risoluzione dei Problemi Comuni (Troubleshooting)](#10-risoluzione-dei-problemi-comuni-troubleshooting)
11. [Codice Completo dei File CSS (Styling)](#11-codice-completo-dei-file-css-styling)
12. [Checklist di Test Manuali e Collaudo (QA Guide)](#12-checklist-di-test-manuali-e-collaudo-qa-guide)
13. [Prontuario dei Comandi Git e Pubblicazione](#13-prontuario-dei-comandi-git-e-pubblicazione)
14. [Ottimizzazione SEO e Accessibilità (Semantic HTML & Accessibility)](#14-ottimizzazione-seo-e-accessibilita-semantic-html--accessibility)

---

## 1. Guida ai Concetti per Principianti (Glossario Semplificato)

Se stai muovendo i primi passi nello sviluppo web, ecco una spiegazione semplice di tutti i mattoncini fondamentali utilizzati in questo progetto:

### Cos'è il Frontend?
Immaginalo come la facciata di un negozio: le vetrine, il bancone e i prodotti esposti. Nel web, il **Frontend** è tutto ciò con cui l'utente interagisce visivamente (immagini, pulsanti, testi, moduli).

### Cos'è React?
È una libreria Javascript creata da Facebook che funziona come una scatola di **Lego**. Invece di scrivere una pagina web gigantesca tutta insieme, crei dei singoli blocchi riutilizzabili chiamati **Componenti** (ad esempio, un singolo pulsante, una card del prodotto, o la navbar). Poi li monti insieme per formare l'applicazione.

### I mattoni di React: Componenti, JSX, State e Props
- **Componenti (Components)**: Sono le funzioni Javascript che restituiscono elementi visivi. Ad esempio, `ProductList` è il componente che disegna l'intero catalogo.
- **JSX**: È il linguaggio usato in React. Assomiglia molto all'HTML, ma ti permette di inserire logica Javascript direttamente nel codice visivo (ad esempio, usare le parentesi graffe `{}` per inserire una variabile o mappare un elenco).
- **Stato (State)**: È la "memoria" a breve termine di un componente. Se una variabile cambia nello stato (ad esempio, se il carrello è aperto o chiuso con `showCart`), React aggiorna automaticamente lo schermo per mostrare il cambiamento.
- **Props**: Sono i dati di input che un componente genitore passa a un componente figlio. Pensa a loro come le opzioni di configurazione (ad esempio, passare al carrello la funzione per continuare a fare la spesa tramite `onContinueShopping`).

### I "Superpoteri" di React: I React Hooks (useState e useEffect)
Nelle vecchie versioni di React, i componenti erano scritti in modo complesso. Con l'introduzione dei **React Hooks**, i programmatori possono usare funzioni semplici dotate di superpoteri speciali. I due hook principali usati in questo progetto sono:

1. **`useState` (Lo Stato Variabile)**:
   - *Cos'è*: Immaginalo come una lavagna magica. Su questa lavagna puoi scrivere un dato (ad esempio, il valore `true` se il carrello deve essere mostrato, o `false` se deve rimanere nascosto).
   - *Il suo superpotere*: In Javascript classico, se cambi il valore di una variabile, la pagina web non cambia da sola: devi dire manualmente al browser di ridisegnare gli elementi. Con `useState`, non appena aggiorni il valore sulla lavagna magica usando la sua funzione di aggiornamento (es: `setShowCart(true)`), React **se ne accorge all'istante** e aggiorna lo schermo in tempo reale per mostrare la modifica.
   - *Nel nostro progetto*:
     - In `App.jsx`, usiamo `useState` per alternare la visibilità della Landing Page e del Catalogo.
     - In `ProductList.jsx`, lo usiamo con `addedToCart` per memorizzare quali piante sono state acquistate e disabilitare i pulsanti corrispondenti.

2. **`useEffect` (L'Assistente Automatico / La Sentinella)**:
   - *Cos'è*: Immaginalo come una sentinella che siede di fianco al tuo componente e vigila su una lista di elementi (chiamata "array di dipendenze").
   - *Il suo superpotere*: Puoi dare alla sentinella un compito specifico dicendo: *"Ogni volta che uno degli elementi che stai sorvegliando cambia, esegui subito questa azione"*.
   - *Nel nostro progetto*:
     - In `ProductList.jsx`, la sentinella `useEffect` sorveglia il carrello globale di Redux (`cart`).
     - Non appena l'utente aggiunge o rimuove una pianta, la sentinella lo nota ed esegue un ciclo per segnare quali piante sono rimaste nel carrello, aggiornando lo stato locale `addedToCart`. Questo garantisce che se l'utente rimuove una pianta dal carrello, il pulsante sul catalogo si riattivi all'istante!

### Cos'è Redux e Redux Toolkit?
Man mano che l'app cresce, passare le informazioni da un componente all'altro tramite le *Props* diventa noioso e disordinato (come passarsi un secchio d'acqua in una lunga catena umana).
- **Redux** risolve questo problema creando un **cervello globale unico (Store)** situato al di fuori dei componenti. Qualsiasi componente può leggere o aggiornare questo cervello direttamente.
- **Redux Toolkit (RTK)** è la versione moderna e semplificata di Redux, che riduce la quantità di codice da scrivere.

### Concetti chiave di Redux: Slice, Action e Reducer
- **Store**: La banca dati centrale della nostra applicazione.
- **Slice**: Una sezione specifica del nostro cervello globale. Nel nostro caso, abbiamo una slice dedicata interamente al carrello (`CartSlice`), che memorizza l'elenco dei prodotti scelti.
- **Action (Azione)**: Una notifica o comando che inviamo allo Store (es: *"Aggiungi una pianta"* o *"Rimuovi questo articolo"*).
- **Reducer**: La guida di istruzioni del cervello. Quando lo Store riceve un'azione, il reducer spiega esattamente come aggiornare lo stato (es: *"Se l'azione è 'aggiungi', inserisci la pianta nell'elenco o aumenta la sua quantità di 1"*).

### Cos'è Node.js, npm e Vite?
- **Node.js**: È l'ambiente che consente di eseguire codice Javascript direttamente sul computer (non solo all'interno del browser).
- **npm (Node Package Manager)**: È un immenso negozio digitale gratuito da cui scarichiamo pacchetti di codice già pronti scritti da altri programmatori (come Redux o Vite).
- **Vite**: È lo strumento ultra-veloce che prende tutti i nostri file di codice e li "impacchetta" e compila in un sito web pronto per essere visualizzato sul browser.

---

## 2. Requisiti e Prerequisiti
Per completare questo progetto in autonomia è richiesta familiarità con:
- **React**: Componenti funzionali, Props, e Hooks (`useState`, `useEffect`).
- **Redux Toolkit**: Concetti chiave quali Store, Slice, Action Creators e Reducer, assieme agli hook `useSelector` e `useDispatch` da `react-redux`.
- **CSS Vanilla**: Regole di posizionamento flexbox, griglie, transizioni e pseudo-classi.
- **Node.js** e **npm**: Gestione dei pacchetti e script terminale.

---

## 3. Architettura del Progetto e Flusso Dati

L'applicazione segue una struttura a componenti ed utilizza un archivio centralizzato (Redux Store) per la gestione del carrello.

### Diagramma delle Relazioni tra Componenti
```mermaid
graph TD
    main.jsx --> Provider[Redux Provider]
    Provider --> App.jsx
    App.jsx --> LandingPage[Landing Page & AboutUs.jsx]
    App.jsx --> ProductList.jsx
    ProductList.jsx --> Navbar[Navbar & Carrello Icon Count]
    ProductList.jsx --> CartItem.jsx
    
    ProductList.jsx -.->|Dispatche addItem| Store[Redux Store]
    CartItem.jsx -.->|Dispatche updateQuantity / removeItem| Store
    Store -.->|useSelector| ProductList.jsx
    Store -.->|useSelector| CartItem.jsx
```

### Struttura dei File nel Progetto
```text
e-plantShopping/
├── .eslintrc.cjs
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── AboutUs.css
    ├── AboutUs.jsx
    ├── App.css
    ├── App.jsx
    ├── CartItem.css
    ├── CartItem.jsx
    ├── CartSlice.jsx
    ├── index.css
    ├── main.jsx
    ├── ProductList.css
    ├── ProductList.jsx
    └── store.js
```

---

## 4. Configurazione Iniziale dell'Ambiente

### Passo 1: Inizializzare il Progetto React con Vite
Se crei il progetto da zero sul tuo PC, esegui nel terminale:
```bash
npm create vite@latest e-plantShopping -- --template react
cd e-plantShopping
```

### Passo 2: Installare le Dipendenze Necessarie
L'applicazione richiede Redux Toolkit e React-Redux per la gestione dello stato globale:
```bash
npm install @reduxjs/toolkit react-redux
```
Se desideri configurare il deploy su GitHub Pages:
```bash
npm install gh-pages --save-dev
```

### Passo 3: Creare o Sostituire il file `package.json`
Assicurati che il tuo file `package.json` contenga le dipendenze e gli script corretti per l'applicazione, in modo da poter installare tutti i pacchetti necessari in un colpo solo:

```json
{
  "name": "shoppingcart",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint . --ext js,jsx --report-unused-disable-directives --max-warnings 0",
    "preview": "vite build; vite preview --host"
  },
  "dependencies": {
    "@reduxjs/toolkit": "^2.2.3",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-redux": "^9.1.1"
  },
  "devDependencies": {
    "@types/react": "^18.2.66",
    "@types/react-dom": "^18.2.22",
    "@vitejs/plugin-react": "^4.2.1",
    "eslint": "^8.57.0",
    "eslint-plugin-react": "^7.34.1",
    "eslint-plugin-react-hooks": "^4.6.0",
    "eslint-plugin-react-refresh": "^0.4.6",
    "gh-pages": "^6.1.1",
    "vite": "^5.2.0"
  }
}

```

### Passo 4: Creare il File di Ingresso HTML (`index.html`)
Nella cartella radice del progetto, crea il file `index.html` per impostare il punto di ingresso dell'applicazione (dove React monterà i componenti sul tag `<div id="root"></div>`) ed impostare i tag di ottimizzazione per i motori di ricerca (SEO):

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>E-Plant</title>
    <meta name="keywords" content="Vite, React, plants, gardening, Air Purifying Plants, Aromatic Fragrant Plants, Insect Repellent Plants, Medicinal Plants, Low Maintenance Plants" /> <!-- Add meta keywords here -->

  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>

```

---

## 5. Gestione dello Stato Globale con Redux Toolkit

Redux Toolkit semplifica la gestione del carrello centralizzando le operazioni in una "Slice" (fetta di stato) e creando lo "Store".

### Passo 1: Definire la Slice del Carrello (`src/CartSlice.jsx`)
Crea il file [src/CartSlice.jsx](file:///d:/73%20CORSO%20IBM%20Developing%20Front-End%20Apps%20with%20React/final_project/src/CartSlice.jsx) e inserisci il seguente codice:

```javascript
import { createSlice } from '@reduxjs/toolkit';

export const CartSlice = createSlice({
  name: 'cart',
  initialState: {
    items: [], // Array di oggetti. Ogni oggetto: { name, image, cost, quantity }
  },
  reducers: {
    // Aggiunge un articolo. Se esiste già, ne incrementa la quantità di 1.
    addItem: (state, action) => {
      const { name, image, cost } = action.payload;
      const existingItem = state.items.find(item => item.name === name);
      if (existingItem) {
        existingItem.quantity++;
      } else {
        state.items.push({ name, image, cost, quantity: 1 });
      }
    },
    // Rimuove un articolo dal carrello in base al suo nome unico.
    removeItem: (state, action) => {
      state.items = state.items.filter(item => item.name !== action.payload);
    },
    // Aggiorna la quantità di un articolo specifico a un valore target.
    updateQuantity: (state, action) => {
      const { name, quantity } = action.payload;
      const itemToUpdate = state.items.find(item => item.name === name);
      if (itemToUpdate) {
        itemToUpdate.quantity = quantity;
      }
    },
  },
});

// Esporta gli Action Creator generati automaticamente per ogni reducer
export const { addItem, removeItem, updateQuantity } = CartSlice.actions;

// Esporta il reducer principale da inserire nello store
export default CartSlice.reducer;
```

### Passo 2: Configurare lo Store (`src/store.js`)
Crea il file `src/store.js` per registrare il reducer del carrello:

```javascript
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './CartSlice';

const store = configureStore({
  reducer: {
    cart: cartReducer, // Associa il reducer del carrello sotto la chiave 'cart' dello stato
  },
});

export default store;
```

### Passo 3: Collegare lo Store a React (`src/main.jsx`)
Nel file `src/main.jsx`, avvolgi il componente `<App />` nel `<Provider>` di `react-redux` passando lo store configurato:

```javascript
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'
import { Provider } from 'react-redux'
import store from './store.js'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </React.StrictMode>,
)
```

---

## 6. Sviluppo dei Componenti UI

### 5.1 Il Componente Principale (`src/App.jsx`)
Gestisce la transizione fra la Landing Page di benvenuto (con la descrizione aziendale in `AboutUs.jsx`) e la sezione del catalogo e carrello (`ProductList.jsx`).

```jsx
import React, { useState } from 'react';
import ProductList from './ProductList';
import './App.css';
import AboutUs from './AboutUs';

function App() {
  const [showProductList, setShowProductList] = useState(false);

  const handleGetStartedClick = () => {
    setShowProductList(true);
  };

  const handleHomeClick = () => {
    setShowProductList(false);
  };

  return (
    <div className="app-container">
      {/* Landing Page */}
      <div className={`landing-page ${showProductList ? 'fade-out' : ''}`}>
        <div className="background-image"></div>
        <div className="content">
          <div className="landing_content">
            <h1>Welcome To Paradise Nursery</h1>
            <div className="divider"></div>
            <p>Where Green Meets Serenity</p>
            <button className="get-started-button" onClick={handleGetStartedClick}>
              Get Started
            </button>
          </div>
          <div className="aboutus_container">
            <AboutUs />
          </div>
        </div>
      </div>

      {/* Product Listing Page & Cart */}
      <div className={`product-list-container ${showProductList ? 'visible' : ''}`}>
        <ProductList onHomeClick={handleHomeClick} />
      </div>
    </div>
  );
}

export default App;
```

### 5.2 Catalogo e Navigazione (`src/ProductList.jsx`)
Questo componente mostra l'elenco delle piante divise per categoria e include la navbar superiore.
Integra l'hook `useSelector` per ricavare in tempo reale il numero di elementi nel carrello e lo stato di acquisto di ogni singola pianta.

```jsx
import React, { useState, useEffect } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { addItem } from './CartSlice';
import './ProductList.css';
import CartItem from './CartItem';

function ProductList({ onHomeClick }) {
    const [showCart, setShowCart] = useState(false);
    const [showPlants, setShowPlants] = useState(false);
    const dispatch = useDispatch();
    const cart = useSelector(state => state.cart.items);
    
    // Stato locale per tenere traccia delle piante aggiunte e disattivare i relativi pulsanti
    const [addedToCart, setAddedToCart] = useState({});

    // Sincronizza lo stato locale addedToCart con lo Store globale di Redux.
    // In questo modo, se un utente elimina un elemento dal carrello, il pulsante nel catalogo si riattiva.
    useEffect(() => {
        const added = {};
        cart.forEach(item => {
            added[item.name] = true;
        });
        setAddedToCart(added);
    }, [cart]);

    const plantsArray = [
        {
            category: "Air Purifying Plants",
            plants: [
                {
                    name: "Snake Plant",
                    image: "https://cdn.pixabay.com/photo/2021/01/22/06/04/snake-plant-5939187_1280.jpg",
                    description: "Produces oxygen at night, improving air quality.",
                    cost: "$15"
                },
                {
                    name: "Spider Plant",
                    image: "https://cdn.pixabay.com/photo/2018/07/11/06/47/chlorophytum-3530413_1280.jpg",
                    description: "Filters formaldehyde and xylene from the air.",
                    cost: "$12"
                },
                {
                    name: "Peace Lily",
                    image: "https://cdn.pixabay.com/photo/2019/06/12/14/14/peace-lilies-4269365_1280.jpg",
                    description: "Removes mold spores and purifies the air.",
                    cost: "$18"
                }
            ]
        },
        {
            category: "Aromatic Fragrant Plants",
            plants: [
                {
                    name: "Lavender",
                    image: "https://images.unsplash.com/photo-1611909023032-2d6b3134ecba?q=80&w=1074&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D",
                    description: "Calming scent, used in aromatherapy.",
                    cost: "$20"
                },
                {
                    name: "Jasmine",
                    image: "https://images.unsplash.com/photo-1592729645009-b96d1e63d14b?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D",
                    description: "Sweet fragrance, promotes relaxation.",
                    cost: "$18"
                }
            ]
        }
    ];

    const handleAddToCart = (product) => {
        dispatch(addItem(product));
        setAddedToCart((prevState) => ({
            ...prevState,
            [product.name]: true,
        }));
    };

    // Somma la quantità di tutti i prodotti presenti nel carrello
    const calculateTotalQuantity = () => {
        return cart.reduce((total, item) => total + item.quantity, 0);
    };

    const handleHomeClick = (e) => {
        e.preventDefault();
        onHomeClick();
    };

    const handleCartClick = (e) => {
        e.preventDefault();
        setShowCart(true);
    };

    const handlePlantsClick = (e) => {
        e.preventDefault();
        setShowPlants(true);
        setShowCart(false); // Torna alla visualizzazione del catalogo
    };

    const handleContinueShopping = (e) => {
        e.preventDefault();
        setShowCart(false);
    };

    return (
        <div>
            {/* Navbar superiore */}
            <div className="navbar" style={{ backgroundColor: '#4CAF50', color: 'white', padding: '15px', display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
                <div className="tag">
                    <div className="luxury" style={{ display: 'flex', alignItems: 'center', gap: '10px' }}>
                        <img src="https://cdn.pixabay.com/photo/2020/08/05/13/12/eco-5465432_1280.png" alt="Logo" style={{ height: '50px', borderRadius: '50%' }} />
                        <a href="/" onClick={(e) => handleHomeClick(e)} style={{ textDecoration: 'none', color: 'white' }}>
                            <div>
                                <h3 style={{ margin: 0 }}>Paradise Nursery</h3>
                                <i style={{ fontSize: '14px' }}>Where Green Meets Serenity</i>
                            </div>
                        </a>
                    </div>
                </div>
                <div style={{ display: 'flex', gap: '50px', alignItems: 'center' }}>
                    <div><a href="#" onClick={(e) => handlePlantsClick(e)} style={{ color: 'white', textDecoration: 'none', fontSize: '24px' }}>Plants</a></div>
                    <div>
                        <a href="#" onClick={(e) => handleCartClick(e)} style={{ color: 'white', textDecoration: 'none', position: 'relative' }}>
                            <h1 className="cart" style={{ display: 'flex', alignItems: 'center', margin: 0 }}>
                                <span className="cart_quantity_count">{calculateTotalQuantity()}</span>
                                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 256 256" height="50" width="50">
                                    <circle cx="80" cy="216" r="12" fill="white"></circle>
                                    <circle cx="184" cy="216" r="12" fill="white"></circle>
                                    <path d="M42.3,72H221.7l-26.4,92.4A15.9,15.9,0,0,1,179.9,176H84.1a15.9,15.9,0,0,1-15.4-11.6L32.5,37.8A8,8,0,0,0,24.8,32H8" fill="none" stroke="white" stroke-linecap="round" stroke-linejoin="round" stroke-width="12"></path>
                                </svg>
                            </h1>
                        </a>
                    </div>
                </div>
            </div>

            {/* Alternanza tra Catalogo Piante e Riepilogo Carrello */}
            {!showCart ? (
                <div className="product-grid">
                    {plantsArray.map((category, index) => (
                        <div key={index} style={{ width: '100%', padding: '20px' }}>
                            <h1 className="plantname_heading" style={{ textAlign: 'center', margin: '20px 0' }}>
                                {category.category}
                            </h1>
                            <div className="product-list" style={{ display: 'flex', flexWrap: 'wrap', justifyContent: 'center', gap: '30px' }}>
                                {category.plants.map((plant, plantIndex) => (
                                    <div className="product-card" key={plantIndex}>
                                        <img className="product-image" src={plant.image} alt={plant.name} />
                                        <div className="product-title">{plant.name}</div>
                                        <div className="product-description">{plant.description}</div>
                                        <div className="product-cost">{plant.cost}</div>
                                        <button
                                            className={`product-button ${addedToCart[plant.name] ? 'added-to-cart' : ''}`}
                                            disabled={!!addedToCart[plant.name]}
                                            onClick={() => handleAddToCart(plant)}
                                        >
                                            {addedToCart[plant.name] ? 'Added to Cart' : 'Add to Cart'}
                                        </button>
                                    </div>
                                ))}
                            </div>
                        </div>
                    ))}
                </div>
            ) : (
                <CartItem onContinueShopping={handleContinueShopping} />
            )}
        </div>
    );
}

export default ProductList;
```

### 5.3 Riepilogo Carrello (`src/CartItem.jsx`)
Mostra l'elenco dei prodotti nel carrello, gestisce l'incremento/decremento/rimozione ed effettua la conversione del formato stringa del prezzo (es: `"$15"`) in numero float per calcolare correttamente i totali ed i subtotali.

```jsx
import React from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { removeItem, updateQuantity } from './CartSlice';
import './CartItem.css';

const CartItem = ({ onContinueShopping }) => {
  const cart = useSelector(state => state.cart.items);
  const dispatch = useDispatch();

  // Calcola il prezzo totale cumulativo del carrello
  const calculateTotalAmount = () => {
    let total = 0;
    cart.forEach(item => {
      // Rimuove il simbolo "$" e converte la stringa del costo in valore decimale
      const costNum = parseFloat(item.cost.replace('$', ''));
      total += costNum * item.quantity;
    });
    return total;
  };

  const handleContinueShopping = (e) => {
    if (onContinueShopping) {
      onContinueShopping(e);
    }
  };

  const handleIncrement = (item) => {
    dispatch(updateQuantity({ name: item.name, quantity: item.quantity + 1 }));
  };

  const handleDecrement = (item) => {
    if (item.quantity > 1) {
      dispatch(updateQuantity({ name: item.name, quantity: item.quantity - 1 }));
    } else {
      // Se la quantità scende a 0, rimuove completamente l'articolo dal carrello
      dispatch(removeItem(item.name));
    }
  };

  const handleRemove = (item) => {
    dispatch(removeItem(item.name));
  };

  // Calcola il subtotal (costo unitario * quantità) di una specifica riga di carrello
  const calculateTotalCost = (item) => {
    const costNum = parseFloat(item.cost.replace('$', ''));
    return costNum * item.quantity;
  };

  // Gestore per il finto checkout
  const handleCheckoutShopping = (e) => {
    alert('Functionality to be added for future reference');
  };

  return (
    <div className="cart-container">
      <h2 style={{ color: 'black' }}>Total Cart Amount: ${calculateTotalAmount()}</h2>
      <div style={{ display: 'flex', flexDirection: 'column', gap: '20px', width: '100%', alignItems: 'center' }}>
        {cart.map(item => (
          <div className="cart-item" key={item.name}>
            <img className="cart-item-image" src={item.image} alt={item.name} />
            <div className="cart-item-details">
              <div className="cart-item-name">{item.name}</div>
              <div className="cart-item-cost">{item.cost}</div>
              <div className="cart-item-quantity">
                <button className="cart-item-button cart-item-button-dec" onClick={() => handleDecrement(item)}>-</button>
                <span className="cart-item-quantity-value">{item.quantity}</span>
                <button className="cart-item-button cart-item-button-inc" onClick={() => handleIncrement(item)}>+</button>
              </div>
              <div className="cart-item-total">Subtotal: ${calculateTotalCost(item)}</div>
              <button className="cart-item-delete" onClick={() => handleRemove(item)}>Delete</button>
            </div>
          </div>
        ))}
      </div>
      <div className="continue_shopping_btn" style={{ display: 'flex', gap: '20px', marginTop: '20px' }}>
        <button className="get-started-button" onClick={(e) => handleContinueShopping(e)}>Continue Shopping</button>
        <button className="get-started-button1" onClick={(e) => handleCheckoutShopping(e)}>Checkout</button>
      </div>
    </div>
  );
};
### 5.4 Il Componente Descrizione Aziendale (`src/AboutUs.jsx`)
Mostra il messaggio di benvenuto e la mission aziendale di Paradise Nursery all'interno della Landing Page.

```jsx
import React from 'react';
import './AboutUs.css';

function AboutUs() {
  return (
    <div className="about-us-container">
      <p className="about-us-description">Welcome to Paradise Nursery, where green meets serenity!</p>
      <p className="about-us-content">
        At Paradise Nursery, we are passionate about bringing nature closer to you. Our mission is to provide a wide range of 
        high-quality plants that not only enhance the beauty of your surroundings but also contribute to a healthier and 
        more sustainable lifestyle. From air-purifying plants to aromatic fragrant ones, we have something for every 
        plant enthusiast.
      </p>
      <p className="about-us-content">
        Our team of experts is dedicated to ensuring that each plant meets our strict standards of quality and care. 
        Whether you're a seasoned gardener or just starting your green journey, we're here to support you every step of 
        the way. Feel free to explore our collection, ask questions, and let us help you find the perfect plant for your 
        home or office.
      </p>
      <p className="about-us-content">
        Join us in our mission to create a greener, healthier world. Visit Paradise Nursery today and experience the 
        beauty of nature right at your doorstep.
      </p>
    </div>
  );
}

export default AboutUs;
```

---

## 7. Analisi dei Flussi di Sincronizzazione dello Stato

### Come funziona il flusso dell'Add to Cart?
1. L'utente clicca su **Add to Cart** in `ProductList.jsx`.
2. Viene invocata la funzione `handleAddToCart(plant)`, che esegue `dispatch(addItem(plant))`.
3. Nel Redux Store, l'azione viene intercettata dal reducer `addItem` in `CartSlice.jsx`. Viene aggiunto l'oggetto `{ name, image, cost, quantity: 1 }` (oppure incrementata la quantità se l'oggetto era già a carrello).
4. `useSelector` in `ProductList.jsx` si accorge del cambiamento dell'array `cart` e ricalcola il contatore della navbar (`calculateTotalQuantity`).
5. L'hook `useEffect` in `ProductList` monitora `cart` ed aggiorna lo stato locale `addedToCart` impostando `addedToCart[plant.name] = true`.
6. Questo aggiornamento di stato causa il re-render del componente, disattivando il pulsante e visualizzando l'etichetta "Added to Cart".

### Come funziona l'Eliminazione?
1. Nel carrello, l'utente clicca su **Delete** o decrementa la quantità a `0`.
2. Viene dispatchata l'azione `removeItem(item.name)`.
3. L'elemento viene filtrato via dall'array `items` dello stato globale di Redux.
4. `ProductList.jsx` intercetta la rimozione grazie all'aggiornamento dell'hook `useSelector(state => state.cart.items)`.
5. L'hook `useEffect` in `ProductList` ricrea l'oggetto `added` senza la chiave dell'elemento rimosso e aggiorna `addedToCart`.
6. Al successivo re-render, il pulsante per quella specifica pianta nel catalogo risulterà nuovamente abilitato ed evidenzierà la scritta "Add to Cart".

---

## 8. Fase di Build e Deploy (GitHub Pages)

Segui questi passaggi per pubblicare il tuo progetto online:

### Passo 1: Configurare `package.json`
Apri il file `package.json` ed inserisci il link alla homepage del progetto (utilizzando il tuo nome utente di GitHub ed il nome del repository `e-plantShopping`):
```json
"homepage": "https://username.github.io/e-plantShopping",
```
E all'interno dell'oggetto `"scripts"`, inserisci i comandi di deploy:
```json
"scripts": {
  "dev": "vite",
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist",
  "build": "vite build",
  "preview": "vite build; vite preview --host"
}
```

### Passo 2: Configurare il Path in Vite (`vite.config.js`)
Apri il file `vite.config.js` ed inserisci il parametro `base` corrispondente al nome della cartella del repository GitHub:

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [react()],
  base: "/e-plantShopping", // Nome del tuo repository GitHub (case-sensitive)
})
```

### Passo 3: Eseguire il Deploy
Nel tuo terminale, esegui il comando:
```bash
npm run deploy
```
Vite compilerà gli asset nella cartella `dist` e il pacchetto `gh-pages` provvederà a caricare il tutto in un ramo isolato chiamato `gh-pages` sul tuo repository GitHub.

### Passo 4: Abilitare GitHub Pages su GitHub
1. Vai su GitHub all'interno del tuo repository `e-plantShopping`.
2. Clicca su **Settings** -> **Pages** (nel menu laterale sinistro).
3. Sotto la sezione **Build and deployment**, imposta la sorgente su **Deploy from a branch**.
4. Imposta il branch di pubblicazione su **`gh-pages`** (cartella `/root`) e clicca su **Save**.
5. Attendi 1-2 minuti e rinfresca la pagina per vedere il link pubblico del tuo sito!

---

## 9. Design System e Dettagli Stilistici (CSS)
L'applicazione fa uso di Vanilla CSS per un design pulito, moderno e responsivo.

### Dettagli del Foglio di Stile Globale ed Elementi Card:
- **Palette Colori**:
  - Colore primario (Verde foresta): `#4CAF50` (hover: `#45a049`), che trasmette relax e connessione con la natura.
  - Colore secondario di avviso/delete: `#ff6961` (hover: `#cc0000`), utilizzato per l'azione distruttiva di rimozione.
- **Griglia Responsiva (Product Grid)**:
  - Le piante sono disposte in una griglia flex-wrap responsiva: su schermi grandi vengono posizionate 3 card per riga (`flex: 0 0 calc(33.33% - 20px)`), mentre su schermi mobili si adattano automaticamente a 2 o 1 card per riga.
- **Micro-Animazioni e Pseudo-classi**:
  - Le card delle piante implementano un effetto zoom all'hover: `transform: scale(1.05); transition: transform 0.3s ease-in-out;` che rende l'interazione più dinamica e premium.
  - I pulsanti "Add to Cart" abilitati cambiano colore all'hover e presentano una transizione morbida di colore, mentre quando sono disattivati (classe `.added-to-cart`) assumono uno sfondo grigio neutro (`background-color: grey`).

---

## 10. Risoluzione dei Problemi Comuni (Troubleshooting)

Nello sviluppo autonomo, potresti imbatterti in questi errori comuni:

### 1. Prezzi non Calcolati o NaN (Not-a-Number)
- **Causa**: Il costo delle piante è memorizzato come stringa (es: `"$15"`). Se provi a moltiplicarlo direttamente per la quantità, Javascript restituirà `NaN`.
- **Risoluzione**: Rimuovi sempre il carattere `$` e usa `parseFloat` prima del calcolo:
  ```javascript
  const priceNum = parseFloat(item.cost.replace('$', ''));
  ```

### 2. Pulsante "Add to Cart" che non si riabilita dopo l'eliminazione
- **Causa**: Se mantieni lo stato `addedToCart` solo in locale senza sincronizzarlo con lo store globale Redux, il catalogo non saprà quando un articolo viene rimosso dal carrello.
- **Risoluzione**: Usa un hook `useEffect` all'interno del catalogo che monitora `cart` e ricalcola dinamicamente le chiavi degli articoli abilitati/disabilitati.

### 3. Schermata Bianca dopo il Deploy (GitHub Pages)
- **Causa**: Il router o Vite sta provando a caricare gli asset dalla directory `/` invece che dalla sotto-cartella del repository.
- **Risoluzione**: Verifica che `base: "/nome-del-repository"` sia definito in `vite.config.js` e che corrisponda esattamente (case-sensitive) al nome del tuo repository GitHub.

---

## 11. Codice Completo dei File CSS (Styling)

Per assicurarti che l'applicazione abbia lo stesso aspetto grafico premium, ecco il codice sorgente completo di tutti i file CSS:

### 11.1 Stile di Base e Landing Page (`src/App.css`)
```css
/* LandingPage.css */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  overflow: hidden;
}

.landing-page {
  position: relative;
  width: 100vw;
  height: 100vh;
  background-color: #f8f8f8;
}

.background-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('https://cdn.pixabay.com/photo/2017/07/13/08/59/greenhouse-2499758_1280.jpg');
  background-size: 100% 100%;
  background-position: center;
  filter: brightness(0.8);
}
.content {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
  width: 100vw;
 top: 100px;
  backdrop-filter: blur(4px);
  background-color: rgba(0,0,0,0.5);
  gap: 20px;
}

.landing_content {
 margin-top: 430px;
  margin-left: 100px;
  transform: translate(-50%, -50%);
  z-index: 1;
  text-align: center;
  /* background-color: red; */
  width: 400px;
  height: 400px;
  display: flex;
  align-items: center;
  flex-direction: column;
  justify-content: center;
  gap: 10px;
}

.content p,
.content h1 {
  color: white;
}

.content h1 {
  font-size: 48px;
  margin-bottom: 10px;
}

.content p {
  font-size: 25px;
}

.divider {
  width: 50px;
  height: 2px;
  background-color: #4caf50;
  margin: 10px 0;
}

.get-started-button {
  padding: 15px 25px;
  font-size: 23px;
  border: none;
  border-radius: 5px;
  background-color: #4caf50;
  color: white;
  cursor: pointer;
  transition: background-color 0.3s ease;
  margin-top: 40px;
}

.get-started-button:hover {
  background-color: #45a049;
}

/* ProductList.css */

.product-list-container {
  position: absolute;
  overflow-x: hidden;
  top: 100vh;
  /* Initially off-screen */
  left: 0;
  width: 100%;
  height: 100vh;
  background-color: rgba(255, 255, 255, 0.9);
  /* Adjust background opacity as needed */
  transition: top 0.5s ease;
  /* Smooth transition for top property */
  overflow-y: auto;
  /* Enable vertical scrolling */
  z-index: 2;
  /* Ensure it's above landing page content */
  backdrop-filter: blur(5px);
}

.product-list-container.visible {
  top: 0;
}
/* LandingPage.css */
@media screen and (max-width: 768px) {
  .content {
    flex-direction: column;
    align-items: center;
    width: 100vw;
    height: 100vh;
  }

  .landing_content {
    margin-top: 100px; /* Adjust as needed */
    margin-left: 0;
    width: 80%; /* Adjust as needed */
    text-align: center;
  }

  .aboutus_container {
    margin-top: 20px; /* Adjust as needed */
    width: 80%; /* Adjust as needed */
  }
}

@media screen and (max-width: 480px) {
  .landing_content {
    margin-top: 50px; /* Adjust as needed */
    width: 90%; /* Adjust as needed */
  }

  .aboutus_container {
    width: 90%; /* Adjust as needed */
  }
}

```

### 11.2 Stile del Catalogo Prodotti (`src/ProductList.css`)
```css
/* Reset some default styles */
body, h1, ul {
    margin: 0;
    padding: 0;
}

/* Set a background color */
body {
    font-family: Arial, sans-serif;
    background-color: #f0f0f0;
}

/* Navbar */
.navbar {
    background-color: #4CAF50;
    color: #fff!important;
    padding: 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 20px;
}

.navbar .ul {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 1100px;
}

.navbar li {
    margin-right: 30px;
}

.navbar .ul div a {
    color: white;
    font-size: 30px;
    text-decoration: none;
   
}

/* Product Grid */
.product-grid {
    display:flex;
    flex-direction: column;
    width: 100vw;
    align-items: center;
    justify-content: center;
}
.product-list {
    display: flex;
    flex-wrap: wrap;
    gap: 50px;
    /* background-color: pink; */
    /* justify-content: space-between; */
    padding: 20px;
    width: 100%;
    align-items: center;
    justify-content: center;
}

/* Product Card */
.product-card {
    flex: 0 0 calc(33.33% - 20px); /* Adjust width for 3 cards per row with 20px gap */
    max-width: calc(26.33% - 20px); /* Adjust max-width for 3 cards per row with 20px gap */
    margin-bottom: 20px;
    padding: 20px;
    background-color: #fff;
    border: 1px solid #ccc;
    border-radius: 5px;
    text-align: center;
    position: relative;
    
    gap: 20px;
}

/* Pseudo-classes - Hover effect on product button */
.product-card:hover {
    transform: scale(1.05);
    transition: transform 0.3s ease-in-out;
    z-index: 1;
}

.product-title {
    font-weight: bold;
    margin-bottom: 10px;
}

.product-price {
    color: #e74c3c;
    font-size: 1.2rem;
    margin-bottom: 10px;
}

.product-image {
    max-width: 100%;
    height: 200px; /* Adjust height for better consistency */
}

.product-button {
    background-color: #e74c3c;
    color: #fff;
    border: none;
    padding: 10px 20px;
    cursor: pointer;
    transition: background-color 0.3s ease-in-out;
    margin-top: 10px;
}

.product-button:hover {
    background-color: #c0392b;
}

/* Pseudo-elements - Sale badge */
.product-card::before {
    content: "SALE";
    background-color: #e74c3c;
    color: #fff;
    position: absolute;
    top: 0;
    right: 0;
    padding: 5px 10px;
    border-radius: 0 0 0 5px;
}
.tag_home_link{
    display: flex;
    /* background-color: red; */
    flex-direction: column;
    align-items: center;
    justify-content: center;
    margin-left: 50px;
    color: white;
    text-decoration: none;
    font-size: 20px;
}
.tag_home_link h3{
    font-size: 30px;
}
.tag a{
    text-decoration: none;
}
.tag {
    width: 400px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.tag img {
    height: 70px;
    width: 70px;
    border-radius: 70%;
    
}

.luxury {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 650px;
    font-size: 19px;
}
.cart{
    color: white;
    display: flex;
}
.cart_quantity_count{
    margin-top: 16px;
    /* background-color: red; */
    margin-left: 27px;
    position: absolute;
    font-size: 29px;

}
.plantname_heading{
   display: flex;
   align-items: center;
   justify-content: center;
    /* background-color: yellow; */
}
.plant_heading{
    width: 400px;
    text-align: center;
    margin: 20px;
    border: 1px solid rgb(5, 4, 4);
    border-left: none;
    border-right: none;

    
}
/* Add Media Query for responsiveness */
@media (max-width: 768px) {
    .product-card {
        flex: 1 1 calc(50% - 20px); /* Adjust width for 2 cards per row with 20px gap on smaller screens */
        max-width: calc(50% - 20px); /* Adjust max-width for 2 cards per row with 20px gap on smaller screens */
    }
}
/* ProductList.css */

.product-button {
    background-color: #4CAF50; /* Green */
    border: none;
    color: white;
    padding: 10px 20px;
    text-align: center;
    text-decoration: none;
    display: inline-block;
    font-size: 16px;
    margin: 4px 2px;
    transition-duration: 0.4s;
    cursor: pointer;
  }
  
  .product-button:hover {
    background-color: #45a049;
  }
  
  .product-button.added-to-cart {
    background-color: grey; /* Grey when product is added */
  }
  @media (max-width: 1200px) {
    .product-card {
      flex: 1 1 calc(33.33% - 20px); /* Adjust width for 3 cards per row with 20px gap on medium screens */
      max-width: calc(33.33% - 20px); /* Adjust max-width for 3 cards per row with 20px gap on medium screens */
    }
  }
  
  @media (max-width: 768px) {
    .product-card {
      flex: 1 1 calc(50% - 20px); /* Adjust width for 2 cards per row with 20px gap on small screens */
      max-width: calc(50% - 20px); /* Adjust max-width for 2 cards per row with 20px gap on small screens */
    }
    .navbar {
        flex-direction: column; /* Change flex direction to stack items vertically */
        align-items: center; /* Align items to the center of the container */
      }
    
      .tag {
        margin-bottom: 20px; /* Add margin bottom for spacing */
        text-align: center; /* Align text to the center */
      }
    
      .ul {
        display: flex; /* Set display to flex */
        flex-direction: column; /* Change flex direction to stack items vertically */
        gap: 10px; /* Add gap between items */
      }
    
      .ul div {
        text-align: center; /* Align text to the center */
      }
  }
```

### 11.3 Stile del Carrello (`src/CartItem.css`)
```css
/* CartItem.css */
/* CartItem.css */

.cart-item {
  display: flex;
  border-bottom: 1px solid #ccc;
  padding: 10px 0;
  background-color: white;
  width: 500px;
  gap: 30px;
}

.cart-item-image {
  width: 200px;
  height: 200px;
  /* object-fit: contain; */
  margin-right: 20px;
}

.cart-item-details {
  flex-grow: 1;
}

.cart-item-name {
  font-weight: bold;
  margin-bottom: 5px;
  font-size: 25px;
}

.cart-item-cost {
  margin-bottom: 10px;
  margin-top: 10px;
}

.cart-item-quantity {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

.cart-item-button {
  background-color: #f0f0f0;
  border: 1px solid lightgrey;
  color: #333;
  font-size: 18px;
  cursor: pointer;
  padding: 5px 10px;
  margin: 0 5px;
  border-radius: 5px;
}

.cart-item-quantity-value {
  font-size: 16px;
  font-weight: bold;
  margin: 0 10px;
}

.cart-item-total {
  font-weight: bold;
}

.cart-item-delete {
  background-color: #ff6961;
  border: none;
  color: #fff;
  font-size: 14px;
  cursor: pointer;
  padding: 10px 15px;
  margin-top: 10px;
  border-radius: 10px;
}

.cart-item-delete:hover {
  background-color: #cc0000;
}
/* .cart-item-button-dec{
  background-color: red;
}
.cart-item-button-inc{
  background-color: green;
} */
@media (max-width: 768px) {
  .cart-item {
    flex-direction: column; /* Change flex direction to stack items vertically */
    align-items: flex-start; /* Align items to the start of the container */
    width: 100%; /* Set width to full width */
  }

  .cart-item-image {
    width: 100%; /* Set image width to full width */
    height: auto; /* Allow image height to adjust proportionally */
    margin-right: 0; /* Remove margin */
    margin-bottom: 10px; /* Add margin bottom for spacing */
  }

  .cart-item-details {
    width: 100%; /* Set details width to full width */
  }

  .cart-item-quantity {
    margin-top: 10px; /* Add margin top for spacing */
  }
}
.cart-item {
    display: flex;
    border-bottom: 1px solid #ccc;
    padding: 10px 0;
    background-color: white;
    width: 500px;
    gap: 30px;
  }
  
  .cart-item-image {
    width: 200px;
    height: 200px;
    /* object-fit: contain; */
    margin-right: 20px;
  }
  
  .cart-item-details {
    flex-grow: 1;
  }
  
  .cart-item-name {
    font-weight: bold;
    margin-bottom: 5px;
    font-size: 25px;
  }
  
  .cart-item-cost {
    margin-bottom: 10px;
    margin-top: 10px;
  }
  
  .cart-item-quantity {
    display: flex;
    align-items: center;
    margin-bottom: 15px;
  }
  
  .cart-item-button {
    background-color: #f0f0f0;
    border: 1px solid lightgrey;
    color: #333;
    font-size: 18px;
    cursor: pointer;
    padding: 5px 10px;
    margin: 0 5px;
    border-radius: 5px;
  }
  
  .cart-item-quantity-value {
    font-size: 16px;
    font-weight: bold;
    margin: 0 10px;
  }
  
  .cart-item-total {
    font-weight: bold;
  }
  
  .cart-item-delete {
    background-color: #ff6961;
    border: none;
    color: #fff;
    font-size: 14px;
    cursor: pointer;
    padding: 10px 15px;
    margin-top: 10px;
    border-radius: 10px;
  }
  
  .cart-item-delete:hover {
    background-color: #cc0000;
  }
  /* .cart-item-button-dec{
    background-color: red;
  }
  .cart-item-button-inc{
    background-color: green;
  } */
  @media (max-width: 768px) {
    .cart-item {
      flex-direction: column; /* Change flex direction to stack items vertically */
      align-items: flex-start; /* Align items to the start of the container */
      width: 100%; /* Set width to full width */
    }
  
    .cart-item-image {
      width: 100%; /* Set image width to full width */
      height: auto; /* Allow image height to adjust proportionally */
      margin-right: 0; /* Remove margin */
      margin-bottom: 10px; /* Add margin bottom for spacing */
    }
  
    .cart-item-details {
      width: 100%; /* Set details width to full width */
    }
  
    .cart-item-quantity {
      margin-top: 10px; /* Add margin top for spacing */
    }
  }
  

  .cart-container{
    /* text-align: center; */
    display: flex;
    align-items: center;
    flex-direction: column;
    justify-content: center;
    gap: 20px;
    margin-top: 20px;
   }
   .total_cart_amount{
    font-size: 20px;
    font-weight: 900;
   }
.continue_shopping_btn{
  margin-top: -50px;
}
   @media (max-width: 768px) {
    .cart-container {
      padding: 10px; /* Reduce padding */
    }
  
    .total_cart_amount {
      font-size: 18px; /* Reduce font size */
    }
  }

  .get-started-button1 {
    padding: 15px 75px;
    font-size: 23px;
    border: none;
    border-radius: 5px;
    background-color: #4caf50;
    color: white;
    cursor: pointer;
    transition: background-color 0.3s ease;
    margin-top: 40px;
  }
  
```

### 11.4 Stile della Descrizione Aziendale (`src/AboutUs.css`)
```css
.about-us-container {
    width: 1000px;
    /* margin: 0 auto; */
    /* padding: 20px; */
    /* background-color: red; */
    text-align: justify;
  }
  
  .about-us-heading {
    font-size: 32px;
    font-weight: bold;
    color: #333;
    margin-bottom: 20px;
  }
  
  .about-us-description {
    font-size: 18px;
    color: #666;
    margin-bottom: 30px;
    text-align: center;
  }
  
  .about-us-content {
    font-size: 18px;
    margin-bottom: 20px;
  }
  .plant_logo_right{
    text-align: right;
  }

  .plant_logo_left{
    text-align: left;
  }
```

---

## 12. Checklist di Test Manuali e Collaudo (QA Guide)

Una volta finito di scrivere il codice, usa questa checklist dettagliata per testare l'applicazione passo-passo prima della sottomissione:

| Passo di Test | Azione dell'Utente | Risultato Atteso | Stato (OK/KO) |
|---|---|---|---|
| **1. Landing Page** | Apri l'applicazione locale o il link di deploy. | Vengono mostrati: sfondo del vivaio, titolo "Welcome To Paradise Nursery", descrizione aziendale (AboutUs) e pulsante verde "Get Started". | |
| **2. Transizione** | Clicca sul pulsante "Get Started". | La landing page scorre verso l'alto con un'animazione fluida lasciando spazio al catalogo piante (`ProductList`). | |
| **3. Navbar** | Verifica la barra verde superiore. | Mostra il logo con "Paradise Nursery", il link "Plants" ed il carrello (inizialmente con valore `0`). La navbar è identica sia nel catalogo che nel carrello. | |
| **4. Catalogo** | Controlla la visualizzazione del vivaio. | Sono presenti le piante organizzate per categorie (almeno 3). Ogni card pianta mostra: immagine, nome, descrizione, prezzo (es: `$15`) ed il pulsante "Add to Cart". | |
| **5. Aggiunta Articolo** | Clicca su "Add to Cart" sulla pianta *Snake Plant*. | 1. Il contatore nel carrello passa da `0` a `1`. <br>2. Il pulsante diventa grigio, disabilitato, e mostra la scritta "Added to Cart". | |
| **6. Incremento Navbar** | Aggiungi un'altra pianta (es: *Lavender*). | Il contatore nel carrello passa a `2`. Il pulsante per la Lavender si disabilita. | |
| **7. Pagina Carrello** | Clicca sull'icona del carrello nella navbar. | Si apre il riepilogo del carrello (`CartItem`). Mostra le due piante aggiunte, i loro prezzi unitari, la quantità `1` per ciascuna e il totale provvisorio in alto: `Total Cart Amount: $35` ($15 + $20). | |
| **8. Modifica Quantità (+)** | Clicca sul pulsante `+` accanto a *Snake Plant*. | La quantità passa a `2`, il subtotal di riga diventa `$30` (2 * $15), e il totale del carrello in alto si aggiorna istantaneamente a `$50.00` ($30 + $20). | |
| **9. Modifica Quantità (-)** | Clicca sul pulsante `-` accanto a *Snake Plant*. | La quantità torna a `1`, il subtotal di riga torna a `$15`, e il totale del carrello si aggiorna a `$35.00`. | |
| **10. Rimozione a Zero** | Clicca di nuovo sul pulsante `-` per *Snake Plant* (portandolo da 1 a 0). | La card della *Snake Plant* scompare dal carrello. Rimane solo la *Lavender*, ed il totale si aggiorna a `$20.00`. | |
| **11. Pulsante Cancella** | Clicca su "Delete" per la *Lavender*. | L'elemento scompare, il carrello è vuoto e il totale in alto diventa `$0`. | |
| **12. Sincronizzazione Catalogo** | Clicca su "Continue Shopping". Cerca la *Snake Plant* e la *Lavender* nel catalogo. | I loro pulsanti sono tornati ad essere verdi, abilitati e con la dicitura "Add to Cart". | |
| **13. Checkout** | Vai nel carrello e clicca su "Checkout". | Compare una finestra popup (alert browser) che avvisa: *"Functionality to be added for future reference"* o simile. | |

---

## 13. Prontuario dei Comandi Git e Pubblicazione

Se non hai familiarità con Git e la riga di comando, usa questo prontuario per salvare il tuo lavoro e pubblicarlo online.

### 1. Inizializzare Git e collegare GitHub (Solo la prima volta)
Apri il terminale nella cartella del progetto (`e-plantShopping`) ed esegui:
```bash
# Inizializza un repository Git locale
git init

# Collega il repository locale al tuo repository vuoto creato su GitHub
git remote add origin https://github.com/TUO_UTENTE/e-plantShopping.git

# Cambia il nome del ramo principale in 'main'
git branch -M main
```

### 2. Salvare e caricare i progressi giornalieri (Commit & Push)
Esegui questi comandi ogni volta che completi una funzionalità o a fine giornata:
```bash
# 1. Seleziona tutti i file modificati
git add .

# 2. Crea un pacchetto di modifiche con un messaggio descrittivo
git commit -m "Implementata logica del carrello e Redux"

# 3. Invia i file al server remoto di GitHub
git push -u origin main
```

### 3. Risoluzione dei conflitti in fase di push
Se GitHub rifiuta il push dicendo che il repository contiene modifiche non presenti in locale:
```bash
# Scarica ed unisci le modifiche remote
git pull origin main --rebase

# Esegui nuovamente il push
git push origin main
```

---

## 14. Ottimizzazione SEO e Accessibilità (Semantic HTML & Accessibility)

Per rendere l'applicazione professionale e conforme agli standard industriali moderni, abbiamo implementato diverse pratiche SEO (Search Engine Optimization) e criteri di accessibilità (a11y):

### 1. HTML Semantico (Semantic HTML)
Invece di abusare del tag generico `<div>`, l'applicazione utilizza tag semantici che comunicano il loro ruolo logico ai browser e ai lettori di schermo:
- `<header>` / `<nav>`: Utilizzati per definire l'intestazione superiore e i link di navigazione.
- `<main>`: Contiene il catalogo principale del vivaio o la pagina del carrello.
- `<section>`: Raggruppa i blocchi di informazioni logicamente correlati (come le singole categorie delle piante o le sezioni aziendali).
- `<h1>` / `<h2>` / `<h3>`: Definiscono la gerarchia corretta delle intestazioni per facilitare l'indicizzazione dei contenuti.

### 2. Accessibilità delle Immagini (`alt` Attributes)
Tutte le immagini presenti sia nel catalogo (`ProductList.jsx`) che nel carrello (`CartItem.jsx`) contengono l'attributo `alt` descrittivo ed abbinato dinamicamente (es. `alt={plant.name}`). Questo consente:
- Ai lettori di schermo per utenti non vedenti di descrivere l'immagine a voce.
- Ai motori di ricerca di indicizzare correttamente l'immagine all'interno delle ricerche grafiche (Google Images).

### 3. Prestazioni e Caricamento delle Risorse (Performance)
- L'utilizzo di Vite come bundler garantisce il codice compilato in piccoli frammenti (code-splitting), minimizzando il tempo di caricamento iniziale.
- Le immagini del catalogo puntano ad asset distribuiti tramite Content Delivery Network (CDN) per velocizzare il caricamento globale a livello di rete geografica.

### 4. ID Unici e Attributi per Test Automatizzati
Tutti gli elementi interattivi (pulsanti di incremento, decremento, eliminazione) presentano classi o id specifici (es. `cart-item-button-dec`, `product-button`, `get-started-button1`). Questo facilita l'esecuzione di test E2E (End-to-End) automatizzati con strumenti quali Selenium, Cypress o Playwright.
