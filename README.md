# Criar Imagens Realismo Natural

Skill da suíte Tiagoworks que entra automaticamente em toda geração ou edição de imagem roteada ao gerador, fundindo pedidos curtos, detalhados ou edições com instruções positivas de física óptica, limites reais de câmera, desordem natural do ambiente e textura orgânica para gerar fotos com cara de reais (pessoas, animais, objetos e paisagens) ou arte autêntica sem vícios de IA.

Todas as regras, substituições de gatilhos e fluxos de edição desta skill são baseados em **benchmarks controlados, documentação oficial dos fabricantes (Google Gemini/Nano Banana e demais motores) e testes empíricos confirmados** (2025/2026).

> **Otimização de contexto:** esta skill passou por compactação e otimização de instruções com carregamento progressivo sob demanda, mantendo o arquivo principal enxuto e abrindo cada referência apenas quando o tipo de imagem exige, sem encher a janela de contexto.

## Como funciona

- **Base empírica verificada:** técnicas fundamentadas em benchmarks publicados (como Order Is Not Layout, ForceEdit, PICABench, FED-Bench e NumColor), documentação oficial da família Gemini Nano Banana e testes práticos confirmados, eliminando mitos antigos de prompting visual.
- **Motor de Fusão em 3 Níveis:** preserva integralmente o assunto e o estilo do usuário (`Usuário > Padrão`), injetando apenas o chassi físico mínimo em pedidos curtos (como `"faz um cachorro"`), blindando o estilo escolhido em pedidos detalhados e aplicando alterações cirúrgicas com Cláusula de Preservação em edições.
- **Limites reais de câmera e desordem natural do ambiente:** quebra o HDR plano e o aspecto de catálogo com estouro leve de altas luzes, queda real de luz (`1/d²`), variação de rugosidade/reflexo em zonas de uso, óptica adaptada por tom de pele, física de pelagem e paisagens reais sem cara de cartão-postal.
- **Calibração Gemini Nano Banana (2, 2.1, Pro e 3):** substituições positivas de gatilhos paradoxais e mitos, ordem horizontal esquerda para direita, atmosfera em frase isolada, tipografia entre aspas com HEX descritivo, transparência nativa limpa, passe de redução de microcontraste, edição anotada com 2 entradas e retorno à matriz original (`v0`) contra deriva e mosaico.

## Estrutura da pasta

```text
foto-real/
├── SKILL.md
├── README.md
└── references/
    ├── fotografia-e-pessoas.md
    ├── fisica-optica-e-modelos-gemini.md
    └── estilos-ilustracao-e-editorial.md
```

## Quando não usar

- Para apenas escrever prompts de texto sem gerar imagem: use `prompt-studio`.
- Para direção de arte, brandbook, grid ou fechamento gráfico: use `design-grafico`.
- Para diagramas técnicos em HTML/SVG: use `diagrama-svg`.
- Para vídeos: use `video-code` ou `video-prompts`.
