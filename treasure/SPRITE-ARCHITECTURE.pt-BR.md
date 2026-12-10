# MSX Sprite Player — Arquitetura e representação gráfica

[Voltar ao projeto](README.md) | [MSX Projects](../README.pt-BR.md)

**Autor:** Erik Aceiro — 2026

## 1. Contextualização

Sprites são objetos gráficos com padrões e atributos próprios. No MSX1, o VDP TMS9128NL compõe os sprites com o cenário sem exigir que a CPU Z80A redesenhe cada pixel a cada quadro.

## 2. Implementação em MSX BASIC

```basic
10 REM MSX SPRITE PLAYER
20 SCREEN 2,0:COLOR 15,1,1:CLS
30 S$=""
40 FOR I=0 TO 7
50 READ P:S$=S$+CHR$(P)
60 NEXT I
70 SPRITE$(0)=S$
80 PUT SPRITE 0,(120,90),4,0
90 GOTO 90
100 DATA 60,126,255,36
110 DATA 60,126,60,102
```

## 3. Representação gráfica

![Figura — sprite pattern](assets/sprite-pattern.png)

O padrão possui oito linhas de oito pixels. Cada bit 1 representa um pixel visível na cor do sprite; cada bit 0 representa transparência. A cor é um atributo separado.

| Linha | Binário | Decimal | Hexadecimal |
|---|---|---:|---|
| 0 | 00111100 | 60 | 3C |
| 1 | 01111110 | 126 | 7E |
| 2 | 11111111 | 255 | FF |
| 3 | 00100100 | 36 | 24 |
| 4 | 00111100 | 60 | 3C |
| 5 | 01111110 | 126 | 7E |
| 6 | 00111100 | 60 | 3C |
| 7 | 01100110 | 102 | 66 |

## 4. Codificação binária

![Figura — binary encoding](assets/binary-encoding.png)

$$P=\sum_{i=0}^{7}b_i2^{7-i}$$

A primeira linha corresponde a 32 + 16 + 8 + 4 = 60. O bit mais significativo corresponde ao pixel da esquerda. O padrão possui 38 pixels preenchidos e 26 transparentes.

## 5. Construção do padrão

![Figura — sprite pipeline](assets/sprite-pipeline.png)

`READ P` recupera o próximo valor de `DATA`, não uma tecla. `CHR$(P)` produz um caractere de um byte; a concatenação em `S$` constrói o buffer de oito bytes. `SPRITE$(0)=S$` configura o padrão de índice zero.

```mermaid
flowchart LR
 A[DATA] --> B[READ P] --> C[CHR$] --> D[Buffer S$] --> E[SPRITE$]
```

## 6. Arquitetura de hardware

![Figura — hardware architecture](assets/hardware-architecture.png)

```mermaid
flowchart LR
 CPU[Z80A] -->|Portas de I/O| VDP[TMS9128NL]
 VDP <-->|Dados gráficos| VRAM[VRAM 16 KB]
 VDP --> VIDEO[Saída de vídeo]
```

A CPU prepara dados e atributos; o VDP acessa a VRAM e compõe a saída de vídeo. Trata-se de hardware offloading, não de execução paralela de toda a lógica do jogo.

## 7. Organização da memória

![Figura — vram layout](assets/vram-layout.png)

| Estrutura | Tamanho |
|---|---:|
| Padrão 8 × 8 | 8 bytes |
| Entrada de atributos | 4 bytes |
| Soma para um padrão e uma entrada | 12 bytes |

A entrada de atributos contém coordenada vertical, coordenada horizontal, índice do padrão e cor/early clock. O padrão pode ser compartilhado por vários sprites. Os 12 bytes não representam a memória total do programa nem das tabelas reservadas pelo VDP.

## 8. Renderização e posicionamento

![Figura — sprite position](assets/sprite-position.png)

`PUT SPRITE 0,(120,90),4,0` configura o sprite de índice 0, na posição (120,90), cor azul-escura (4), utilizando o padrão 0. O SCREEN 2 possui resolução de 256 × 192 pixels. A origem está no canto superior esquerdo; X cresce para a direita e Y para baixo. O laço da linha 90 mantém o programa em execução, mas não redesenha o personagem: o VDP continua gerando a imagem.

## 9. Complexidade computacional

Para um padrão de n linhas, a leitura executa n iterações. A construção por concatenação pode envolver cópias de strings; portanto não se deve afirmar custo linear total sem conhecer a implementação. Para o padrão fixo de oito bytes, o custo é constante. Não foram medidos ciclos de CPU.

## 10. Relação com AABB

![Figura — aabb comparison](assets/aabb-comparison.png)

```basic
IF ABS(X-A)<8 AND ABS(Y-B)<8 THEN PLAY "CEG"
```

A caixa delimitadora continua sendo 8 × 8. Contudo, 26 pixels transparentes fazem com que a interseção entre caixas não implique necessariamente coincidência de pixels visíveis. AABB é uma aproximação geométrica; pixel-perfect e o sinal global de colisão do VDP são alternativas para estudos futuros.

## 11. Restrições e trade-offs

O MSX1 permite até 32 entradas de sprites, com limite de quatro sprites exibidos por linha de varredura. Cada sprite tem uma cor visível. A composição multicolorida exige camadas adicionais e consome esse orçamento. O experimento usa posição fixa, sem animação, entrada de teclado ou colisão implementada.

## 12. Build e reprodução

```bash
make NAME=player
```

Saída esperada: `roms/player.rom`. Testar no WebMSX e no Gradiente Expert. O código e os resultados de desempenho ainda não foram validados nesta análise.

## 13. Referências e continuidade

- [Treasure Hunt](../treasure/README.pt-BR.md)
- [MSXBAS2ROM](https://github.com/amaurycarvalho/msxbas2rom)
- [WebMSX](https://webmsx.org/)
- [MSX Resource Center](https://www.msx.org/)

Próximos experimentos: movimentação, animação, composição multicolorida e comparação entre AABB e colisão por pixels.
