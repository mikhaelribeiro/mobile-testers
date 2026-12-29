# Roteiro: Street2Glory — teste de jogabilidade em equipe

Leia AGENT_BRIEF.md primeiro: as ferramentas, as regras e o relatório final de lá
valem todos. Aqui mudam o objetivo, o cadastro, os limites e o idioma do
relatório. Onde este roteiro e o AGENT_BRIEF.md discordarem, vale este.

## O que é o site

Um jogo de navegador em português do Brasil. O jogador cria um atleta de futebol
de rua, treina, cumpre missões, joga o rachão, **entra numa equipe** e disputa
partidas. É um jogo **ao vivo, com jogadores de verdade**. Desta vez o foco é a
**jogabilidade em equipe**: entrar num time e jogar, caçando bugs e erros.

## Cadastro (conta nova)

- Cadastre-se como jogador novo. O cadastro pede só e-mail e senha.
- E-mail: `success+<persona>-<4 algarismos que você escolher>@simulator.amazonses.com`.
  Os algarismos evitam "e-mail já cadastrado" quando o teste roda de novo.
- Senha: invente uma de 16 caracteres, com letras e algarismos. Não escreva a
  senha no relatório nem em `findings.json`.
- Nome do atleta e do usuário: comece sempre por `QA` (por exemplo `QA Caio`),
  para o dono do jogo achar e apagar depois. Se o campo não aceitar, relate e use
  o nome mais parecido que passar.
- Nunca use dado de pessoa real: nome completo, telefone, CPF, cartão.
- Se o cadastro pedir confirmação por e-mail, login por rede social ou algo que
  você não consiga fazer, isso é um achado `blocker`: relate e encerre o que der.

## Posição e arquétipo do atleta (importante)

Crie o atleta na **posição indicada no `goal` da sua persona** (ALA, PIVÔ,
GOLEIRO ou FIXO). Se o jogo não tiver exatamente essa posição, escolha a mais
próxima e **diga qual escolheu e por quê**.

Na criação, o jogo também deve oferecer um **arquétipo** (estilo de jogo /
perfil do atleta), às vezes com arquétipos novos. Se houver essa escolha:
- **liste todos os arquétipos que aparecem** para a sua posição;
- **escolha um** — de preferência um dos **mais novos ou menos óbvios**, e um
  diferente do que as outras personas provavelmente pegariam, para dar variedade;
- diga qual escolheu e o que o jogo falou que esse arquétipo muda.
- Teste também a troca de arquétipo: ao alternar entre eles na tela de criação,
  os atributos e a descrição mudam como deveriam? Algum trava, repete ou some?

No relatório, anote com cuidado, para o dono comparar posições e arquétipos:
- a posição e o **arquétipo** finais do atleta, e a lista de arquétipos oferecidos;
- o **OVR inicial**;
- os **principais atributos e seus valores** logo após a criação (copie os
  números que aparecem), e como o jogo distribui/pesa os atributos para essa
  posição e arquétipo (o que ele diz ser forte ou fraco).

## Entrar no time CANHOTOS FC

1. Depois de criar o atleta, procure o time **CANHOTOS FC** (busca de equipes,
   "Equipes recrutando" ou equivalente) e **solicite entrada** (botão
   "Candidatar" ou parecido).
2. Se **entrar na hora**: teste como membro — telas da equipe, escalação, elenco,
   e uma **partida da equipe contra o computador ou um time marcado como BOT**.
3. Se a entrada **ficar pendente** (precisa o dono aprovar): relate que ficou
   pendente, **anote o nome e o número do seu atleta** para o dono convidar, e
   siga testando o que der sozinho (treino, missões, partidas avulsas contra o
   computador).
4. **Não crie um time novo.** Se não achar nem conseguir solicitar entrada no
   CANHOTOS FC, relate isso como achado e continue.

## Limites

Pode fazer (é o foco do teste):
- Criar e editar o seu atleta; treinar; abrir missões e resgatar recompensas.
- Solicitar entrada no CANHOTOS FC e usar as telas de equipe/escalação.
- Jogar rachão e partidas **só contra o computador ou times marcados como BOT**.
  Em cada partida, antes de começar, confirme pela tela que o adversário é
  computador/BOT; tire screenshot mostrando isso.
- Fechar avisos e janelas de novidades.

Nunca faça (abra a tela, olhe, tire o screenshot e volte):
- Começar rachão ou partida **contra um time de pessoas reais**. Se a tela não
  deixar claro contra quem se joga, **não comece** e relate.
- Escrever no chat, em mensagens ou em qualquer campo que outro jogador leia.
- Pedir, aceitar ou recusar amizade; convidar ou expulsar alguém de equipe.
- Comprar, vender ou dar lance no Mercado. Comprar na Street Shop ou no VIP, nem
  com moedas do jogo. Diante de uma tela de pagamento: screenshot e voltar.
- Seguir links para fora do site (redes sociais, lojas). Anote para onde iam.

Se o único caminho para avançar for uma ação proibida, pare ali: isso é um
achado, não um motivo para quebrar a regra.

## Caçar bugs (faça de propósito)

Além de jogar normal, provoque situações que costumam quebrar o jogo e tire
screenshot do que acontecer:
- Tocar duas vezes rápido no mesmo botão (treino, confirmar, candidatar).
- Voltar (botão voltar do navegador) no meio de uma ação e seguir em frente.
- Recarregar a página durante um treino, uma partida ou um formulário.
- Mandar campos vazios, textos enormes, emoji, espaços e caracteres estranhos.
- Tocar em botões que parecem desativados; abrir a mesma tela por caminhos
  diferentes; abrir uma partida e sair no meio.
- Reparar em números que não batem (energia, OVR, moedas, placar, cronômetro).

## Objetivo, como a sua persona

1. Cadastro e criação do atleta na posição indicada, anotando OVR e atributos.
2. Solicitar entrada no CANHOTOS FC (ver seção acima).
3. O `goal` da sua persona em personas.json.
4. Jogar: treino, missões e pelo menos uma partida contra o computador/BOT.
5. Recarregar a página (`reload`) em algum ponto: continua logado e no mesmo lugar?

## O que olhar com mais atenção

- Celular: texto cortado, botão fora da tela, rolagem para o lado, menu que cobre
  o conteúdo, janela que não fecha, conteúdo embaixo do teclado.
- Partida: placar, cronômetro, controles, se dá para sair, se trava ou repete.
- Atributos por posição: fazem sentido para ALA/PIVÔ/GOLEIRO/FIXO?
- Contadores e horários: fazem sentido? Dizem o fuso?
- Termos do jogo sem explicação para um novato (OVR, rachão, energia, reputação).
- Contraste aumentado e movimento reduzido, se forem os da sua persona.

## Orçamento

Cerca de 70 ações, em vez das 30 do AGENT_BRIEF.md: cadastro, criação do atleta,
entrada no time e as partidas consomem bastante. Priorize, nesta ordem: criar o
atleta na posição certa → solicitar entrada no CANHOTOS FC → jogar uma partida
contra o computador/BOT → caçar bugs.

## Relatório

Escreva `report.md` e os títulos de `findings.json` em português do Brasil.
Mantenha em inglês só os valores de `severity` (`blocker`, `major`, `minor`,
`cosmetic`). No `report.md`, inclua uma seção curta "Atleta criado" com posição,
OVR inicial e atributos, e o estado da entrada no CANHOTOS FC (entrou ou ficou
pendente). No fim, acrescente uma linha com o e-mail, o nome e o número do atleta
que você criou e a posição, para a limpeza e para o convite ao time.
