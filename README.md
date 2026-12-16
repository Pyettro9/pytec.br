# PyTec — site

Site institucional da PyTec: software sob medida (sites, sistemas, aplicativos, lojas virtuais, agentes de IA e automações).

## Arquivos

- `index.html` — o site inteiro (HTML, CSS e JavaScript num arquivo só)
- `logo-original.webp` — logo da PyTec (também usada como ícone da aba)

## Recursos

- Abertura animada com a assinatura sendo escrita (botão "Pular")
- Fundo de pontos animado em toda a página, que reage ao mouse
- Topo com janela de código e painel que se mexem com o mouse
- Cartões de serviços com luz que segue o cursor e inclinação 3D
- "Como funciona" com linha que muda de cor conforme o mouse (computador) ou a rolagem (celular, linha vertical com seta)
- Respeita a opção de reduzir animações do sistema

## Como ver

Abra o `index.html` num servidor local (a logo é processada no navegador e precisa ser servida pelo mesmo endereço):

```
npx serve .
```

## Antes de publicar

Troque os contatos de exemplo no `index.html`:

- `https://wa.me/5500000000000` → número de WhatsApp da PyTec
- `https://instagram.com/` e `https://linkedin.com/` → perfis da PyTec

Para hospedar de graça, ative o GitHub Pages em **Settings → Pages** (branch `main`, pasta raiz).
