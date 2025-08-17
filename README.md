# Autocomplete Search Bar (React + Vite)

This project is a simple React application that demonstrates an autocomplete search bar. As you type in the search box, it fetches recipe suggestions from an API and displays them in a dropdown list. Results are cached for faster subsequent searches.

## Features

- Autocomplete search bar for recipes
- Fetches data from [dummyjson.com](https://dummyjson.com/)
- Caches previous search results to reduce API calls
- Responsive UI with styled dropdown results

## Functionality

1. Type in the search input to look for recipes.
2. The app waits for 300ms after you stop typing, then fetches matching recipes from the API.
3. Results are shown in a dropdown below the input.
4. If you search for the same term again, results are loaded from cache for faster response.

## Getting Started

Follow these steps to run the project locally:

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [npm](https://www.npmjs.com/) (comes with Node.js)

### Installation

1. **Clone the repository**  
   Open your terminal and run:

   ```sh
   git clone <your-repo-url>
   cd autocomplete-search
   ```

2. **Install dependencies**  
   Run:
   ```sh
   npm install
   ```

### Running the App

Start the development server:

```sh
npm run dev
```

This will launch the app at [http://localhost:5173](http://localhost:5173) (or another port if 5173 is busy).

### Linting

To check for code issues, run:

```sh
npm run lint
```

### Building for Production

To build the app for production:

```sh
npm run build
```

## Project Structure

```
├── public/
│   └── vite.svg
├── src/
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   └── assets/
│       └── react.svg
├── index.html
├── package.json
├── vite.config.js
├── eslint.config.js
└── README.md
```

## License

This project is for educational purposes only. Please do not use it for commercial purposes.
