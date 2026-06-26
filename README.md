# supabase-keep-alive-instructions
This guide sets up a lightweight HTTP endpoint in your Next.js app that executes `SELECT 1` against the database to generate activity. A scheduler (Vercel Cron, n8n, or any HTTP cron service) hits this endpoint every few days to prevent the pause.
