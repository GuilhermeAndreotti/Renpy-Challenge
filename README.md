# Guardian Call: Sagamihara Case

Visual novel curta feita em [Ren'Py](https://www.renpy.org/), com escolhas, combate por turnos e dois finais. Disponível em inglês e português do Brasil.

![Menu principal](docs/screenshots/menu-principal.jpg)

## Sobre o projeto

O Ren'Py Challenge é um projeto de estudo de Ren'Py e Python. O desafio é criar uma história completa, com começo, meio e fim, usando material original. As exceções são as músicas, livres de direitos autorais, e os cenários, feitos a partir de imagens editadas. Alguns personagens são baseados em personagens de outras obras, como a Makima (*Chainsaw Man*) e personagens de *Fate/Grand Order*.

## História

A magia chega à Terra por fissuras na realidade, e com ela vêm os elementais: criaturas que possuem animais, objetos e construções e se alimentam de almas humanas.

Em 2028, você é estagiário do Time B da Guardian Call, uma organização de caçadores com sede em Londres. Sua primeira missão de rank A é no Japão: visitantes de um parque de máquinas de venda em Sagamihara estão desaparecendo, e há sinais do raro elemento éter no local.

| Personagem | Quem é |
| --- | --- |
| **Você** | Estagiário do Time B. Você escolhe o nome e o elemento. |
| **Reiko Rikumi** | Chefe do Time B, usuária de terra. |
| **Frederick** | Espadachim que luta com fogo e katanas. |
| **Olivia** | Elemental de água em forma humana, barulhenta e quase imortal. |

![Frederick, Olivia e Reiko em Sagamihara](docs/screenshots/dialogo.jpg)

## Como funciona

- **Elemento:** fogo, terra, ar ou água. A escolha define seu amuleto, suas habilidades e qual inimigo absorve seus ataques na primeira batalha (ar não tem nenhum).
- **Escolhas:** decidir quem te acompanha e o que responder muda diálogos, e prestar atenção no Ato 1 abre uma vantagem na primeira batalha.
- **Combate por turnos:** duas batalhas com barra de vida. O chefe fica imune a um elemento por vez, então é preciso variar os ataques.
- **Finais:** o resultado da última batalha define qual dos dois você vê.

| Escolha do elemento | Amuletos |
| --- | --- |
| ![Escolha do elemento](docs/screenshots/escolha-elemento.jpg) | ![Reiko entrega um amuleto a Frederick](docs/screenshots/amuleto.jpg) |
| **Primeira batalha** | **Chefe final** |
| ![Batalha contra três máquinas de venda](docs/screenshots/batalha-maquinas.jpg) | ![Batalha contra a criatura da quintessência](docs/screenshots/chefe-final.jpg) |

## Como jogar

Ainda não há versão empacotada; o jogo roda pelo SDK do Ren'Py.

1. Baixe o [SDK do Ren'Py](https://www.renpy.org/latest.html). O jogo foi testado na versão 8.5.3.
2. Clone este repositório dentro da pasta de projetos do Ren'Py:

   ```sh
   git clone https://github.com/GuilhermeAndreotti/Renpy-Challenge.git
   ```

3. Abra o launcher do Ren'Py, selecione **Renpy-Challenge** e clique em **Launch Project**.

Também dá para iniciar direto pelo terminal:

```sh
/caminho/do/renpy-sdk/renpy.sh /caminho/do/Renpy-Challenge
```

### Idioma

O jogo começa em inglês. Para mudar, abra **Preferences** e escolha **Português (Brasil)** em **Language**.

![Tela de preferências com a opção de idioma](docs/screenshots/preferencias.jpg)

## Estrutura

```text
game/
├── script.rpy          # personagens, posições na tela e início do jogo
├── scripts/
│   ├── introduction.rpy
│   ├── act1/           # Londres e a sede da Guardian Call
│   └── act2/           # viagem, Sagamihara, batalhas e finais
├── tl/portuguese/      # tradução para pt-BR
├── screens.rpy         # menus e telas
├── gui.rpy, gui/       # aparência da interface
├── images/             # cenários, personagens e criaturas
└── audio/              # músicas e efeitos sonoros
```

## Licença

- **Código:** [MIT](LICENSE). Pode usar, modificar e distribuir livremente.
- **Personagens, história, mundo e artes originais:** [CC BY-NC 4.0](LICENSE-CONTENT.md). Pode usar e adaptar com crédito, mas é **proibido comercializar** sem permissão do autor.

O uso comercial não é permitido também porque alguns personagens são baseados em obras de terceiros, como *Chainsaw Man* e *Fate/Grand Order*. Os direitos sobre os personagens originais são de seus respectivos donos, e este projeto não tem vínculo com eles.

Músicas, efeitos sonoros e outros materiais de terceiros seguem as licenças de seus donos.
