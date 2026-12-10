# Treasure Hunt — Arquitetura e detecção de colisão

**Autor:** Erik Aceiro  
**Projeto:** [MSX Projects](https://github.com/aceiro/msx-projects)  
**Plataforma:** MSX1 — Gradiente Expert  
**Linguagem:** MSX BASIC  
**Compilador:** MSXBAS2ROM 1.4.3

[Voltar ao projeto](README.pt-BR.md) | [Repositório principal](../README.pt-BR.md)

> Nota sobre as figuras: ilustrações conceituais, não capturas do jogo. Os personagens e cores são estilizados. Nos cenários de colisão, as legendas dos casos intermediários trocam os eixos X e Y; no exemplo numérico, a grade não representa fielmente as coordenadas. As fórmulas e tabelas do texto são a referência técnica. A figura de limites também não está em escala.

## 1. Introdução

O Treasure Hunt é um experimento educacional de retrocomputação que explora os fundamentos da arquitetura de jogos 2D em uma plataforma com recursos computacionais limitados. O jogador controla um sprite branco e deve capturar um tesouro amarelo, que é reposicionado aleatoriamente após cada captura.

O detector de colisão utiliza **AABB (Axis-Aligned Bounding Box)**, ou caixa delimitadora alinhada aos eixos. Essa técnica permite identificar a sobreposição de objetos retangulares sem examinar individualmente seus pixels.

## 2. Contexto de hardware

| Componente | Especificação |
|---|---|
| CPU | Zilog Z80A, aproximadamente 3,58 MHz |
| VDP | Texas Instruments TMS9128NL |
| PSG | AY-3-8910A |
| VRAM | 16 KB |
| Modo gráfico | SCREEN 2 |
| Resolução | 256 × 192 pixels |
| Sprites | Dois quadrados preenchidos de 8 × 8 pixels |

O VDP realiza a exibição dos sprites, enquanto a CPU executa a lógica de movimentação e colisão.

## 3. Implementação em MSX BASIC

```basic
130 IF ABS(X-A)<8 AND ABS(Y-B)<8 THEN PLAY "CEG":GOTO 50
```

| Elemento | Responsabilidade |
|---|---|
| `X`, `Y` | Coordenadas do jogador |
| `A`, `B` | Coordenadas do tesouro |
| `8` | Dimensão de cada sprite |
| `ABS` | Valor absoluto da diferença |
| `AND` | Conjunção das condições dos dois eixos |
| `PLAY "CEG"` | Feedback sonoro da captura |
| `GOTO 50` | Geração de uma nova posição do tesouro |

O padrão gráfico é definido por `SPRITE$(0)=STRING$(8,255)`: oito bytes com todos os bits ligados, formando um quadrado preenchido de 64 pixels. Os dois sprites utilizam esse mesmo padrão, com cores diferentes.

## 4. Representação espacial

A origem da tela está no canto superior esquerdo. O eixo X cresce para a direita e o eixo Y cresce para baixo. As coordenadas representam o canto superior esquerdo de cada sprite.

![Sistema de coordenadas do MSX](assets/coordinate-system.png)

Para coordenadas inteiras, o jogador ocupa os pixels de X até X+7 e de Y até Y+7. O tesouro ocupa A até A+7 e B até B+7.

## 5. Fundamento matemático do AABB

A colisão ocorre somente quando existe sobreposição simultânea nos dois eixos:

$$
\Delta x = |X-A|, \qquad \Delta y = |Y-B|
$$

$$
\text{Colisão} = (\Delta x < 8) \land (\Delta y < 8)
$$

A expressão é uma simplificação do AABB geral para dois retângulos de dimensões iguais. Utilizando intervalos semiabertos, a condição geral para caixas de larguras e alturas potencialmente diferentes é:

$$
X < A+w_t \land X+w_j>A \land Y<B+h_t \land Y+h_j>B
$$

Em que os índices j e t representam jogador e tesouro, respectivamente. Como todas as dimensões são iguais a oito, a implementação pode utilizar apenas as duas diferenças absolutas.

| Sobreposição horizontal | Sobreposição vertical | Colisão |
|---|---|---|
| Não | Não | Não |
| Sim | Não | Não |
| Não | Sim | Não |
| Sim | Sim | Sim |

![Cenários de colisão AABB](assets/collision-scenarios.png)

## 6. Por que utilizar ABS?

O valor absoluto torna o teste independente da direção de aproximação. Sem ele, diferenças negativas poderiam satisfazer incorretamente a comparação.

Considerando A = 100:

| X | X − A | ABS(X − A) | Sobreposição horizontal |
|---:|---:|---:|---|
| 90 | -10 | 10 | Não |
| 95 | -5 | 5 | Sim |
| 100 | 0 | 0 | Sim |
| 105 | 5 | 5 | Sim |
| 110 | 10 | 10 | Não |

A sobreposição horizontal, isoladamente, não garante colisão: a condição vertical também precisa ser satisfeita.

## 7. Limites e exemplos práticos

O operador `<` é utilizado em vez de `<=` porque sprites separados por exatamente oito pixels são adjacentes, mas não compartilham pixels.

![Limites de sobreposição horizontal](assets/collision-overlap.png)

O exemplo pressupõe sobreposição vertical. A distância é medida entre as origens dos sprites, não entre suas bordas.

Com o tesouro fixo em (16,16):

| Jogador | Δx | Δy | Colisão | Área compartilhada |
|---|---:|---:|---|---:|
| (5,12) | 11 | 4 | Não | 0 |
| (16,8) | 0 | 8 | Não | 0 |
| (9,9) | 7 | 7 | Sim | 1 |
| (12,14) | 4 | 2 | Sim | 24 |
| (16,16) | 0 | 0 | Sim | 64 |

![Exemplo numérico de colisão](assets/aabb-algorithm.png)

A área de interseção, em pixels quadrados, pode ser calculada por:

$$
S=\max(0,8-\Delta x)\times\max(0,8-\Delta y)
$$

O jogo não precisa calcular essa área: basta determinar se ela é maior que zero.

## 8. Integração com o Game Loop

![Fluxo principal do jogo](assets/game-loop.png)

A detecção ocorre após a atualização da posição e do sprite do jogador. Em caso de colisão, o PSG reproduz as notas Dó, Mi e Sol, e a execução retorna à geração da posição do tesouro:

```basic
50 A=INT(RND(1)*240):B=INT(RND(1)*176)
60 PUT SPRITE 1,(A,B),11,0
```

O jogador permanece na posição atual. O tesouro recebe uma nova posição pseudoaleatória. A lógica não impede que ele reapareça sobre o jogador.

O diagrama representa a lógica original, sem incluir eventuais ajustes posteriores de temporização do loop.

## 9. Complexidade computacional

Para um único par de sprites:

- **Complexidade temporal:** O(1).
- **Complexidade espacial auxiliar:** O(1).

Conceitualmente, o teste envolve duas subtrações, dois valores absolutos, duas comparações e uma conjunção lógica. Não exige percorrer matrizes, consultar a VRAM ou comparar os 64 pixels dos sprites.

Para N objetos, uma comparação ingênua entre todos os pares teria complexidade O(N²); a complexidade constante refere-se exclusivamente ao teste de um par.

O custo efetivo em ciclos do Z80 depende da representação numérica e do código de máquina produzido pelo MSXBAS2ROM. Não foram realizadas medições de desempenho.

## 10. Comparação de técnicas

| Técnica | Custo relativo | Geometria | Aplicação |
|---|---|---|---|
| AABB | Baixo | Retângulos alinhados | Treasure Hunt |
| Circle Collision | Baixo | Círculos | Bolas e projéteis |
| OBB | Maior | Retângulos orientados | Objetos rotacionados |
| Pixel Perfect | Dependente da implementação | Pixels opacos | Sprites irregulares |
| SAT | Maior | Polígonos convexos | Geometrias complexas |

Como os sprites do Treasure Hunt são quadrados preenchidos, o AABB é geometricamente exato nas posições testadas. Para sprites com transparências internas, poderia detectar sobreposições das caixas sem coincidência de pixels opacos.

## 11. Detecção de colisão por hardware

O TMS9128NL oferece um mecanismo de sinalização de coincidência de sprites. O bit 5 do registrador de status do VDP indica colisão conforme as regras do hardware, sem identificar diretamente o par envolvido.

| Característica | AABB atual | VDP |
|---|---|---|
| Processamento | CPU | Hardware de vídeo |
| Técnica | Sobreposição de caixas | Coincidência de pixels de sprites |
| Identificação do par | Explícita | Sinalização global |
| Regra | Personalizável | Definida pelo hardware |
| Acesso ao status do VDP | Desnecessário | Necessário |

![Comparação entre detecção por software e hardware](assets/hardware-collision.png)

O jogo utiliza exclusivamente a detecção por software. Uma versão experimental por hardware deverá considerar a leitura e limpeza do status e a interação com as rotinas de interrupção do MSX.

## 12. Trade-offs e evolução arquitetural

- A expressão simplificada pressupõe sprites de dimensões iguais.
- Não contempla rotação nem formas irregulares.
- A constante 8 acopla a regra de colisão à dimensão dos sprites (magic number).
- O teste é discreto e pode perder colisões quando o deslocamento entre atualizações é grande (*tunneling*).
- Detecção e reação à colisão estão acopladas na mesma instrução.
- A frequência do Game Loop influencia a frequência dos testes e a velocidade de movimentação.

Uma evolução simples é explicitar a dimensão do sprite:

```basic
35 S=8
130 IF ABS(X-A)<S AND ABS(Y-B)<S THEN PLAY "CEG":GOTO 50
```

Essa alteração melhora a legibilidade, mas não garante ganho de desempenho. Outras evoluções possíveis incluem separar detecção e reação, controlar a frequência do loop e comparar a implementação por software com a sinalização do VDP.

## 13. Conclusão

O Treasure Hunt demonstra quatro responsabilidades fundamentais de um motor de jogos: entrada, atualização de estado, renderização e detecção de colisão. A implementação procedural evidencia como esses conceitos podem ser realizados com poucos recursos, utilizando MSX BASIC e hardware da década de 1980.

A escolha do AABB privilegia simplicidade, previsibilidade e adequação à geometria dos objetos. Esses mesmos princípios continuam relevantes na arquitetura de motores modernos de jogos.

## Referências para aprofundamento

- [MSXBAS2ROM](https://github.com/amaurycarvalho/msxbas2rom)
- [MSX Resource Center](https://www.msx.org/)
- [WebMSX](https://webmsx.org/)
- [MSX Projects — código e documentação](https://github.com/aceiro/msx-projects)

> Nota metodológica: análise baseada na implementação BASIC discutida durante o desenvolvimento do projeto. Não constitui benchmark nem inspeção do código de máquina compilado. Os links são recursos para aprofundamento, não fontes de medições experimentais.
