# Package Scripts

Merge these fields into your existing `package.json`. Keep the installed dependencies.

```json
{
  "type": "module",
  "main": "dist/server.js",
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

[Back to guide](README.md) | [Next chapter](08-gitignore-setup.md)
