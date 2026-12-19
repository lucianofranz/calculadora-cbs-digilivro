# Calculadora CBS e IBS por fora – Plano de internet (2027)

Site estático (HTML, CSS e JavaScript num único `index.html`), sem build e sem dependências.

## Publicar na Vercel

1. Crie um repositório no GitHub e envie estes arquivos para a raiz:
   - `index.html`
   - `vercel.json`
   - `README.md`
2. Na Vercel: **Add New → Project → Import** o repositório.
3. Em **Framework Preset**, escolha **Other**. Deixe Build Command e Output Directory em branco.
4. Clique em **Deploy**.

Cada novo `git push` na branch principal publica uma nova versão automaticamente.

## Testar no computador

Abra o `index.html` direto no navegador. Não precisa de servidor.

## Onde mudar os valores padrão

No final do `index.html`, dentro de `<script>`:
- `PRECOS`: preços iniciais da tabela de planos.
- `LIVRE`: valor inicial do plano livre.

Os valores padrão das entradas (preço, % imune, alíquotas, crédito, PIS/Cofins) estão nos atributos `value` dos campos, na seção **Entradas**.
