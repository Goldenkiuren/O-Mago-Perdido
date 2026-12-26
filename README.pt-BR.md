# O Mago Perdido

*[Read in English](README.md)*

[![C](https://img.shields.io/badge/linguagem-C-A8B9CC?logo=c&logoColor=white)](jogo.c)
[![raylib](https://img.shields.io/badge/engine-raylib-black?logo=raylib&logoColor=white)](https://www.raylib.com/)
[![Windows | Linux](https://img.shields.io/badge/plataforma-Windows%20%7C%20Linux-0078D6)](#como-começar)

**O Mago Perdido é um jogo de quebra-cabeça visto de cima em que um mago procura a saída por onze
salas.** Cada sala só se abre quando todos os botões do chão estão cobertos por caixas.
As salas seguintes acrescentam portais que levam você para o outro lado das paredes, gelo que
bloqueia o caminho e um baú de fogo que permite derretê-lo. Termine a última sala para ver o final e
desbloquear uma skin nova. O jogo é em português, e o menu de configurações troca para inglês.

Um projeto em equipe escrito em C com [raylib](https://www.raylib.com/) em 2023 por Augusto Mattei
Grohmann, [Giovanni Paredes](https://github.com/Gigio2077) e
[João Gabriel Pereira](https://github.com/jGp34).

![Sala 8: caixas, botões, gelo, um baú de fogo e um par de portais](docs/screenshot.png)

## Como jogar

### Controles

| Tecla | Ação |
|---|---|
| `W` `A` `S` `D` / setas | Andar |
| `Espaço` | Empurrar a caixa à sua frente por um bloco |
| `Z` | Em cima de um portal, pular para o seu par |
| `X` | Segurar para soltar fogo, depois de pegar o baú de fogo |
| `R` | Reiniciar a sala |
| `Esc` | Menu de configurações |
| `Enter` | Confirmar nos menus |

### As salas

| Você vê | É |
|---|---|
| Parede | Sólida. |
| Caixa | Empurrada um bloco por vez com `Espaço`. Não se move se tiver uma parede, gelo ou outra caixa atrás. |
| Botão | Uma marca no chão. Quando todos os botões da sala têm uma caixa em cima, você passa para a próxima sala. |
| Portal | Os portais vêm em pares da mesma cor. Fique em cima de um e aperte `Z` para pular para o outro, a não ser que haja algo em cima de algum deles. |
| Cubo de gelo | Sólido, até você derretê-lo. |
| Baú de fogo | Encoste nele para ter fogo até o fim da sala. Segure `X` para soltar fogo para a frente e derreter o gelo à sua frente. |

Tirar uma caixa de cima de um botão libera o botão de novo, e `R` reinicia a sala inteira.

### Menus e skins

O menu principal tem *Jogar*, *Config*, *Skins*, *Formatar Jogo*, *Draw Grid* e *Sair*. `Esc`
durante uma sala abre o *Config*: *Voltar* (de volta à sala), *Controles*, *Draw Grid*,
*Mutar/Desmutar Música*, *Formatar Jogo*, *Sair do Jogo* e *Idioma*, que troca o jogo entre
português e inglês.

Termine a décima primeira sala para desbloquear a **Skin Deus**, um segundo visual para o mago com
música própria, e depois escolha-a em *Skins*. O desbloqueio e a sua escolha ficam guardados em
`skins.txt`, então continuam depois de fechar o jogo. *Formatar Jogo* bloqueia a skin de novo.

## Como funciona

```mermaid
flowchart LR
    A[Menu principal] --> B[Introdução]
    B --> C[Sala]
    C -- "todos os botões cobertos" --> D{Existe o arquivo da próxima sala?}
    D -- sim --> C
    D -- não --> E[Final]
    E -- "Skin Deus desbloqueada" --> A
    C -- "Esc, Formatar Jogo" --> A
```

O jogo é dividido em três arquivos C. [main.c](main.c) só abre o menu principal,
[menu.c](menu.c) tem os menus, a tela de controles e as skins, e [jogo.c](jogo.c) tem as salas:
carregamento, desenho, empurrões, teletransporte, derretimento e as cenas. O jogo desenha uma
imagem de 1600×896, uma grade de 50×28 blocos de 32 pixels, a 60 FPS. Essa imagem é escalada para
caber na janela, que pode ser redimensionada e abre menor em telas onde não caberia.

**As salas são arquivos de texto.** Cada `salaN.txt` é essa grade de 50×28 desenhada com
caracteres, então dá para editar uma sala em qualquer editor de texto. O meio da sala 1, com o
mago (`I`) entre quatro caixas (`E`) e quatro botões (`0`):

```
********************}{****************************
********************|*|***************************
********************|0<={*************************
******************}>*****|************************
++++++++++++++++++|**E+E0|++++++++++++++++++++++++
******************|0*EI}>*************************
******************<={*E|**************************
+++++++++++++++++++++|0|++++++++++++++++++++++++++
*********************<>***************************
```

| Caractere | Significado |
|---|---|
| `*` | chão de grama |
| `+` | chão de pedra |
| espaço | água, o cenário do lado de fora das paredes |
| `I` | onde o mago começa |
| `E` | caixa |
| `0` | botão |
| `G` | cubo de gelo |
| `F` | baú de fogo |
| `W` `X` `Y` `Z` | portais, exatamente dois de cada letra usada |
| `=` `{` `}` `<` `>` `\|` `-` | paredes: simples, com borda de um dos lados, pontas e peças laterais |

O jogo começa em `sala0.txt` e abre o número seguinte a cada sala vencida. Quando o próximo arquivo não existe, o jogo mostra o final, então acrescentar uma `sala11.txt` cria uma décima segunda sala.
[CONVENCAO.txt](CONVENCAO.txt) é a legenda original da equipe para esses caracteres.

## Como começar

### Requisitos

- Um compilador C (GCC ou MinGW).
- **[raylib](https://www.raylib.com/)**, a biblioteca de gráficos e áudio. Foi testado com a
  raylib 5.0.

### Compilar e rodar

O jogo carrega as salas, imagens e sons da pasta em que roda, então abra-o a partir da pasta do
repositório.

**Linux**, com a [release da raylib](https://github.com/raysan5/raylib/releases) descompactada em
`raylib/`:

```bash
gcc main.c menu.c jogo.c -Iraylib/include raylib/lib/libraylib.a -lGL -lm -lpthread -ldl -lrt -lX11 -o mago
./mago
```

**Windows**, com a raylib instalada para o MinGW:

```bash
gcc main.c menu.c jogo.c -o mago.exe -lraylib -lopengl32 -lgdi32 -lwinmm
mago.exe
```

O jogo foi compilado primeiro com o Code::Blocks no Windows, e
[OMagoPerdido.cbp](OMagoPerdido.cbp) é esse arquivo de projeto.

## Estrutura do projeto

```
main.c             abre o jogo
menu.c             menu principal, configurações, skins e a tela de controles
jogo.c             as salas: carregamento, desenho, caixas, portais, fogo e gelo, cenas
sala0-10.txt       as onze salas
CONVENCAO.txt      a legenda da equipe para os caracteres das salas
images/            blocos, sprites, skins, cenas e a tela de controles nos dois idiomas
music/             músicas do menu, das cenas e da skin
sfx/               efeitos sonoros e falas
OMagoPerdido.cbp   projeto do Code::Blocks
```

## Limitações

- **As falas são só em português.** A opção em inglês traduz todo o texto e a tela de controles,
  mas não as vozes gravadas.
- **As configurações são arquivos de texto simples** (`skins.txt` e `idioma.txt`) gravados ao
  lado do jogo.
- **Duas ferramentas de teste ficaram no jogo.** `P` pula a sala atual, e *Draw Grid* desenha a
  grade dos blocos, com `C` passando pelos blocos sólidos e mostrando cada um no terminal.
- **O código-fonte está salvo em Latin-1**, então os acentos dos comentários em português podem
  aparecer quebrados nos editores e no GitHub.

## Licença

O código é distribuído sob a [Licença MIT](LICENSE). A maior parte da arte, da música e dos
efeitos sonoros não é nossa. Eles vêm de outros autores e não estão cobertos por ela.
