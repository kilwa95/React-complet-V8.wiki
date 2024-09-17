# Installation
* npm install -D typescript@4.8.4
* npm install -D @types/react@18.0.21 @types/react-dom@18.0.6

# init typescript
* npx tsc --init

# configuration

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "jsx": "react-jsx",
    "module": "ES2022",
    "moduleResolution": "node",
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "skipLibCheck": true
  }
}
```