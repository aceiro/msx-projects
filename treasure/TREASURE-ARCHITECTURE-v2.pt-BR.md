# Treasure Hunt V2 — Arquitetura de jogos no MSX1

## 1. Contextualização

A V1 utilizava um padrão sólido compartilhado. A V2 separa a identidade visual das entidades sem alterar a regra de colisão. O objetivo é estudar representação binária, modularização e delegação gráfica ao VDP.

## 2. Arquitetura de hardware

![Hardware](assets/hardware-architecture.png)

| Componente | Responsabilidade |
|---|---|
| Z80A, 3,58 MHz | Entrada, movimento e regras |
| TMS9128NL | Composição dos sprites |
| VRAM, 16 KB | Padrões e atributos |
| PSG AY-3-8910 | Som de coleta |

## 3. Representação das entidades

![Padrões](assets/sprite-patterns.png)

| Entidade | Instância | Padrão | Cor | Estado |
|---|---:|---:|---:|---|
| Jogador | 0 | 0 | 4 | X,Y |
| Tesouro | 1 | 1 | 11 | A,B |

Cada linha é um byte, com o bit mais significativo à esquerda. O bit 1 representa um pixel visível; 0, transparente.

| Linha | Jogador (binário) | Tesouro (binário) |
|---|---|---|
| 0 | `00111100` | `00111100` |
| 1 | `01111110` | `01111110` |
| 2 | `11111111` | `11111111` |
| 3 | `00100100` | `11111111` |
| 4 | `00111100` | `11100111` |
| 5 | `01111110` | `11111111` |
| 6 | `00111100` | `11111111` |
| 7 | `01100110` | `01111110` |

Os padrões ocupam 16 bytes; duas entradas de atributos ocupam 8 bytes. Total lógico: 24 bytes, excluindo tabelas reservadas e demais dados. O jogador possui 38 pixels visíveis; o tesouro, 54.

## 4. Inicialização

`GOSUB 1000` delega a construção dos padrões. O laço externo percorre os dois padrões; o interno lê oito valores com `READ`, converte com `CHR$` e concatena em `S$`. `SPRITE$(J)` carrega o padrão na VRAM. `RETURN` retoma o programa principal. A sub-rotina pressupõe que o ponteiro DATA esteja no início; para reutilizá-la durante a execução seria necessário reposicioná-lo com RESTORE.

## 5. Game loop

![Fluxo](assets/game-loop.png)

A entrada `STICK(0)` retorna 1, 3, 5 ou 7 para cima, direita, baixo ou esquerda. Diagonais não são tratadas. Cada iteração altera a posição em um pixel. `PUT SPRITE` atualiza os atributos; o VDP compõe a imagem.

## 6. Coordenadas e limites

![Tela](assets/game-screen.png)

A tela lógica possui 256 × 192 pixels. Para sprites de 8 × 8, os limites de origem são X=0..248 e Y=0..184. O tesouro usa `INT(RND(1)*249)` e `INT(RND(1)*185)` para gerar posições nesses intervalos. Não há rejeição de posições sobrepostas ao jogador.

## 7. Colisão AABB

![AABB](assets/aabb-comparison.png)

```basic
130 IF ABS(X-A)<8 AND ABS(Y-B)<8 THEN PLAY "CEG":GOTO 50
```

Para caixas de mesmo tamanho, a interseção exige distância absoluta menor que 8 nos dois eixos. Distância igual a 8 representa contato de borda, sem sobreposição. O custo é O(1) por par. Como existem pixels transparentes, a colisão geométrica pode ocorrer sem interseção dos pixels visíveis. Após a coleta, o programa toca a sequência CEG e retorna ao posicionamento do tesouro.

## 8. Código completo

```basic
10 REM TREASURE HUNT - MSX1 V2
20 SCREEN 2,0:COLOR 15,1,1:CLS
30 GOSUB 1000
40 X=120:Y=90
50 A=INT(RND(1)*249):B=INT(RND(1)*185)
60 PUT SPRITE 1,(A,B),11,1
70 D=STICK(0)
80 IF D=1 AND Y>0 THEN Y=Y-1
90 IF D=3 AND X<248 THEN X=X+1
100 IF D=5 AND Y<184 THEN Y=Y+1
110 IF D=7 AND X>0 THEN X=X-1
120 PUT SPRITE 0,(X,Y),4,0
130 IF ABS(X-A)<8 AND ABS(Y-B)<8 THEN PLAY "CEG":GOTO 50
140 GOTO 70
1000 REM INITIALIZE SPRITES
1010 FOR J=0 TO 1
1020 S$=""
1030 FOR I=0 TO 7
1040 READ P:S$=S$+CHR$(P)
1050 NEXT I
1060 SPRITE$(J)=S$
1070 NEXT J
1080 RETURN
1100 REM PLAYER PATTERN
1110 DATA 60,126,255,36,60,126,60,102
1200 REM TREASURE PATTERN
1210 DATA 60,126,255,255,231,255,255,126
```

## 9. Trade-offs

| Decisão | Benefício | Limitação |
|---|---|---|
| Sprites de hardware | Menor trabalho gráfico da CPU | Uma cor por sprite e quatro sprites por linha |
| DATA e READ | Dados separados da lógica | Ponteiro sequencial global |
| GOSUB | Modularização simples | Variáveis globais |
| AABB | Baixo custo | Falsos positivos visuais |
| Movimento por iteração | Simplicidade | Velocidade depende do tempo do loop |

## 10. Validação proposta

- Compilar e carregar a ROM em WebMSX e no Gradiente Expert.
- Confirmar os dois padrões e cores.
- Testar as quatro direções e os quatro limites.
- Testar coleta com distância 7 e ausência de coleta com distância 8.
- Confirmar som e reposicionamento.
- Comparar velocidade entre BASIC interpretado e ROM compilada.

Nenhum desses testes de execução foi realizado neste pacote.

## 11. Roadmap

Controle de tempo, pontuação, animação, inimigos, tile map, máquina de estados e colisão pixel-perfect. Essas funcionalidades não fazem parte da V2.

## 12. Referências para estudo

- [MSX Resource Center](https://www.msx.org/)
- [MSXBAS2ROM](https://github.com/amaurycarvalho/msxbas2rom)
- [WebMSX](https://webmsx.org/)

Diagramas conceituais produzidos a partir dos dados do programa; não são capturas de hardware.
