# REACT + JS E-Commerce Frontend

MyReaction is a frontend e-commerce web platform.

## Installations

* node
* npm

```bash
npm create vite@latest <ProjectName>
npm install react-router-dom axios
```

## Steps

1. Remove ```bash /src/assets ```,```bash /src/App.css```
2. Clean up 
```bash 
/src/App.jsx 
function App() {
  return <h1>Hello World from REACT!</h1>;
}

export default App;
```
2. Setup routing in 
```bash 
/src/main.jsx 
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import { BrowserRouter } from "react-router-dom";

ReactDOM.createRoot(document.getElementById("root")).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
``` 
3. Create first page in ```bash /src/index.jsx ``` and link in 
```bash 
/src/App.jsx 
import { Routes, Route } from "react-router-dom";
import Home from "./index.jsx";

function App() {
  return (
    <Routes>
      <Route path="/" element= { <Home /> } />
    </Routes>
  );
}

export default App;
```
4. Create an api layer in 
```bash
 /src/api.js 
import axois from "axios";

const api = axios.create({
    baseURL: "http://localhost:5173/api"
});

export default api;
 ```
