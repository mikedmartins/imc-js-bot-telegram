# Bot de IMC para Telegram

> Bot do Telegram que calcula o Índice de Massa Corporal (IMC) a partir do peso e da altura, com várias conversas ao mesmo tempo.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat&logo=telegram&logoColor=white)

## Funcionalidades

- Conversa guiada: pede o peso e depois a altura (em centímetros)
- Guarda o estado de cada conversa separadamente, então vários usuários podem usar ao mesmo tempo
- Valida os valores digitados e devolve a faixa do IMC

## Tecnologias

- Node.js
- [node-telegram-bot-api](https://github.com/yagop/node-telegram-bot-api)

## Como executar

1. Crie um bot com o [@BotFather](https://t.me/BotFather) e copie o token.
2. Instale as dependências e rode, passando o token por variável de ambiente:

```bash
npm install
export TELEGRAM_TOKEN=seu-token-aqui   # no Windows: set TELEGRAM_TOKEN=seu-token-aqui
npm start
```

## Estrutura

```
src/imc.js      bot e cálculo do IMC
package.json    dependências e script de início
```

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).

---

Feito por [Mike Martins](https://github.com/mikedmartins) · Fortaleza, CE
