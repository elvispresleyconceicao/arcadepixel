# Arcade Pixel

Jogo pixel art estilo Atari antigo, com 4 personagens jogáveis em frente a um arcade neon.

## Personagens

Da esquerda para a direita na foto:
- Fábio — jaqueta amarela
- Fabrício — moletom cinza com desenho rosa e azul
- Cristiano — boné preto, cavanhaque
- Elvis Presley — jaqueta de couro preta com moletom branco

Ordem de Player no jogo:
- Player 1 = Elvis Presley — poder: Ficha de Ouro
- Player 2 = Cristiano — poder: Blindado, 4 vidas
- Player 3 = Fábio — poder: Velocidade
- Player 4 = Fabrício — poder: Pulo Alto

## Fase 1 — A Rua do Fliperama

Pegue as 12 fichas douradas, pule nos Glitchs roxos ou desvie deles e entre na porta do ARCADE com pelo menos 8 fichas.
Teclado e botões de toque no celular, com sons de fliperama.

## Como jogar no navegador

Abra `www/index.html` no navegador, ou rode `npm run dev` para servir a pasta `www`.

## Como gerar o .exe (Windows) e o .apk (Android)

Não compile localmente sem as ferramentas. O jeito certo aqui é o GitHub Actions:

1. Crie um repositório no GitHub (`elvispresleyconceicao/arcadepixel`) e envie todo este projeto.
2. A cada push na branch `main`, o workflow `.github/workflows/build.yml` roda:
   - Windows: instala Node, instala dependências, empacota com Electron Builder e publica o `.exe` como artefato da execução.
   - Android: instala Node e Java 17, sincroniza o Capacitor, compila com Gradle e publica o `.apk` (debug) como artefato da execução.
3. Baixe o `.exe` e o `.apk` na aba Actions da execução, em Artifacts.
4. Para uma release com os arquivos anexados, crie uma tag `v1.0.0` e envie — o workflow também publica uma Release no GitHub com o `.exe` e o `.apk`.

## Estrutura

- `www/index.html` — o jogo completo (exportado do artefato web)
- `electron/main.js` — janela do Electron para Windows
- `capacitor.config.json` — configuração do Capacitor para Android
- `android/` — criado pelo Capacitor na primeira sincronização (não versionar o conteúdo gerado, só o necessário; ver `.gitignore`)
- `.github/workflows/build.yml` — builds de .exe e .apk
- `assets/herois-pixel-arcade.webp` — arte pixel art dos 4 heróis
- `assets/foto-original.jpg` — foto original (não usada no jogo, guardada como referência)

## Desenvolvimento com o Phantom

O jogo continua sendo desenvolvido junto com o Elvis. Mudanças no jogo web devem ser exportadas de novo para `www/index.html` antes de um novo push, para o .exe e o .apk saírem atualizados.
