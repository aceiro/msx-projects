# MSX — Caça ao Tesouro

[English](README.md) | **Português (Brasil)**

Jogo simples de caça ao tesouro desenvolvido em MSX BASIC para MSX1 e compilado em ROM com MSXBAS2ROM.

## Objetivo

Movimente o quadrado branco pela tela e capture o tesouro amarelo. A cada captura, um som é reproduzido e um novo tesouro aparece em uma posição aleatória.

## Hardware

- Plataforma: MSX1
- Computador: Gradiente Expert
- CPU: Zilog Z80A
- VDP: TMS9128NL
- PSG: AY-3-8910A
- VRAM: 16 KB

## Características

- Modo gráfico SCREEN 2
- Resolução de 256 x 192 pixels
- Dois sprites de hardware
- Sprites de 8 x 8 pixels
- Entrada pelo teclado
- Posicionamento aleatório do tesouro
- Detecção de colisão (AABB)
- Efeitos sonoros
- Loop contínuo de jogo

## Controles

| Tecla | Ação |
|---|---|
| ↑ | Mover para cima |
| → | Mover para a direita |
| ↓ | Mover para baixo |
| ← | Mover para a esquerda |

## Estrutura do Projeto

    treasure/
    ├── src/
    │   └── game.bas
    ├── roms/
    │   └── game.rom
    ├── Makefile
    ├── README.md
    └── README.pt-BR.md

## Requisitos

- MSXBAS2ROM 1.4.3
- GNU Make
- Emulador MSX1 ou hardware físico

## Compilação

```bash
make
```

## Limpeza

```bash
make clean
```

## Recompilação

```bash
make clean && make
```

## Arquivo gerado

`roms/game.rom`

## Emulador

Teste a ROM utilizando [WebMSX](https://webmsx.org/).

## Arquitetura

O jogo implementa um loop simples:

1. Ler o teclado.
2. Atualizar a posição do jogador.
3. Renderizar o sprite do jogador.
4. Detectar colisões.
5. Reproduzir o som e reposicionar o tesouro.
6. Repetir.

## Limitações Conhecidas

- Sem controle da taxa de quadros.
- Sem sistema de pontuação.
- Sem movimento diagonal.
- Sem condição de fim de jogo.


## Autor

Erik Aceiro - 2026

Autor de "Arquitetura de Valor: Desenhando Software de Valor com Arquitetura e Engenharia de Software" (2026)"
- [Arquitetura de Valor](https://www.arquiteturavalor.com.br/)
- [Website](https://www.erikaceiro.com.br/)
- [Linkedin](https://www.linkedin.com/in/erikaceiro/)


[Voltar aos projetos](../README.pt-BR.md)
