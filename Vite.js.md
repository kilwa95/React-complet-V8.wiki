### install depandances

* npm install -D vite@3.1.4 @vitejs/plugin-react@2.1.0

### create vite.config.js

```jsx
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  root: "src",
});
```

### In package.json

```json
"dev": "vite",
"build": "vite build",
"preview": "vite preview"
```
