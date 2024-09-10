### install
* npm install -D eslint@8.24.0 eslint-config-prettier@8.5.0

### Create this file called .eslintrc.json.

```json
{
  "extends": ["eslint:recommended", "prettier"],
  "plugins": [],
  "parserOptions": {
    "ecmaVersion": 2022,
    "sourceType": "module",
    "ecmaFeatures": {
      "jsx": true
    }
  },
  "env": {
    "es6": true,
    "browser": true,
    "node": true
  }
}
```

### add to package.json
```json
"lint": "eslint \"src/**/*.{js,jsx}\" --quiet"
```