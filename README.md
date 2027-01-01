![Fire Emblem: Novo Mistério do Emblema · Tradução PT-BR · Setor 16](docs/img/capa.png)

# Fire Emblem: Novo Mistério do Emblema (PT-BR)

Tradução de **Fire Emblem: New Mystery of the Emblem** (Nintendo DS, Nintendo e
Intelligent Systems, 2010) para o português do Brasil. Feita pelo **Setor 16**, a partir
do original japonês: o jogo só saiu no Japão.

É a continuação de Shadow Dragon e a nova versão de Mystery of the Emblem, do Super
Famicom. Marth venceu a guerra e virou herói, mas o amigo Hardin, agora imperador de
Archanea, põe o continente em guerra outra vez. Desta vez você também entra na história,
com um personagem criado por você: um cavaleiro ou uma cavaleira da guarda de Marth.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

> **Aviso:** O jogo ainda não foi zerado do começo ao fim com a tradução nem testado em um DS de verdade. Quatro capítulos de uma versão anterior foram jogados, sem problemas. As conversas da base, os apoios, os finais e os Extras ainda não foram vistos jogando. Qualquer bug, é só avisar: [abra uma issue](../../issues).

O pacote traz o patch em BPS, o `LEIAME.txt` com todas as instruções e alguns
prints. Nenhuma ROM é distribuída: você aplica o patch na sua própria ROM japonesa.

## O que foi traduzido

- Todo o texto do jogo, mais de 6 mil mensagens: prólogo, capítulos, capítulos extras,
  Crônicas de Archanea, conversas da base, apoios, finais, lojas, tutoriais, menus,
  itens, armas, classes e descrições.
- A tradução parte do japonês. O avatar tem falas próprias na versão homem e na versão
  mulher, como no original.
- Gráficos com texto, mais de 380 arquivos: tela-título, menus, títulos de capítulo,
  faixas de turno, combate, cartões de tutorial, mapas da Enciclopédia, conexão, Fim de
  Jogo e Fim.
- O teclado de nomes ganhou letras e acentos do português, e o índice da Enciclopédia
  vai de A a Z.
- As classes têm forma feminina: Arqueira, Maga, Paladina, Sábia.
- Os nomes são os mesmos da nossa tradução de
  [Dragão das Sombras](https://github.com/setor16ptbr/fire-emblem-dragao-das-sombras-ptbr),
  que conta a história anterior. As armas que existem no Fire Emblem Heroes, o único jogo
  da série com tradução oficial em português do Brasil, seguem quase sempre o nome dele.

As decisões de tradução estão na seção 5 do [LEIAME.txt](LEIAME.txt).

## Prints

| | | |
|:---:|:---:|:---:|
| ![Tela-título](docs/img/prints/01-titulo.png)<br>Tela-título | ![Diálogo](docs/img/prints/06-dialogo.png)<br>Diálogo | ![Combate](docs/img/prints/11-combate.png)<br>Combate |
| ![Mapa](docs/img/prints/09-mapa.png)<br>Mapa | ![Previsão de combate](docs/img/prints/10-previsao.png)<br>Previsão de combate | ![Enciclopédia](docs/img/prints/12-enciclopedia.png)<br>Enciclopédia |
| ![Abertura](docs/img/prints/04-abertura.png)<br>Abertura | ![Tutorial](docs/img/prints/08-tutorial.png)<br>Tutorial | ![Dificuldade](docs/img/prints/03-dificuldade.png)<br>Dificuldade |

Os 13 prints estão em [docs/img/prints](docs/img/prints).

## Como aplicar

Você precisa da ROM japonesa **Rev 1**, sem nenhum patch. **Confira o CRC32 antes:**
existe uma ROM mais antiga do mesmo jogo (Rev 0, CRC32 `B6AF36B5`), que é a usada pelo
patch em inglês. Ela **não** serve aqui.

| | CRC32 | SHA-1 |
|---|---|---|
| Original (`.nds`, 134.217.728 bytes) | `2DA8A814` | `c724754fb09800833e9aceb2022fa100475b4369` |
| Traduzida v0.9.3 (134.217.728 bytes) | `4F73D682` | `a9c4d795425dd1b5477c368c8baba28833589d52` |

Aplique o `.bps` com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
(no navegador) ou o Flips. O passo a passo está no LEIAME.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude (Anthropic):** tradução e revisão do texto com japonês, inglês e português
  lado a lado; gráficos, ferramentas, montagem do patch e testes em emulador.
- **Direção e revisão humana (Epion, Setor 16):** decisões de nomes, tom e
  tratamento, aprovação das imagens e testes jogando.

## Créditos

- **Epion (Setor 16):** tradução, direção do projeto, revisão e testes.
- **The Heroes of Shadow:** o patch em inglês deles foi consultado para comparar o
  sentido das falas. Nenhum texto, fonte ou gráfico dele entrou nesta tradução.
- **melonDS:** emulador usado nos testes.

O conteúdo próprio deste repositório está sob a [licença MIT](LICENSE).
Fire Emblem e todo o conteúdo do jogo pertencem aos seus donos (Nintendo e
Intelligent Systems). Esta é uma tradução de fã, sem fins lucrativos e sem
relação com eles.

---

### English

Brazilian Portuguese translation of *Fire Emblem: New Mystery of the Emblem* (Nintendo
DS, Japan only) by Setor 16, released as *Novo Mistério do Emblema*. Translated from the
Japanese script, with the in-game graphics redone in Portuguese. Download the BPS patch
from [Releases](../../releases/latest) and apply it to the clean Japanese ROM, **Rev 1**
(CRC32 `2DA8A814`). The Rev 0 ROM used by the English patch will not work. The English fan
translation by The Heroes of Shadow was used for reference only. Made with AI assistance
(Claude) under human direction and review. The game has not been beaten from start to finish with the patch yet, nor tested on real hardware. Four chapters of an earlier version were played without issues. Base conversations, supports, endings and Extras have not been seen in actual play yet. No ROM is included.
