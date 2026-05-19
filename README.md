# 🏠 Spese di Casa

App mobile per gestire le spese condivise tra partner con più case.

## Funzionalità

- 📊 Dashboard con bilancio mensile in tempo reale
- 💰 Aggiunta spese con categoria, casa, e divisione personalizzata
- 🏡 Gestione di più case (principale, vacanze, ecc.)
- 📈 Statistiche per categoria, casa e partner
- 🎨 UI moderna dark theme con animazioni
- 💾 Dati salvati localmente (offline-first)

## Quick Start

```bash
cd couple-expenses-app
npm install
npx expo start
```

Scansiona il QR code con Expo Go (iOS/Android) per testare sul telefono.

## Stack

- React Native + Expo SDK 52
- Expo Router (file-based navigation)
- AsyncStorage (persistenza locale)
- TypeScript
- Linear Gradient + Haptics

## Struttura

```
app/
├── _layout.tsx          # Root layout
├── (tabs)/
│   ├── _layout.tsx      # Tab navigation
│   ├── index.tsx        # Home/Dashboard
│   ├── expenses.tsx     # Lista spese
│   ├── stats.tsx        # Statistiche
│   └── houses.tsx       # Gestione case
├── add-expense.tsx      # Modale aggiunta spesa
└── settings.tsx         # Impostazioni
constants/
├── theme.ts             # Design system
└── categories.ts        # Categorie spese
store/
└── storage.ts           # Data layer (AsyncStorage)
types/
└── index.ts             # TypeScript types
```
