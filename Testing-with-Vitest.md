# installation

* npm install -D vitest@0.24.3 @testing-library/react@13.4.0 happy-dom@7.6.0

### In your package.json

"test": "vitest"

### add to your vite.config.js

```
test: {
  environment: "happy-dom",
},
```

# Moack Library
* npm i  -D vitest-fetch-mock@0.2.1
##  putting this in our vite.config.js

```
setupFiles: ["./setupVitest.js"],
```

