# Roteiro: Street2Glory (jogo online de futebol de rua)

Leia AGENT_BRIEF.md primeiro: as ferramentas, as regras e o relatório final de lá
valem todos. Aqui mudam o objetivo, o cadastro, os limites e o idioma do
relatório. Onde este roteiro e o AGENT_BRIEF.md discordarem, vale este.

## O que é o site

Um jogo de navegador em português do Brasil. O jogador cria um atleta de
futebol de rua, treina, cumpre missões, joga o rachão, entra numa equipe e
disputa uma liga com partidas em horário marcado. É um jogo **ao vivo, com
jogadores de verdade**: você é um jogador novo, chegando deslogado.

## Cadastro

- Cadastre-se como jogador novo. O cadastro pede só e-mail e senha.
- E-mail: `success+<persona>-<4 algarismos que você escolher>@simulator.amazonses.com`.
  Os algarismos evitam "e-mail já cadastrado" quando o teste roda de novo.
- Senha: invente uma de 14 caracteres, com letras e algarismos. Não escreva a
  senha no relatório nem em `findings.json`.
- Nome do atleta, da equipe ou do usuário: comece sempre por `QA`
  (por exemplo `QA Caio`), para o dono do jogo achar e apagar depois. Se o campo
  não aceitar, relate e use o nome mais parecido que passar.
- Nunca use dado de pessoa real: nome completo, telefone, CPF, cartão.
- Se o cadastro pedir confirmação por e-mail, login por rede social ou qualquer
  coisa que você não consiga fazer, isso é um achado `blocker`: relate, teste o
  que der sem conta (entrada, guia, demo) e encerre.

## Limites: só o seu próprio atleta

Outras pessoas jogam aqui. Você pode **abrir e ler qualquer tela**, mas só
confirma ações que mexem no seu próprio atleta.

Pode fazer:
- Criar e editar o seu atleta, ver atributos, armário e inventário.
- Começar e gerenciar treinos.
- Abrir missões e resgatar as recompensas do seu atleta.
- Ver equipe, escalação, liga, rankings, partidas, notificações, guia e o demo.
- Fechar avisos e janelas de novidades.

Nunca faça (abra a tela, olhe, tire o screenshot e volte):
- Escrever no chat, em mensagens ou em qualquer campo que outro jogador leia.
- Pedir, aceitar ou recusar amizade; convidar ou expulsar alguém de equipe.
- Comprar, vender ou dar lance no Mercado. Comprar na Street Shop ou no VIP,
  nem com moedas do jogo. Diante de uma tela de pagamento: screenshot e voltar.
- Começar rachão ou partida contra outra pessoa. Só comece uma partida se a tela
  disser com clareza que é contra o computador; na dúvida, não comece e relate
  que a tela não deixa claro contra quem se joga.
- Entrar numa equipe de outros jogadores, a não ser que o jogo obrigue para
  continuar. Se obrigar, escolha a opção padrão e não mexa em nada da equipe.
- Seguir links para fora do site (redes sociais, lojas). Anote para onde iam.

Se o único caminho para avançar for uma ação proibida, pare ali: isso é um
achado, não um motivo para quebrar a regra.

## Objetivo, como a sua persona

1. Entrada, deslogado: dá para entender o que é o jogo e como começar?
2. Cadastro e criação do atleta, até a tela inicial do jogo.
3. O `goal` da sua persona em personas.json.
4. Na tela inicial: o que fazer primeiro? Próximo jogo, energia e treino estão
   claros para quem acabou de chegar?
5. Uma volta pelo menu inteiro, uma tela de cada vez, dentro dos limites acima.
6. Recarregar a página (`reload`): você continua logado e no mesmo lugar?

## O que olhar com mais atenção

- Celular: texto cortado, botão fora da tela, rolagem para o lado, menu que
  cobre o conteúdo, janela que não fecha, conteúdo embaixo do teclado.
- Contadores e horários: fazem sentido? Dizem o fuso?
- Termos do jogo sem explicação para um novato (OVR, rachão, energia,
  reputação, consumíveis).
- Erros e telas vazias: senha curta, e-mail inválido, e-mail repetido, listas
  sem nada.
- Toque: alvos pequenos, botões colados, ações sem confirmação nem desfazer.
- Contraste aumentado e movimento reduzido, se forem os da sua persona: dá para
  ler tudo? Alguma animação continua rodando?

## Orçamento

Cerca de 45 ações, em vez das 30 do AGENT_BRIEF.md: o cadastro e a criação do
atleta consomem as primeiras.

## Relatório

Escreva `report.md` e os títulos de `findings.json` em português do Brasil.
Mantenha em inglês só os valores de `severity` (`blocker`, `major`, `minor`,
`cosmetic`), como em AGENT_BRIEF.md. No fim do `report.md`, acrescente uma linha
com o e-mail e o nome do atleta que você criou, para a limpeza.
