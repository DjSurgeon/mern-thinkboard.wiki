# Middleware

## CORS (middleware/corsConfig.js)

```js
import cors from 'cors';
export default cors({ origin: process.env.CORS_ORIGIN, credentials: true });
```

## Rate Limiting (Local)

```js
import rateLimit from 'express-rate-limit';
export const apiLimiter = rateLimit({
  windowMs: +process.env.RATE_LIMIT_WINDOW,
  max: +process.env.RATE_LIMIT_MAX,
  message: { error:'Too Many Requests' }
});
```

## Rate Limiting (Distributed)

```js
import { Ratelimit } from '@upstash/ratelimit';
import { redis } from '../config/upstash.js';
const limiter = new Ratelimit({ redis, limiter: Ratelimit.fixedWindow(10,'60 s') });
export const rateLimitRedis = async (req, res, next) => {
  const { success } = await limiter.limit(req.ip);
  if (!success) return res.status(429).json({ error:'Too Many Requests' });
  next();
};
``