# Física Óptica, Limites de Câmera, Luzes Difíceis e Edição Nano Banana

Use esta referência para aplicar limites reais de câmera (quebrando HDR plano), controlar luzes difíceis, calibrar a família Gemini Nano Banana (2, 2.1, Pro e 3) e executar edições Nível 3 com alta fidelidade.

## 1. Limites Físicos da Câmera (O Que Dá "Cara de Foto Real")

- **Faixa dinâmica real e exposição antes de textura (contra HDR plano):** declare onde altas luzes perdem microdetalhe (`estouro leve branco puro` em janelas/céu ou áreas iluminadas da pele) e onde dobras profundas na sombra perdem textura com **ruído fino de luminância**.
- **Lei do inverso do quadrado (`1/d²`):** a luz de janela ou luminária cai rápido com a distância, iluminando superfícies próximas e escurecendo o fundo organicamente.
- **Óptica verificada:** `24-26 mm de celular` (`~f/6.3` eq.) para foco profundo com fundo reconhecível; `24 mm tilt-shift na altura do peito` para verticais retas em interiores; `35/50 mm` para queda gradual de foco; `100 mm macro f/8` para chanfros e cáusticas em vidro.
- **Reforço de altura/ângulo:** abra declarando ângulos baixos/altos com âncora física (`câmera na altura do joelho`), impedindo NB2.1 e Pro de voltarem à altura dos olhos.

## 2. Luzes Difíceis (Estado 100% Positivo)

Nomeie **todas** as fontes ativas, direção física e dureza para evitar preenchimento de estúdio fantasma:

- **Coerência de balanço de branco:** nunca misture `"balanço de branco neutro"` com `"luz quente de fim de tarde"`. Para preservar calor dourado, use `"balanço de branco daylight (5500K) preservando o calor dourado do fim de tarde"`; para neutralizar viés amarelado em cenas neutras, use `"temperatura de cor 6500K, balanço de luz do dia neutro com brancos puros"`.
- **Luz mista (janela + lâmpada interna):** atribua cada fonte à sua superfície (`luz fria difusa da janela à esquerda no rosto e luz quente localizada de uma luminária aquecendo apenas a parede à direita`).
- **Sol duro do meio-dia:** especifique `luz solar direta forte projetando sombras curtas, escuras e de bordas bem nítidas e alto contraste` (evita que o NB3 amacie sombras duras).
- **Flash direto na câmera:** especifique `flash direto na câmera com luz frontal dura, contorno de sombra nítida na parede logo atrás, pele levemente superexposta e fundo caindo rapidamente no escuro`.
- **Noite urbana real:** ancore `céu noturno totalmente escuro, ambiente iluminado exclusivamente pela luminária de mesa quente` ou `único poste de vapor de sódio âmbar refletido no asfalto molhado`.
- **Contraluz real:** declare `forte contraluz desenhando contorno luminoso nos cabelos e ombros enquanto o rosto permanece naturalmente na penumbra mais escura sob iluminação estritamente traseira`.
- **Coerência 3D:** sombras de contato firmes sob todo apoio, reflexo idêntico da fonte nos dois olhos e em vidros/espelhos, linhas arquitetônicas contínuas atrás de objetos e horário comum em relógios (`14:25`, `09:40`).

## 3. Materiais Difíceis e Atmosfera Isolada (NB3)

- **Atmosfera em frase própria (NB3):** exemplo concreto: `Poças no asfalto molhado espelham as luzes das vitrines com leves ondulações ao redor dos passos.`
- **Vidro, metal e vapor:** combine geometria chanfrada + luz lateral/traseira + cáusticas em vidro; diferencie `aço escovado`, `cromo polido` e `metal fosco` com luz ampla a 45 graus; use luz lateral/traseira para condensação e vapor. Para refração complexa em vidro ou múltiplos espelhos, use blocagem 3D simples como referência guia no I2I.

## 4. Edição Nível 3, Referências Múltiplas e Anti-Deriva

Aplique o contrato Nível 3 do `SKILL.md` (Slot 1 base, 1 mudança concreta, rótulo preservado sem redigitação e Cláusula de Preservação) somando os protocolos do NB3:

- **Consistência facial e produtos:** para rostos em ângulos extremos, envie 2 a 3 fotos **separadas em alta resolução** (1024 a 2048 px: frente, 3/4, perfil) em vez de comprimir tudo em uma única folha. Em produtos, use fotos isoladas (fundo branco ou PNG transparente).
- **Expressão, restauração e troca de fundo:** em sorriso ou restauração, descreva o movimento muscular específico e trave invariantes (idade, formato dos olhos, assimetrias). Em troca de fundo ou fusão entre luz fria e quente, exija adaptação da **luz de recorte (*rim light*)** no cabelo/ombros e reluminação da pele mantendo a pigmentação original.
- **Anti-deriva (`v0`), 2 entradas anotadas e `upscale` direto:** no NB3, microtexturas suavizam já no 3º turno encadeado (~22 níveis RGB de desvio no 4º turno); explore em turnos, mas consolide a entrega final voltando à `v0` em 1 passe. Em edições anotadas, envie `Imagem 1` limpa + `Imagem 2` marcada com círculo ou seta vermelha saturada (3 a 6 px) descrevendo a cena final limpa e íntegra. Valide em `1K`/`2K` nativo e faça **1 único `upscale` direto** para `4K`/`8K`.

## 5. Matriz de Iteração (Uma Variável por Vez)

| Sintoma observado | Correção cirúrgica positiva |
| :--- | :--- |
| Microcontraste/nitidez excessivos ou HDR (NB3) | Passe 2: `"Mantenha pessoa, pose, roupa e composição; reduza apenas o microcontraste e a nitidez de borda, suavize os brilhos e deixe a iluminação como uma foto comum de celular."` |
| Pele cerosa ou pose travada no NB3 | 1 pista localizada (rubor leve nas narinas ou brilho suave na ponte do nariz), contraste orgânico nos meios-tons e ângulo/giro de ombro fora do centro. |
| Sub-edição (*lazy editing*) | Troque ordens vagas pela descrição concreta do estado final pronto (cor, acabamento, sombra e posição). |
| Noite clara demais ou parada no crepúsculo | Declare céu e janelas totalmente escuros com iluminação exclusiva das fontes práticas nomeadas. |
| Neblina, chuva ou reflexo sumiu | Mova o fenômeno para frase própria independente descrevendo superfícies molhadas e reflexos. |
| Sombra dura saiu macia no NB3 | Declare sombras projetadas curtas, escuras e de bordas nítidas e alto contraste. |
| Recorte colado no fundo | Unifique sujeito e cenário sob a mesma luz nomeada, com *rim light* adaptada no cabelo/ombros e sombra de contato firme. |
| Texto ou logo inventado em embalagem/pôster | Declare áreas, bordas e cantos totalmente limpos e vazios, contendo apenas o título literal entre aspas. |
| Grade/mosaico ou perda de detalhe | Recomece da imagem original limpa (`v0`) consolidando as mudanças em 1 passe direto. |
