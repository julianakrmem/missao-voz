# Missão Voz — Vingadores

Brincadeira de estímulo à fala para crianças pequenas: a voz da criança aciona o poder do herói. A criança fala, e o herói dos Vingadores responde com o seu poder — toda tentativa vira poder, sem erro e sem "game over".

A detecção de voz é 100% local, feita com a Web Audio API no próprio aparelho: nenhum áudio da criança sai do dispositivo. O projeto é um PWA e funciona offline depois de instalado.

> É um apoio lúdico ao estímulo da fala e não substitui avaliação nem terapia fonoaudiológica.

## Objetivo

Estimular a fala de crianças pequenas de forma divertida e acolhedora, com modelo de fala do adulto, pista visual, causa e efeito imediato e reforço positivo. A força da animação vem da duração e do número de sílabas da fala, não do volume — assim a brincadeira não recompensa o grito.

## Tema: Vingadores

O tema do projeto é o dos Vingadores, com heróis como Homem de Ferro, Capitão América, Thor, Hulk, Viúva Negra e Gavião Arqueiro, cada um com suas cores e seu poder acionado pela voz da criança.

Os heróis vêm da biblioteca pública [Superhero API](https://akabab.github.io/superhero-api/api), gratuita e sem chave de acesso. Ela reúne personagens, poderes e imagens de super-heróis em dados abertos, que podem ser consultados para montar a equipe, exibir as imagens dos personagens e relacionar cada herói ao seu poder durante as missões.

## Como funciona

1. O alvo aparece com uma figura e o aplicativo fala a palavra-modelo.
2. O herói fica "escutando" e um brilho reage à voz da criança.
3. Quando a criança fala, o poder do herói é acionado, com força proporcional à duração e às sílabas da fala.
4. A missão comemora a tentativa e segue para a próxima palavra.
5. Em silêncio, o herói incentiva e repete o modelo, sem drama.

## Tecnologias

- **React** — interface do aplicativo
- **TypeScript** — tipagem e segurança do código
- **Vite** — ambiente de desenvolvimento e build
- **Web Audio** — detecção de voz 100% local no aparelho
- **PWA** — instalável e com funcionamento offline

## Como executar

Pré-requisito: [Node.js](https://nodejs.org/) instalado.

```bash
npm install
npm run dev
```

Depois, abra no navegador o endereço local exibido no terminal.

Para gerar a versão de produção:

```bash
npm run build
```

## Licença

Este projeto é distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## Autora
Juliana Carmem Costa — estudante de Medicina (FAG) e Terapia Ocupacional (UniFatecie), ex-programadora.
GitHub: https://github.com/julianakrmem
