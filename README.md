# Bingo Online

Bingo de 75 pedras que roda direto no navegador, sem instalar nada:

- **Anfitrião** cria uma sala, compartilha o link ou o QR Code e sorteia as pedras
  (manual ou automático, com anúncio em voz alta se quiser).
- **Participantes** abrem o link no celular, recebem a própria cartela 5×5
  (B 1–15 · I 16–30 · N 31–45 · G 46–60 · O 61–75, centro livre) e marcam
  tocando nos números conforme as pedras saem.
- **Cada linha, coluna ou diagonal fechada vale um bingo**, e a mesma pessoa
  pode bingar várias vezes na mesma rodada: ao fechar uma nova, o participante
  aperta **GRITAR BINGO!** de novo para contar. Assim que alguém fecha uma
  linha, coluna ou diagonal, **só quem está sorteando as pedras é avisado
  automaticamente** (som, vibração e aviso na tela dele com o nome de quem
  bingou), mesmo antes do grito — os outros participantes não são avisados
  dos bingos alheios nem veem o placar; cada um vê só a própria cartela e
  quantos bingos ele mesmo fez;
  o grito do participante continua sendo o que conta o bingo no placar, com a
  cartela conferida contra as pedras sorteadas — e se a pessoa esquecer de
  gritar, o anfitrião pode contar pelo aviso. O jogo continua
  sorteando e um **placar** mostra quantos bingos cada um já fez (com a
  contagem separada de linhas, colunas e diagonais). A mesma linha não conta
  duas vezes para a mesma pessoa.
- O anfitrião vê quantos participantes estão na sala, pode desfazer a última
  pedra e começar uma nova rodada (todo mundo recebe cartela nova).

## Como usar

1. Abra a página publicada (GitHub Pages) e toque em **Criar sala e sortear**.
2. Mande o link da sala para o pessoal (botão de compartilhar, WhatsApp ou QR Code).
3. Cada participante abre o link, digita o nome e pega a cartela.
4. Sorteie as pedras. Quem fechar linha/coluna/diagonal/cartela cheia grita bingo.

Quem entrar atrasado já vê todas as pedras que saíram. Se a página fechar e
reabrir, a cartela e as marcações continuam salvas no aparelho.

## Como funciona

É um site estático de um arquivo só (`index.html`), hospedado no GitHub Pages.
A sincronização ao vivo entre os celulares (pedras sorteadas, presença dos
participantes e gritos de bingo) usa canais públicos gratuitos, todos ao mesmo
tempo — se um cair, o jogo segue pelos outros: MQTT sobre WebSocket (EMQX,
HiveMQ e Eclipse, tópico `bingo-online/v1/<SALA>/...`) e um canal HTTPS comum
(ntfy.sh, tópico `bingo-online-<sala>`), que funciona até em rede que bloqueia
as portas dos demais. O estado da rodada fica retido nos canais, por isso quem
entra depois já recebe o andamento da partida. Não há servidor próprio nem
cadastro: o código da sala (6 caracteres) é a chave de acesso, então
compartilhe o link só com quem vai jogar.
