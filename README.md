# Guia-Espiritua

## Páginas

- **`index.html.html`** — Landing page "50 Orações Poderosas" (checkout PerfectPay).
- **`dizimos.html`** — Página de **Dízimos & Ofertas** (via gateway de pagamento ou PIX direto) e pedido de oração.

## Como configurar a página de dízimos

Abra o arquivo `dizimos.html` e localize o bloco `CONFIG` no início do `<script>` (perto do fim do arquivo).

### Modo gateway (padrão)

Crie na sua gateway (PerfectPay, Kirvano, Cakto, Kiwify etc.) um produto/checkout para cada valor
de contribuição e cole os links:

```js
var CONFIG = {
  modo: "gateway",
  checkoutLinks: {
    "10":  "https://go.perfectpay.com.br/SEULINK10",
    "20":  "https://go.perfectpay.com.br/SEULINK20",
    "50":  "https://go.perfectpay.com.br/SEULINK50",
    "100": "https://go.perfectpay.com.br/SEULINK100",
    "200": "https://go.perfectpay.com.br/SEULINK200"
  },
  linkValorLivre: "",  // link de doação com valor livre, se a gateway oferecer
  ...
  whatsapp: "5511999999999"  // WhatsApp que recebe os pedidos de oração
};
```

Comportamento no modo gateway:

- O visitante escolhe **Dízimo** ou **Oferta** e um valor; ao clicar em **Contribuir agora**,
  é redirecionado ao checkout da gateway correspondente.
- Valores sem link configurado são ocultados automaticamente (desde que ao menos um esteja preenchido).
- O campo "Outro valor" só aparece se `linkValorLivre` estiver preenchido.

### Modo PIX direto (alternativa)

Troque `modo: "gateway"` por `modo: "pix"` e preencha:

```js
  pixKey: "sua-chave@email.com",   // e-mail, CPF/CNPJ, telefone ou chave aleatória
  merchantName: "GUIA ESPIRITUAL", // máx. 25 caracteres, sem acentos
  merchantCity: "SAO PAULO",       // máx. 15 caracteres, sem acentos
```

Nesse modo a página gera na hora o **QR Code** e o código **"PIX copia e cola"** no padrão
BR Code oficial do Banco Central, direto para a sua chave, sem intermediário e sem taxa.

### Pedido de oração

Em ambos os modos, o pedido de oração é enviado para o número configurado em `whatsapp`
(formato: DDI+DDD+número, só dígitos, ex.: `5511999999999`).
