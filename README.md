import express, { Request, Response } from 'express';

const app = express();
app.use(express.json());

// Endpoint dla Webhooka Shoper
app.post('/webhooks/shoper/orders', async (req: Request, res: Response) => {
  try {
    const { order_id, paid } = req.body;
    console.log(`[Vercel Serverless] Zamówienie ID: ${order_id}`);

    // Tutaj odbywa się autoryzacja i wywołanie API dostawcy
    return res.status(200).json({ status: 'ACCEPTED', order_id });
  } catch (error) {
    return res.status(500).json({ error: 'Internal Server Error' });
  }
});

// Eksport aplikacji na potrzeby Vercel Serverless
export default app;
