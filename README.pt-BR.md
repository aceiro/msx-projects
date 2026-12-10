# Projetos MSX

[English](README.md) | **Português (Brasil)**

Projeto de pesquisa e educação em retrocomputação voltado à plataforma MSX, explorando arquitetura de computadores, engenharia de software, hardware, desenvolvimento de jogos e preservação digital.

Os experimentos utilizam MSX BASIC, compilado em imagens ROM para emuladores e hardware MSX original.

## Objetivos

- Explorar a arquitetura de hardware e software do MSX.
- Estudar o processador Z80 e a organização da memória.
- Compreender gráficos, sprites e memória de vídeo.
- Explorar a geração de som e a entrada pelo teclado.
- Comparar BASIC interpretado e compilado.
- Experimentar arquitetura de jogos e padrões de projeto.
- Desenvolver ferramentas de diagnóstico de hardware.
- Preservar o conhecimento de retrocomputação.

## Projetos

| Projeto | Descrição | Documentação |
|---|---|---|
| Teste de Cores | Diagnóstico de vídeo e teste da paleta de cores. | [README](colors/README.pt-BR.md) |
| Caça ao Tesouro | Sprites, detecção de colisões, som e loops de jogo. | [README](treasure/README.pt-BR.md) |

## Arquitetura de Hardware

| Componente | Especificação |
|---|---|
| Computador | Gradiente Expert (1986) |
| Plataforma | MSX1 |
| CPU | Zilog Z80A |
| Clock | 3,58 MHz |
| VDP | Texas Instruments TMS9128NL |
| PSG | AY-3-8910A |
| PPI | Compatível com Intel 8255 |
| VRAM | 16 KB |
| Gráficos | 256 x 192 pixels |

## Ambiente de Desenvolvimento

- MSX BASIC
- MSXBAS2ROM 1.4.3
- GNU Make
- macOS / Apple Silicon
- Git e GitHub
- Emulador WebMSX
- Hardware MSX original

## Estrutura do Repositório

    msx-projects/
    ├── colors/
    │   ├── src/
    │   ├── roms/
    │   ├── Makefile
    │   ├── README.md
    │   └── README.pt-BR.md
    ├── treasure/
    │   ├── src/
    │   ├── roms/
    │   ├── Makefile
    │   ├── README.md
    │   └── README.pt-BR.md
    ├── .gitignore
    ├── README.md
    └── README.pt-BR.md

## Compilação

```bash
git clone https://github.com/aceiro/msx-projects.git
cd msx-projects
make -C colors
make -C treasure
```

As imagens ROM são geradas no diretório `roms/` de cada projeto.

## Testes

Ambientes-alvo: WebMSX, hardware Gradiente Expert original e computadores compatíveis com MSX1.

## Referências

- [MSX Resource Center](https://www.msx.org/)
- [MSX Brasil](https://www.msxbrasil.com.br/)
- [MSXBAS2ROM](https://github.com/amaurycarvalho/msxbas2rom)
- [WebMSX](https://webmsx.org/)

## Autor

Erik Aceiro - 2026

Autor de "Arquitetura de Valor: Desenhando Software de Valor com Arquitetura e Engenharia de Software" (2026)"
- [Arquitetura de Valor](https://www.arquiteturavalor.com.br/)
- [Website](https://www.erikaceiro.com.br/)
- [Linkedin](https://www.linkedin.com/in/erikaceiro/)

## Sobre

Iniciativa contínua de pesquisa e educação que conecta os fundamentos da ciência da computação às práticas modernas de arquitetura e engenharia de software.

**Compreender o passado nos ajuda a projetar o futuro.**
