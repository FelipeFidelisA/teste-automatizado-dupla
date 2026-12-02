# Atividade 2: Teste Automatizado no Navegador

**Dupla:** Felipe Fidelis Almeida Rodrigues e Iago José Vieira de Araujo
**Usuários do GitHub:** @FelipeFidelisA e @iagojv
**Curso:** Bacharelado em Sistemas de Informação, 8º período
**Disciplina:** Teste de Software
**Ferramenta:** Gravador (Recorder) do Google Chrome, versão 158.0.8127.38
**Sistema testado:** SauceDemo (https://www.saucedemo.com/)
**Data da execução:** 01/12/2026

## Classificação do teste
| Critério | Rótulo | Justificativa |
| --- | --- | --- |
| Nível | Sistema | Testamos a loja inteira pelo navegador, do login à finalização da compra, como um cliente real usaria. |
| Objetivo | Funcional | Verificamos se as funções principais da loja (login, erro de autenticação, carrinho e compra) funcionam como deveriam. |
| Visão do código | Caixa-preta | Avaliamos apenas as telas, entradas e saídas exibidas no navegador, sem acesso ao código-fonte do SauceDemo. |
| Execução | Dinâmico | O sistema foi executado de verdade durante cada reprodução dos testes na loja. |
| Modo | Automatizado | O Gravador do Chrome executa os passos gravados e confere as verificações (`waitForElement`) sem intervenção manual. |
| Motivo | Teste novo e regressão | Primeiro criamos e reproduzimos os 4 testes com `standard_user`; depois os repetimos com `problem_user` para verificar se algo quebrou. |

## Testes automatizados
| ID | O que o teste faz | Verificação (resultado esperado) | Arquivo |
| --- | --- | --- | --- |
| TA-01 | Entra na loja com `standard_user` e `secret_sauce` | O título `Products` aparece na página de produtos | gravacoes/ta-01.json |
| TA-02 | Tenta entrar com `standard_user` e `senha_errada` | A mensagem de erro `Epic sadface: Username and password do not match any user in this service` aparece na tela de login | gravacoes/ta-02.json |
| TA-03 | Entra com `standard_user` e clica em `Add to cart` no produto Sauce Labs Backpack | O ícone do carrinho mostra o número `1` | gravacoes/ta-03.json |
| TA-04 | Entra com `standard_user`, adiciona a mochila ao carrinho, preenche o checkout (`Ana`, `Silva`, `75460000`) e conclui a compra | Aparece a mensagem `Thank you for your order!` na tela de conclusão | gravacoes/ta-04.json |

## Resultados
| Teste | standard_user | problem_user | Observação |
| --- | --- | --- | --- |
| TA-01 | Passou | Passou | Com `problem_user`, o login exibe o título `Products`, mas todas as imagens dos produtos estão erradas (mesmo cachorro); a verificação apenas do título não capturou esse defeito visual. |
| TA-02 | Passou | Não se aplica | Teste negativo com senha incorreta; não se aplica à regressão com `problem_user`. |
| TA-03 | Passou | Passou | O produto Sauce Labs Backpack foi adicionado e o contador do carrinho mostrou `1` com ambos os usuários. |
| TA-04 | Passou | Falhou | Com `problem_user`, o teste parou no passo 17 (`click` em `Finish` / `#finish`): ao digitar `Silva` em *Last Name*, o texto sobrescreveu *First Name*, deixando *Last Name* vazio e exibindo `Error: Last Name is required` ao clicar em `Continue`. |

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
https://github.com/FelipeFidelisA/teste-automatizado-dupla/issues/1

## Como reproduzir estes testes
1. Abra o Google Chrome em https://www.saucedemo.com/
2. Abra as Ferramentas do desenvolvedor e o painel Recorder
3. Clique em Import e escolha um arquivo da pasta gravacoes
4. Clique em Replay

## Respostas às perguntas para refletir
1. Mudou o **modo**, que passou de **manual** para **automatizado** (executado pelo Gravador do Chrome), e o **motivo** passou a contemplar **teste novo e regressão** (ao repetir os testes com `problem_user`). Continuaram iguais o nível (**sistema**), o objetivo (**funcional**), a visão do código (**caixa-preta**) e a execução (**dinâmico**).
2. A verificação (asserção) traduz o resultado esperado para a ferramenta conferir automaticamente se o sistema respondeu corretamente. Sem ela, o teste apenas repetiria cliques e digitações sem saber se deu certo ou errado, deixando passar falhas silenciosas quando a tela seguinte continuasse clicável.
3. O **TA-04** falhou com o `problem_user` no passo 17 (`click` no botão `Finish` / `#finish`), porque ao preencher *Last Name* o texto sobrescreve *First Name*, o sobrenome fica vazio e a loja barra o avanço com `Error: Last Name is required`. Já o defeito das imagens erradas dos produtos (todas mostrando o cachorro, conhecido do CT-04 da atividade anterior) não foi percebido pela automação no TA-01 porque a verificação conferia apenas se o título `Products` aparecia, e não o endereço (`src`) ou o conteúdo das imagens.
4. Vale a pena automatizar testes repetitivos, estáveis e críticos para regressão (por exemplo, o fluxo completo de login, carrinho e finalização de compra após cada atualização). O teste manual é melhor em exploração, avaliação de usabilidade ou inspeções visuais que exigem julgamento humano (por exemplo, conferir se a foto de um produto corresponde de fato ao item anunciado).
5. Se a loja recebesse uma versão nova toda semana, bastaria importar os arquivos `.json` no Chrome Recorder e clicar em **Replay** para reexecutar todos os testes de regressão em poucos segundos, sempre da mesma forma e sem esforço manual repetitivo, identificando rapidamente se alguma atualização quebrou o login, o carrinho ou o checkout.
