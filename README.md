# MathQuest — Guardiões dos Cristais
Jogo educativo de matemática básica em HTML5, CSS e JavaScript puro, sem bibliotecas ou servidor. Abra `index.html` no navegador.

## Mecânica
Quatro reinos, um por operação. Cinco acertos derrotam cada inimigo; erros custam uma vida. A passagem de reino recupera uma vida (máximo três). A cada três acertos consecutivos a dificuldade aumenta, até o nível 3; erros reduzem o nível. Dicas são opcionais e retiram o bônus de combo da rodada. A pontuação e o progresso são visíveis. Recorde local, sons opcionais e revisão de erros.

## Entenda o código
- `index.html`: estrutura semântica, telas, arena, perguntas e controles.
- `style.css`: responsividade, cenários, animações e estados de resposta.
- `script.js`: `makeQuestion` gera operações e alternativas; `answer` verifica a resposta e atualiza o estado; `render` sincroniza a interface; `next` controla a passagem de fases; `finish` mostra o resultado.
- Divisão: o dividendo é calculado multiplicando divisor e quociente, evitando divisão por zero e resultados fracionários. Subtração não produz números negativos.

## Publicação
Coloque os três arquivos na raiz de um repositório GitHub, na branch main. Em Settings > Pages, escolha Deploy from a branch, main e / (root), e salve. Também pode hospedar a pasta em qualquer servidor estático.

## Validação manual sugerida
1. Começar em cada dificuldade e conferir as quatro alternativas.
2. Acertar cinco perguntas para avançar de reino; errar e conferir a perda de vida.
3. Testar três erros, conclusão dos quatro reinos, dicas, reinício e recorde após recarregar.
4. Testar no celular e no computador, com teclado e sem som.
5. Pedir a um colega que jogue e verificar se a revisão ajudou a entender os erros. Registrar feedback real.
