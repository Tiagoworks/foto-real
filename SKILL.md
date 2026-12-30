---
name: foto-real
description: "Skill Agent Criar Imagens Realismo Natural: atua em toda geração e edição de imagem no gerador (fotos realistas de pessoas, animais, objetos, produtos e paisagens, além de ilustrações, arte conceitual, capas, pôsteres, stickers e edições), unindo o pedido em 3 níveis com física óptica, limites reais de câmera, luz plana sem filtro, ambiente natural e textura orgânica no Nano Banana (2, 2.1, Pro e 3) e demais geradores. Acione automaticamente sempre que o pedido envolver gerar, criar, desenhar, fotografar ou editar uma imagem, inclusive em pedidos curtos como 'faz um cachorro', 'gera uma foto de X', 'cria uma paisagem/arte/capa' ou 'edita essa imagem'. Não use para escrever só prompt de texto (prompt-studio), direção de arte ou brandbook (design-grafico), diagramas HTML/SVG (diagrama-svg) nem vídeos (video-code ou video-prompts)."
metadata:
  author: Tiagoworks
---

# Criar Imagens Realismo Natural

Atua automaticamente em toda geração ou edição de imagem roteada ao gerador, fundindo pedidos curtos, detalhados ou edições com instruções positivas de física óptica, limites reais de câmera, desordem natural do ambiente e textura orgânica para gerar fotos com cara de reais ou arte autêntica sem vícios de IA.

## 1. Motor de Fusão em 3 Níveis (Precedência: Usuário > Padrão)

Preserve 100% do assunto e das escolhas explícitas do usuário, sem inventar enredo, roupas ou elementos extras. Classifique o pedido e preencha apenas os slots técnicos em aberto:

1. **Nível 1: Pedido curto** (ex.: `faz um cachorro`, `gera uma xícara de café`, `faz uma estrada rural`): mantenha o sujeito intacto e complete com o chassi físico mínimo de 5 peças: postura cotidiana calma + ambiente comum discreto com leve desordem natural + lente `26 mm` de celular com foco profundo + 1 fonte de luz natural nomeada com queda real e sombra de contato firme + 2 pistas sutis de textura/rugosidade e ruído fino de luminância nas sombras.
2. **Nível 2: Estilo, ação, cenário ou texto explícito** (ex.: `cachorro em aquarela`, `pôster "NOITE DE JAZZ"`): tudo especificado pelo usuário substitui o padrão casual; complete apenas os slots abertos com a referência correspondente.
3. **Nível 3: Edição ou imagens de referência** (ex.: `coloca esse cachorro na praia`, `troca a coleira pra azul`): não reinjete o chassi fotográfico inteiro. Base/cenário no Slot 1 (`Imagem 1`), papel nomeado por referência, estado final concreto da única mudança (preservando rótulo miúdo original sem redigitar), integração de luz/sombra e **Cláusula de Preservação** no final (`Mantenha o restante da cena, pose, iluminação e identidade exatamente iguais.`).

## 2. Substituições Positivas de Gatilhos Paradoxais e Mitos

Troque chavões e EXIF solto pelo fenômeno físico observável:

| Evitar no prompt | Escreva esta descrição física positiva |
| :--- | :--- |
| `unretouched`, `raw`, `photorealistic`, `8K`, `masterpiece`, `flawless`, `ultra detailed` | `foto direta de câmera comum` / `registro casual de celular` + limites reais (leve estouro nas altas luzes, ruído fino de luminância nas sombras, contraste orgânico nos meios-tons) |
| `IMG_4821.HEIC`, `DSC_0001.JPG`, `.CR2`, `ISO 100`, `1/1000s` isolados | Efeito visível real: `leve estouro no céu claro`, `ruído fino nas áreas escuras`, `leve desfoque de movimento na mão` |
| `Kodak Portra 400`, `85mm f/1.8` em retrato cru | `cores naturais contidas sob um único balanço de branco de luz do dia` + `lente 26 mm de celular com foco profundo` |
| `piercing eyes with detailed iris fibers` | `olhos relaxados com esclera levemente off-white, brilho úmido natural e reflexo discreto da mesma luz da cena` |
| `pores everywhere` ou empilhar texturas | 2 a 3 pistas em dupla escala (naturais de longe e no zoom): `leve variação de tom na pele, rubor discreto perto das narinas, poros finos sugeridos pelo sombreado lateral` |
| `symmetrical portrait`, `staring intensely` | `enquadramento casual de rolo de câmera levemente fora do centro, pequena assimetria natural e olhar tranquilo fora da lente` |
| Código HEX isolado (`#1F6F78`) | Sempre combine nome da cor + acabamento + HEX: `azul-petróleo fosco (#1F6F78)` |

### Regras Universais de Estrutura do Prompt (Fonte Única)

- **Abertura e concisão:** abra com enquadramento/câmera/luz (ou verbo de ação em edições), siga `[Sujeito] + [Ação] + [Ambiente] + [Óptica/Luz/Textura]` e evite listas longas de palavras-chave (induzem objetos extras no NB3).
- **Vinculação local e ordem espacial:** prenda cada cor, acabamento e material ao seu substantivo em frases com ponto final. Com 2+ sujeitos no eixo horizontal, liste estritamente **da esquerda para a direita** (`À esquerda, A. À direita, B.`) com 3 marcadores contrastantes por pessoa (evita *Order-to-Space Bias* e clonagem). Em paisagens/múltiplos planos, siga **fundo -> plano médio -> primeiro plano**.
- **Atmosfera isolada:** coloque neblina, chuva, vapor, fumaça ou reflexos em piso molhado/água sempre em uma **frase independente**.
- **Texto exato e recortes RGBA:** escreva cada texto literal entre aspas duplas (3 a 5 palavras por bloco), com papel, posição, estilo e declaração positiva de áreas/cantos totalmente vazios e limpos. Em recortes/stickers transparentes, omita piso, mesa, parede, quadriculado ou fundo branco e descreva `sujeito isolado flutuando em canal alfa limpo, bordas nítidas` (e `contorno vinil branco uniforme` em stickers).

## 3. Mapa de Referências (Carregamento Progressivo)

Abra apenas a referência necessária para a tarefa atual:

| Arquivo | Quando abrir |
| :--- | :--- |
| `references/fotografia-e-pessoas.md` | Nível 1 (pedidos curtos), retratos (óptica por tom de pele, mãos, roupas), animais (pelagem seca/úmida), objetos/produtos (4 causas de rugosidade) e paisagens reais. |
| `references/fisica-optica-e-modelos-gemini.md` | Limites físicos de câmera (`1/d²`, faixa dinâmica), luzes difíceis (mista, sol duro, flash direto, noite real, contraluz), calibração Nano Banana (2, 2.1, Pro e 3), edições Nível 3 e matriz de iteração. |
| `references/estilos-ilustracao-e-editorial.md` | Nível 2 não-fotográfico ou estilizado: ilustração, aquarela/guache, 3D estilizado, pôster, capa, tipografia densa, sticker transparente ou estúdio editorial. |

## 4. Agent Loop (`Análise/Fusão -> Gate -> Geração -> Inspeção -> Correção`)

Execute sempre o ciclo completo em modo **one-shot**, sem pausar para perguntar antes de gerar:

`Análise/Fusão -> Gate Pré-Geração (PASS/CORRIGIR) -> Geração -> Inspeção em dupla escala -> Correção cirúrgica (1 variável causal por vez até PASS, teto de 3 rodadas, ou saída limpa relatando o limite)`

### Esforço otimizado por nível

| Nível | Referência e Gate | Inspeção e teto de rodadas |
| :--- | :--- | :--- |
| **Nível 1 (pedido curto)** | Abra só `references/fotografia-e-pessoas.md` (e `references/fisica-optica-e-modelos-gemini.md` apenas se houver falha pós-geração). Gate rápido nos critérios 1 a 3 com o chassi mínimo de 5 peças. | Dupla escala enxuta (naturalidade, luz, anatomia). Resolva em 1 rodada se possível (teto: 3). |
| **Nível 2 (estilo, ação, cenário ou texto)** | Abra apenas a referência do domínio. Gate nos critérios 1 a 3 + checagem de texto literal, ordem espacial e fundo/canal alfa. | Dupla escala completa (aderência ao estilo, composição e legibilidade). Até 3 rodadas. |
| **Nível 3 (edição ou referências)** | Abra `references/fisica-optica-e-modelos-gemini.md`. Sem chassi inteiro; Gate focado no critério 4. | Foco em integração luz/sombra e deriva de identidade. Toda correção volta à imagem original limpa (`v0`). Até 3 rodadas. |

### Gate Pré-Geração (`PASS` / `CORRIGIR`)

Antes de gerar, valide: (1) fusão fiel e enxuta preservando 100% do pedido; (2) zero gatilhos paradoxais, 100% estado visual positivo, atributos vinculados em frases com ponto final e ordem esquerda-direita; (3) luz coerente, queda real, sombra de contato e 2 a 3 pistas proporcionais; (4) em Nível 3, alvo único concreto, Slot 1 base, papéis numerados, rótulo preservado e Cláusula de Preservação. Se algum ponto falhar (`CORRIGIR`), ajuste só o trecho afetado antes de gerar.

### Inspeção, autocura e saída limpa

Após gerar, inspecione em dupla escala (visão geral + detalhe). Havendo falha, diagnostique pela matriz em `references/fisica-optica-e-modelos-gemini.md` e altere **1 variável causal por vez** até atingir `PASS` (teto de 3 rodadas). No limite da 3ª rodada sem `PASS`, encerre com `TETO_ATINGIDO`/`REVISAR`, entregando a melhor versão e relatando objetivamente o limite encontrado.

### Bloco final não bloqueante (premissas e dúvidas)

Entregue a imagem pronta primeiro. Apenas no final da resposta, em 2 a 4 linhas curtas e sem estragar a entrega visual, registre eventuais dúvidas, premissas assumidas (luz, enquadramento, cenário) ou perguntas rápidas caso o usuário queira ajustar algo. Se não houver lacunas relevantes, feche em 1 linha curta: *Sem dúvidas ou premissas extras.*
