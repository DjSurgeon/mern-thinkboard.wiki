# Database Connection (config/db.js)

```js
import mongoose from 'mongoose';

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGO_URI, {
      serverSelectionTimeoutMS: 5000,
      socketTimeoutMS: 45000
    });
    console.log(`MongoDB connected: ${conn.connection.host} ✅`);
  } catch (error) {
    console.error(`DB connection error: ${error.message} ❌`);
    process.exit(1);
  }
};

export default connectDB;
```

Invoke `connectDB()` before your server start.