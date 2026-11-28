# LetterGrid – Code & Payment Tracker

An Angular application that combines a random character-grid generator, a time-based numeric code and a simple payment-record tracker.

The application generates a 10×10 grid of random letters. Users can select a preferred character, view the generated code and associate payment records with that code. Payment records are stored in the browser's local storage.

## Features

### Character grid and code generation
- Generates a 10×10 grid populated with random lowercase letters.
- Allows users to select a preferred character.
- Regenerates the grid with the selected character incorporated.
- Calculates a numeric code using character occurrences and the current seconds value.

### Payment tracking
- Add payment descriptions and values.
- Associate each payment with the currently displayed code.
- Record the date of each payment.
- Display previously saved payment records.
- Delete stored payment records.

### Data persistence
- Uses browser `localStorage` to retain payment records between sessions.
- No backend or database is currently required.

## Technology stack

- **Angular 13.1.2**
- **TypeScript**
- **Angular Material**
- **RxJS**
- **HTML and CSS**
- **Karma and Jasmine** for unit testing

## Project structure

```text
src/
└── app/
    ├── generator/
    │   ├── generator.component.ts
    │   ├── generator.component.html
    │   └── generator.component.css
    ├── payments/
    │   ├── payment.model.ts
    │   ├── payments.component.ts
    │   ├── payments.component.html
    │   └── payments.component.css
    ├── shared_services/
    │   └── shared.services.ts
    ├── app.component.ts
    └── app.module.ts
```

## Getting started

### Prerequisites

- Node.js and npm versions compatible with Angular 13
- Angular CLI 13.1.2 (or use the project's local CLI through npm scripts)

### Installation

Clone the repository:

```bash
git clone https://github.com/LuisGonzaga/Ex0821.git
cd Ex0821
```

Install dependencies:

```bash
npm install
```

### Run the application

```bash
npm start
```

Open [http://localhost:4200](http://localhost:4200) in your browser.

### Build

```bash
npm run build
```

### Run unit tests

```bash
npm test
```

## Implementation notes

The application is organised around two main Angular components:

- `GeneratorComponent` handles the character grid, character selection and code display.
- `PaymentsComponent` manages payment entries and their persistence.

The `SharedServices` service contains the grid-generation and code-generation logic, as well as the local-storage operations.

## Project status

This is an earlier Angular project built with Angular 13.1.2. It demonstrates component-based UI development, service-based logic sharing, RxJS usage and browser-side data persistence.

The project has not yet been upgraded to a current Angular version.

## Author

Luis Gonzaga

- GitHub: https://github.com/LuisGonzaga
