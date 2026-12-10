# Atividade 2: Teste Automatizado no Navegador

**Dupla:** Luiz Felipe Papa da Fonseca (matrícula 2023103202030030)
**Usuários do GitHub:** @fonslu
**Curso:** Bacharelado em Sistemas de Informação, 8º período
**Disciplina:** Teste de Software
**Ferramenta:** Gravador (Recorder) do Google Chrome, versão 157
**Sistema testado:** SauceDemo (https://www.saucedemo.com/)
**Data da execução:** 10/12/2026

## Classificação do teste
| Critério | Rótulo | Justificativa |
| --- | --- | --- |
| Nível | Sistema | Cada teste atravessa a loja inteira pelo navegador, do login até o resultado final. |
| Objetivo | Funcional | Verifica se login, carrinho e finalização da compra entregam o comportamento esperado. |
| Visão do código | Caixa-preta | Só entram dados pela tela e só se confere o que a tela mostra; o código da loja não é visto. |
| Execução | Dinâmico | A loja roda de verdade em cada reprodução da gravação. |
| Modo | Automatizado | O Recorder executa os passos sozinho e confere a verificação no fim. |
| Motivo | Teste novo e regressão | As gravações foram criadas agora e depois repetidas com o `problem_user` para ver o que quebra. |

## Testes automatizados
Cada teste termina com uma verificação (`waitForElement`) que exige o elemento na tela com o texto exato.

| ID | O que o teste faz | Verificação (resultado esperado) | Arquivo |
| --- | --- | --- | --- |
| TA-01 | Entra com `standard_user` e `secret_sauce` | O título da página é "Products" | [gravacoes/ta-01.json](gravacoes/ta-01.json) |
| TA-02 | Tenta entrar com `standard_user` e `senha_errada` | Aparece "Epic sadface: Username and password do not match any user in this service" | [gravacoes/ta-02.json](gravacoes/ta-02.json) |
| TA-03 | Entra e clica em Add to cart na Sauce Labs Backpack | O ícone do carrinho mostra "1" | [gravacoes/ta-03.json](gravacoes/ta-03.json) |
| TA-04 | Entra, adiciona a mochila, preenche o checkout e finaliza | Aparece "Thank you for your order!" | [gravacoes/ta-04.json](gravacoes/ta-04.json) |

As cópias com `problem_user` estão em `gravacoes/ta-01-problem-user.json`, `gravacoes/ta-03-problem-user.json` e `gravacoes/ta-04-problem-user.json`.

## Resultados
| Teste | standard_user | problem_user | Observação |
| --- | --- | --- | --- |
| TA-01 | Passou | Passou | O login entra na página de produtos, mas todas as fotos viram o mesmo cachorro. A verificação olha só o título e não acusa. |
| TA-02 | Passou | Não se aplica | O teste já usa uma senha errada de propósito. |
| TA-03 | Passou | Passou | O carrinho mostra 1, mesmo com as fotos trocadas. |
| TA-04 | Passou | Falhou | Parou no passo 18 de 19 (Click em Finish). Na tela: "Error: Last Name is required". |

## Evidências
![TA-01](evidencias/ta-01-passou.png)
![TA-02](evidencias/ta-02-passou.png)
![TA-03](evidencias/ta-03-passou.png)
![TA-04](evidencias/ta-04-passou.png)
![TA-01 problem_user](evidencias/ta-01-problem-user.png)
![TA-03 problem_user](evidencias/ta-03-problem-user.png)
![TA-04 problem_user](evidencias/ta-04-problem-user.png)

Vídeo da reprodução: [evidencias/reproducao-standard-user.mp4](evidencias/reproducao-standard-user.mp4)

## Defeito encontrado
https://github.com/fonslu/teste-automatizado-dupla/issues/1

## Como reproduzir estes testes
1. Abra o Google Chrome em https://www.saucedemo.com/
2. Abra as Ferramentas do desenvolvedor e o painel Recorder
3. Clique em Import e escolha um arquivo da pasta gravacoes
4. Clique em Replay

## Respostas às perguntas para refletir
1. Só o modo mudou de verdade: na primeira atividade eu executava e conferia cada passo, e agora o Recorder faz isso, então o teste passou de manual para automatizado. O motivo ganhou a regressão, porque as mesmas gravações rodaram de novo com o `problem_user`. Continuaram iguais o nível (sistema), o objetivo (funcional), a visão do código (caixa-preta) e a execução (dinâmico).
2. A verificação é o resultado esperado escrito de um jeito que a ferramenta entende. Sem ela, o Recorder só repete cliques: se todos os botões existirem, o teste termina verde mesmo que a tela mostre a coisa errada. Um TA-02 sem verificação, por exemplo, passaria mesmo se a loja deixasse entrar com a senha errada.
3. Falhou o TA-04, no passo 18 de 19, o clique em Finish. Com o `problem_user`, o sobrenome vai parar no campo First Name, o Last Name fica vazio, a loja barra o formulário e o botão Finish nunca aparece. As fotos repetidas dos produtos, que achei na atividade anterior, passaram despercebidas: o TA-01 só confere o título e o TA-03 só confere o número do carrinho, e nenhum dos dois olha as imagens.
4. Compensa automatizar o que é repetido sempre e tem resultado objetivo, como login e compra a cada versão nova da loja. O teste manual é melhor quando é preciso olhar e julgar, ou explorar sem roteiro, como perceber que a foto do produto não combina com o nome.
5. A cada versão nova, a equipe importaria os arquivos `.json` e daria Replay, sem refazer nenhum passo à mão. Se um teste que passava começasse a falhar, o próprio Recorder mostraria o passo que quebrou, e o defeito apareceria no mesmo dia.
