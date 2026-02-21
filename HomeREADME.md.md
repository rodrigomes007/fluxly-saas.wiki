Welcome to the fluxly-saas wiki!
freela-saas/
│
├── server.js
├── package.json
├── .env
├── supabase.js
├── routes/
│   ├── proposals.js
│   ├── payments.js
│   └── auth.js
📦 1️⃣ package.json
{
  "name": "fluxly-saas",
  "version": "1.0.0",
  "main": "server.js",
  "type": "module",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "@supabase/supabase-js": "^2.0.0",
    "axios": "^1.6.0",
    "cors": "^2.8.5",
    "dotenv": "^16.0.0",
    "express": "^4.18.2",
    "openai": "^4.0.0"
  }
}
🔐 2️⃣ .env
PORT=3000

SUPABASE_URL=COLOQUE_AQUI
SUPABASE_ANON_KEY=COLOQUE_AQUI

OPENAI_API_KEY=COLOQUE_AQUI

ASAAS_API_KEY=COLOQUE_AQUI
🗄 3️⃣ supabase.js
import { createClient } from '@supabase/supabase-js'
import dotenv from 'dotenv'
dotenv.config()

export const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_ANON_KEY
)
🚀 4️⃣ server.js
import express from 'express'
import cors from 'cors'
import dotenv from 'dotenv'

import proposalRoutes from './routes/proposals.js'
import paymentRoutes from './routes/payments.js'

dotenv.config()

const app = express()
app.use(cors())
app.use(express.json())

app.use('/proposals', proposalRoutes)
app.use('/payments', paymentRoutes)

app.listen(process.env.PORT, () => {
  console.log(`Servidor rodando na porta ${process.env.PORT}`)
})
🤖 5️⃣ routes/proposals.js (Gerador com IA)
import express from 'express'
import OpenAI from 'openai'
import { supabase } from '../supabase.js'

const router = express.Router()
const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY
})

router.post('/create', async (req, res) => {
  const { clientName, service, price, deadline } = req.body

  try {
    const completion = await openai.chat.completions.create({
      model: "gpt-4o-mini",
      messages: [
        {
          role: "system",
          content: "Você é especialista em propostas comerciais para freelancers brasileiros."
        },
        {
          role: "user",
          content: `Crie uma proposta profissional para ${clientName} para o serviço ${service}, no valor de R$${price}, com prazo até ${deadline}.`
        }
      ]
    })

    const proposalText = completion.choices[0].message.content

    const { data, error } = await supabase
      .from('proposals')
      .insert([{ clientName, service, price, deadline, proposalText }])
      .select()

    if (error) throw error

    res.json(data)

  } catch (err) {
    res.status(500).json({ error: err.message })
  }
})

export default router
💳 6️⃣ routes/payments.js (Pix via Asaas)
import express from 'express'
import axios from 'axios'
import dotenv from 'dotenv'

dotenv.config()
const router = express.Router()

router.post('/create-pix', async (req, res) => {
  const { customerName, value } = req.body

  try {
    const response = await axios.post(
      'https://sandbox.asaas.com/api/v3/payments',
      {
        customer: customerName,
        billingType: "PIX",
        value: value,
        dueDate: "2026-12-30"
      },
      {
        headers: {
          access_token: process.env.ASAAS_API_KEY
        }
      }
    )

    res.json(response.data)

  } catch (err) {
    res.status(500).json({ error: err.message })
  }
})

export default router
🗄 7️⃣ Tabela no Supabase

Crie tabela:

create table proposals (
  id uuid default uuid_generate_v4() primary key,
  clientName text,
  service text,
  price numeric,
  deadline text,
  proposalText text,
  created_at timestamp default now()
);
▶️ Como Rodar
npm install
npm start

Servidor rodando em:

http://localhost:3000
🖥 Exemplo de requisição (Postman)

POST:

http://localhost:3000/proposals/create

Body:

{
  "clientName": "Empresa X",
  "service": "Gestão de Instagram",
  "price": 2500,
  "deadline": "30 dias"
}