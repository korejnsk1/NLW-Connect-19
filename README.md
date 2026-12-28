# CodeCraft Summit 2025 · NLW Connect 19

Página de inscrição para um evento fictício, feita com HTML, CSS e JavaScript puro. Ao reconhecer o e-mail de um participante, a página mostra um link de convite e quantas pessoas se inscreveram por indicação dele.

## Como testar

1. Baixe o projeto ou clone o repositório com `git clone https://github.com/korejnsk1/NLW-Connect-19.git`.
2. Abra [index.html](./index.html) no navegador. A página dispensa instalação de pacotes e servidor local. As fontes e imagens são carregadas pela internet.
3. Digite `test@test.com` e um telefone fictício, como `912345678`. Clique em **Confirmar**.
4. Confira se o link termina em `?ref=100` e se o contador mostra **1**. Clique no título **CodeCraft Summit 2025** para voltar ao formulário.

## Como funciona a indicação

Cada participante tem um código (`ref`). O contador soma os registros em que `refBy` corresponde a esse código. Assim, se uma pessoa convida outra e esta convida uma terceira, cada uma das duas primeiras recebe uma indicação direta.

| E-mail de demonstração | Código | Indicações diretas |
| --- | --- | --- |
| `test@test.com` | 100 | 1 |
| `tust@tust.com` | 200 | 1 |
| `tost@tost.com` | 300 | 0 |

Os dados ficam em memória e os links são ilustrativos. O formulário só funciona com os e-mails da tabela. Em [index.js](./index.js), a condição `if (true)` faz o formulário tentar mostrar o convite mesmo quando a busca não encontra o participante. Nesse caso, a página gera um erro e o cadastro não é salvo.

## Arquivos do projeto

- [index.html](./index.html) define o cabeçalho e o espaço onde as telas aparecem.
- [index.css](./index.css) contém os estilos do formulário e da tela de convite.
- [index.js](./index.js) controla as telas, a busca por e-mail e a contagem de indicações.
- [index.md](./index.md) reúne as anotações de estudo sobre HTML, CSS e JavaScript.
