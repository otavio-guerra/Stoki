<img src="img/icon.svg" alt="" width="72">

# Stoki

**O estoque do seu bar sem vazamento.** App web para bares e restaurantes: mostra o que vence primeiro, o que comprar e quanto dinheiro está parado na prateleira.

**[Conhecer o Stoki](https://usestoki.vercel.app)**

> Produto comercial em preparação. Este repositório é a apresentação do projeto; o código-fonte não é público.

![Painel do Stoki com o que fazer agora](img/painel.png)

## O problema
Caixa vencendo no fundo da câmara, compra no chute, prato sem custo calculado. Esse dinheiro sai do lucro sem ninguém anotar.

## O que o Stoki faz
- **Validade:** avisa antes de vencer e manda usar primeiro o lote que vence antes.
- **Compras:** monta a lista pelo ritmo real de saída e envia o pedido ao fornecedor pelo WhatsApp.
- **Custo:** ficha técnica com o último preço pago e CMV de cada prato e drink, teórico e real.
- **Rastro:** toda entrada, saída e perda tem nome, hora e motivo. Nada é apagado.
- **Etiquetas:** cada lote ganha uma etiqueta com QR, lida pela câmera do celular.
- **Equipe:** dono, gerente e equipe, com aprovação do que é sensível.

| Lista de compras | Cardápio com CMV |
|---|---|
| ![Lista de compras automática](img/compras.png) | ![Cardápio com custo de cada item](img/cardapio.png) |
| **CMV teórico e real** | **Etiquetas** |
| ![Comparação entre CMV teórico e real](img/cmv.png) | ![Modelos de etiqueta com QR](img/etiquetas.png) |

![Pedidos esperando aprovação](img/aprovacoes.png)

## No celular da cozinha
| Painel | Receber | Escanear |
|---|---|---|
| ![Painel no celular](img/cel-painel.png) | ![Recebimento no celular](img/cel-receber.png) | ![Leitura de QR no celular](img/cel-escanear.png) |

<sub>Telas reais do app, com um bar de exemplo e dados fictícios.</sub>

## Como foi feito
- **Interface:** Next.js, React, TypeScript, Tailwind CSS e Motion.
- **Dados e login:** Supabase (Postgres), com cada estabelecimento isolado por regras no banco (RLS).
- **Qualidade:** regras de negócio cobertas por testes automatizados.
- **No ar:** Vercel.

## Autor
Projeto de **Otavio Guerra**, desenvolvedor. [Portfólio](https://portfolio-otavio-guerra.vercel.app)

---
© 2026 Otavio Guerra. Todos os direitos reservados. Nome, telas e textos não podem ser copiados ou reutilizados sem autorização.
