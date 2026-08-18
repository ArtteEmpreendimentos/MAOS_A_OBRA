# Mãos à Obra

App de gestão para empreiteiros (orçamento, diário de obra, financeiro, funcionários, SST).

Este repositório contém um único arquivo estático: `index.html`. Não precisa de build, servidor ou instalação — é só servir o arquivo.

## Deploy

Qualquer host de site estático funciona (Vercel, Netlify, GitHub Pages). Recomendado: Vercel conectado a este repositório, com deploy automático a cada push feito na branch `main`.

## Backend

Autenticação e dados usam Supabase (URL e chaves configuradas dentro do próprio `index.html`). O Supabase não precisa de nenhum deploy — ele já roda na nuvem independente de onde o `index.html` está hospedado.
