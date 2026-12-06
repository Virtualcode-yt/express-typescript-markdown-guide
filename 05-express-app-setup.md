# Express App Setup

Create `src/app.ts`:

```ts
import express from "express";
import cors from "cors";

const app = express();
app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

app.get("/", (req, res) => {
  res.json({ success: true, message: "Express TypeScript API is running" });
});

export default app;
```

Create `src/server.ts`:

```ts
import "dotenv/config";
import app from "./app.js";

const PORT = Number(process.env.PORT || 5000);
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

The `.js` import extension is intentional for NodeNext ES modules. The default CORS policy is permissive for local learning; restrict origins in production.

[Back to guide](README.md) | [Next chapter](06-environment-variables.md)
