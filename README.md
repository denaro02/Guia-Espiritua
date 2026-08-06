# Guia-Espiritua

## Páginas

- **`index.html.html`** — Landing page "50 Orações Poderosas" (checkout PerfectPay).
- **`dizimos.html`** — Página de **Dízimos & Ofertas** com PIX automático e pedido de oração.

## Como configurar a página de dízimos

Abra o arquivo `dizimos.html` e localize o bloco `CONFIG` no início do `<script>` (perto do fim do arquivo):

```js
var CONFIG = {
  pixKey: "SUA-CHAVE-PIX-AQUI",      // sua chave PIX (e-mail, CPF/CNPJ, telefone ou aleatória)
  merchantName: "GUIA ESPIRITUAL",   // nome do recebedor (máx. 25 caracteres, sem acentos)
  merchantCity: "SAO PAULO",         // cidade do recebedor (máx. 15 caracteres, sem acentos)
  whatsapp: "5511999999999"          // WhatsApp que recebe os pedidos de oração (DDI+DDD+número)
};
```

Substitua pelos seus dados e publique. Funcionamento:

- O visitante escolhe **Dízimo** ou **Oferta**, seleciona um valor (R$ 10 a R$ 200 ou valor livre)
  e a página gera na hora o **QR Code** e o código **"PIX copia e cola"** — no padrão BR Code
  oficial do Banco Central, direto para a sua chave, **sem intermediário e sem taxa de plataforma**.
- O pedido de oração é enviado direto para o seu **WhatsApp**.

> Importante: enquanto `pixKey` estiver com o valor de exemplo, o botão "Gerar PIX" exibe um
> aviso de configuração em vez de gerar o código.
