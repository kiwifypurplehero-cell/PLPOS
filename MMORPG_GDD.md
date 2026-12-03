# Project Aethelgard — Open-World 2D Pixel-Art MMORPG (Full-Stack Web)

## 1. Visão Geral e Regra de Execução Autônoma
- **Objetivo**: Construir um jogo MMORPG 2D de mundo aberto completo, jogável diretamente no navegador (Desktop e Mobile/Touch), com arquitetura cliente-servidor em tempo real, pixel art 100% procedural (zero dependências externas de imagens) e áudio sintetizado via Web Audio API.
- **Modo de Trabalho**: Você (Claude Code) é o arquiteto, pixel artist, sound designer e engenheiro full-stack. Execute cada fase de forma incremental, testando e validando cada módulo antes de avançar para o próximo. Não deixe placeholders ou funções vazias (`TODO`).

---

## 2. Stack Técnica e Arquitetura
- **Backend (Autoritativo em Tempo Real)**:
  - Node.js + Express + `ws` (WebSockets puros para baixa latência e baixo consumo de CPU/memória).
  - Persistência leve em SQLite (`better-sqlite3` ou `sqlite3`) ou JSON atômico com auto-save periódico para contas, inventário, atributos, posição e progresso de quests.
  - Game loop no servidor rodando a **20 ticks/segundo** (50ms) com validação de movimento, combate, respawn de monstros, drops e sincronização por área de interesse (*spatial partitioning / chunks*).
- **Frontend (Cliente HTML5 Canvas + UI)**:
  - HTML5 + CSS3 + JavaScript modular (ES Modules, sem necessidade de build complexo ou bundler pesado).
  - Renderização em `<canvas>` com `ctx.imageSmoothingEnabled = false` para pixel art nítida, câmera suave com interpolação e iluminação dinâmica (ciclo dia/noite e tochas).
  - Controles híbridos automáticos: Teclado/Mouse (`WASD` + clique/atalhos `1-6`) e Joystick Virtual + Botões de Ação na tela para dispositivos touch.

---

## 3. Direção de Arte Procedural (Pixel Art via Canvas Offscreen)
Como não há arquivos `.png` externos, crie um módulo `client/src/art/SpriteAtlas.js` que desenha sprites pixel-by-pixel em `<canvas>` ocultos na inicialização e os armazena em cache como texturas:
- **Paleta de Cores**: Paleta coesa estilo 16-bit (ex: *Endesga 32* ou *AAP-64*) com sombreamento (*dithering* e *hue-shifting*).
- **Tileset do Mundo (16x16 ou 32x32 escalado)**:
  - Grama (3 variações), terra, estrada de pedra, água animada (3 frames), areia, neve, paredes de masmorra, árvores, rochas, flores, construções e portais.
- **Personagens e Equipamentos (Modular / Paper-doll)**:
  - Corpo base animado (Idle, Walk 4 direções, Attack, Hurt) + camadas renderizadas por cima para capacete, armadura e arma equipada.
- **Monstros e Chefes**:
  - Slimes, Esqueletos, Goblins, Lobos Sombrios, Cavaleiros Corrompidos e um World Boss (Dragão Ancião) com sprites maiores (48x48 ou 64x64) e animações próprias.
- **Efeitos Visuais (VFX)**:
  - Partículas de corte, bolas de fogo, cura, números de dano flutuantes (*floating combat text*), nível acima (*Level Up*) e clima (chuva/neve/folhas).

---

## 4. Áudio Procedural (Web Audio API)
Crie `client/src/audio/SoundEngine.js` sem arquivos `.mp3`/`.ogg`:
- **Efeitos Sonoros (SFX)**: Golpe de espada, impacto, lançamento de magia, coleta de item/moeda, passo, clique de UI e fanfarra de Level Up.
- **Trilha Sonora Dinâmica**: Sequenciador chiptune/ambiente leve usando osciladores (`triangle`, `sine`, `square`) com melodias distintas para Vila Segura, Exploração e Combate, com botão de Mute na interface.

---

## 5. Sistemas de Gameplay (Escopo Completo)

### 5.1. Mundo Aberto Interconectado (Mapa Grande com Biomas)
Gere um mapa contínuo (mínimo `200x200` tiles) dividido em 4 regiões sem tela de carregamento:
1. **Vila de Oakhaven (Zona Segura / Hub)**: NPCs de loja, ferreiro, curandeiro, quadro de missões, baú de armazenamento e praça central para encontro de jogadores.
2. **Floresta Esmeralda (Níveis 1–5)**: Slimes, Lobos, recursos coletáveis (madeira, ervas) e ruínas iniciais.
3. **Deserto de Cinzas & Ruínas (Níveis 5–10)**: Esqueletos, Bandidos, minérios de ferro/ouro e entrada de masmorra.
4. **Pico Dracônico (Níveis 10–15+)**: Cavaleiros Sombrios e o **World Boss** com respawn anunciado globalmente.

### 5.2. Classes, Atributos e Progressão
- **3 Classes Jogáveis** (escolhidas na criação do personagem):
  - **Guerreiro**: Alta vida/defesa, ataque corpo a corpo em arco, habilidade de *Investida* e *Grito de Guerra*.
  - **Mago**: Dano mágico em área, *Bola de Fogo*, *Nova de Gelo* (lentidão) e *Teleporte Curto*.
  - **Arqueiro**: Alta velocidade/crítico, *Disparo Rápido*, *Flecha Venenosa* e *Armadilha*.
- **Atributos**: HP, Mana, Força (STR), Agilidade (AGI), Inteligência (INT), Vitalidade (VIT), XP e Pontos de Atributo distribuíveis ao subir de nível.

### 5.3. Inventário, Equipamentos, Crafting e Economia
- **Inventário em Grade (24 slots)** + **5 Slots de Equipamento** (Arma, Armadura, Capacete, Botas, Anel).
- **Raridades**: Comum (Branco), Incomum (Verde), Raro (Azul), Épico (Roxo), Lendário (Dourado).
- **Coleta e Crafting**: Árvores cortáveis e veios de minério no mundo aberto para forjar armas/armaduras melhores no Ferreiro da vila.
- **Comércio**: Compra e venda em NPCs e troca direta (*Trade*) ou drop no chão entre jogadores.

### 5.4. Quests, Social e Multiplayer
- **Sistema de Missões**: NPCs com ícones `!` e `?` sobre a cabeça (ex: caçar monstros, coletar minérios, derrotar o chefe) com recompensas de XP, ouro e itens.
- **Multiplayer Completo**:
  - Sincronização de posição, animação, nome, nível e equipamentos de todos os jogadores próximos.
  - **Chat Global e Local** + balões de fala flutuantes acima dos personagens.
  - **Sistema de Grupo (Party)** para dividir XP e ver a barra de vida dos aliados.
  - **Modo PvP Opcional**: Duelo 1v1 por convite ou zonas livres de PvP fora da vila.
  - **Minimapa em tempo real** mostrando terreno, NPCs, aliados, chefes e posição do jogador.

---

## 6. Estrutura de Pastas Obrigatória
Organize o projeto de forma limpa dentro de `/workspaces/PLPOS/mmorpg` (ou na raiz dedicada do jogo):
```text
mmorpg/
├── package.json
├── server/
│   ├── index.js            # Servidor HTTP + WebSocket + Loop 20 TPS
│   ├── database.js         # Persistência de jogadores e inventário
│   ├── worldMap.js         # Gerador determinístico do mundo 200x200 + biomas
│   ├── combat.js           # Fórmulas de dano, habilidades, loot e aggro de IA
│   └── entities.js         # Gerenciamento de Players, Mobs, NPCs e Drops
└── client/
    ├── index.html          # Interface HUD, inventário, chat, minimapa e canvas
    ├── style.css           # Estilo pixel-art RPG responsivo (PC e Mobile)
    └── src/
        ├── main.js         # Loop de renderização, input e rede WebSocket
        ├── art/
        │   └── SpriteAtlas.js  # Gerador procedural de tiles, chars, itens e VFX
        ├── audio/
        │   └── SoundEngine.js  # Sintetizador Web Audio API (SFX + Música)
        └── ui/
            └── HUD.js          # Inventário, status, chat, quests e controles touch
```

---

## 7. Roteiro de Execução por Etapas (Siga nesta ordem)
1. **Fase 1 — Fundação & Mundo**: Criar `package.json`, instalar dependências (`express`, `ws`), gerar o mapa `200x200` com os 4 biomas, servidor WebSocket funcional e cliente renderizando o mapa com movimentação multiplayer e chat.
2. **Fase 2 — Arte Procedural & Animações**: Implementar `SpriteAtlas.js` com tiles detalhados, sprites animados para as 3 classes, equipamentos visíveis no personagem, monstros e partículas.
3. **Fase 3 — Combate, IA & Classes**: Implementar ataque básico, 3 habilidades por classe, IA de monstros (patrulha, perseguição, ataque, retorno), respawn e textos de dano flutuantes.
4. **Fase 4 — Inventário, Itens, Crafting & Quests**: Implementar grade de inventário, equipamentos com bônus reais, coleta de recursos, NPCs de loja/quests e persistência em disco.
5. **Fase 5 — Áudio, Minimapa, Grupo & Polimento**: Adicionar `SoundEngine.js`, minimapa interativo, sistema de Party, ciclo dia/noite, controles touch mobile e iniciar o servidor testando tudo.