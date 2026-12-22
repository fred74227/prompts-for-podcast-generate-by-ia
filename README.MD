# O Retorno do DAX: O lado luminoso do Power BI Project

Podcast de tecnologia criado **100% com Inteligência Artificial** — nome, roteiro, capa e voz gerados por IA. Projeto desenvolvido como desafio criativo de prompt engineering da [DIO](https://dio.me).

![Capa do podcast](assets/capa.jpeg)

## O Episódio 1

Que a Força dos dados esteja com você! No episódio de estreia, o apresentador Fred explica, em um tom descontraído e cheio de referências a Star Wars, o que é o **Power BI Project (PBIP)**, o que muda em relação ao tradicional `.pbix` e como o formato organiza relatório e modelo semântico em pastas abertas.

- **Áudio:** [`output/episodio_01.wav`](output/episodio_01.wav)
- **Roteiro final:** [`output/roteiro_o_retorno_do_dax.md`](output/roteiro_o_retorno_do_dax.md)

## Como foi feito

### 1. Nome do podcast — Gemini

Com o prompt em [`src/prompts/01-nome-podcast.md`](src/prompts/01-nome-podcast.md), pedi 5 sugestões de nomes com trocadilhos nerds (Star Wars, Harry Potter, Senhor dos Anéis) e uma palavra forte ligada ao Power BI. O Gemini sugeriu:

1. A Sociedade do Power BI: Um projeto para todos governar
2. Power BI e a Ordem do DAX: Dicas e feitiços para dominar seus dados
3. **O Retorno do DAX: O lado luminoso do Power BI Project** *(escolhido)*
4. Power BI e o Prisioneiro do Excel: A fuga rumo aos projetos modernos
5. O Império do Power Query: Novidades na galáxia dos dados

### 2. Roteiro — Gemini

O prompt em [`src/prompts/02-roteiro-ep01.md`](src/prompts/02-roteiro-ep01.md) define a estrutura do episódio (introdução, contexto, duas curiosidades e finalização) com regras claras:

- tom descontraído e nerd, com referências a Star Wars;
- apresentado por uma única pessoa (Fred);
- apenas texto falado, sem rubricas ou formatação;
- no máximo **2 minutos** e **1500 caracteres**.

### 3. Capa — Nano Banana (geração de imagem)

O prompt em [`src/prompts/03-capa-podcast.md`](src/prompts/03-capa-podcast.md) gerou a capa em proporção `1:1`, usando uma foto de referência do apresentador: podcaster ao microfone com dashboards holográficos em azul e dourado, estilo painel de nave espacial.

### 4. Voz e áudio — IA de texto-para-fala

O roteiro final foi convertido em áudio com Google AI Studio — Gemini 3.8 Flash TTS, voz Sadaltager, 1m46s, gerando o `episodio_01.wav`.

## Estrutura do repositório

```
├── assets/
│   └── capa.jpeg                        # Capa gerada por IA (exibida no README)
├── output/
│   ├── episodio_01.wav                  # Áudio do episódio 1
│   └── roteiro_o_retorno_do_dax.md      # Roteiro final do episódio
├── src/
│   └── prompts/
│       ├── 01-nome-podcast.md           # Prompt usado para gerar o nome (Gemini)
│       ├── 02-roteiro-ep01.md           # Prompt usado para gerar o roteiro (Gemini)
│       └── 03-capa-podcast.md           # Prompt usado para gerar a capa (Nano Banana)
└── README.MD
```

## Ferramentas utilizadas

| Ferramenta | Uso |
|------------|-----|
| Google Gemini | Nome do podcast e roteiro do episódio |
| Nano Banana (Google) | Capa do podcast |
| IA de texto-para-fala | Narração do episódio |

---

*Que a Força dos dados esteja com você.* 🎙️
