# Super Wiki Completa — Path of Valheiman (`v7.5.7`)

> [!NOTE]
> Este guia foi extraído **100% do código-fonte compilado (`PathOfValheiman.dll`)**, dos catálogos internos (`tree.json`, `crafttree.json`, `classes.json`, `loot.catalog.json`, `gems.cards.tsv`) e do seu arquivo de configuração ativo (`ModMarcus/BepInEx/config/treextr.pathofvalheiman.cfg`, atualmente na dificuldade **Hard**).
>
> **Idioma:** Todas as explicações das mecânicas e fórmulas estão em **português**, mas **todos os nomes de itens, estações de trabalho, classes, maestrias, gemas, altares e eventos estão exatamente em INGLÊS** para você bater o olho e achar na hora dentro do jogo!


> [!IMPORTANT]
> **Catálogos Completos Extraídos do Código (100% dos Dados do Mod):**
> - [Todos os 46 Unique Gear & 36+ Unique Jewels (`uniques-and-jewels.md`)](./catalogs/uniques-and-jewels.md)
> - [Todas as 203 Skill, Support, Trigger & Aura Gems (`skill-gems.md`)](./catalogs/skill-gems.md)
> - [Todas as 16 Ascendancy Classes e Todos os Nós (`ascendancy-classes.md`)](./catalogs/ascendancy-classes.md)
> - [Passive Tree: Todas as 32 Keystones, Combat Masteries & 1.084 Notables (`passive-tree.md`)](./catalogs/passive-tree.md)
> - [Craft Tree: Todas as Craft Masteries & 229 Notables (`craft-tree.md`)](./catalogs/craft-tree.md)
> - [Runic Crafting: Todas as 88 Currencies, 16 Glyphs, 16 Map Affixes & Todos os Affixes (`crafting-and-affixes.md`)](./catalogs/crafting-and-affixes.md)
> - [Enciclopédia Interna Completa do Mod — 526 Tópicos (`in-game-encyclopedia.md`)](./catalogs/in-game-encyclopedia.md)
> - [Todas as 1.391 Constantes Internas / Knobs da DLL (`engine-constants.md`)](./catalogs/engine-constants.md)

---

## Índice Rápido
1. [Visão Geral, Estações de Trabalho e Atalhos](#1-visão-geral-estações-de-trabalho-e-atalhos)
2. [Progressão: Níveis, XP e Fontes de Pontos](#2-progressão-níveis-xp-e-fontes-de-pontos)
3. [Passive Tree (Combate), Attributes e Jewels](#3-passive-tree-combate-attributes-e-jewels)
4. [Ascendancy e as 16 Subclasses (Halls of Oaths)](#4-ascendancy-e-as-16-subclasses-halls-of-oaths)
5. [Craft Tree (16 Professions e Melhores Masteries QoL)](#5-craft-tree-16-professions-e-melhores-masteries-qol)
6. [Skill Board (Skill Gems, Support Gems, Trigger / Meta Gems e Auras)](#6-skill-board-skill-gems-support-gems-trigger--meta-gems-e-auras)
7. [Fórmulas Reais de Combate, Defences e Ailments](#7-fórmulas-reais-de-combate-defences-e-ailments)
8. [Loot, Raridades e Runic Crafting Completo](#8-loot-raridades-e-runic-crafting-completo)
   - [Todas as Runes e Punches](#82-todas-as-runes-e-punches-clique-direito-na-mochila)
   - [Runic Anvil: Passo a Passo, Potential, Uncommon Alloys e Todos os 16 Glyphs](#83-runic-anvil-passo-a-passo-potential-uncommon-alloys-e-todos-os-16-glyphs)
   - [Rune Carver Table: Enchantments (T1–T5, Bosses e Todos os T0 Exalted)](#84-enchantments-na-rune-carver-table-scrolls-t1t5-bosses-e-todos-os-t0-exalted)
   - [Essences, Sigils, Lord's Brands e Corruption](#85-essences-sigils-lords-brands-e-corruption)
   - [Tutorial Prático Completo: Escudo e Espada do Zero (Runic Anvil → Sigils → Rune Carver Table)](#86-tutorial-prático-completo-escudo-e-espada-do-zero-runic-anvil--sigils--rune-carver-table)
9. [World Encounters, Novos Bosses e Merchants](#9-world-encounters-novos-bosses-e-merchants)
   - [Rune Monoliths, Rungard e Morgrim](#91-rune-monoliths-e-os-chefes-rungard--morgrim)
   - [Blight Mist, Pacts e Mist Mother](#92-blight-mist-pacts-e-a-mist-mother)
   - [Looking-Glass, The Reflection e Great Looking-Glass (Legendary Items)](#93-looking-glass-the-reflection-e-o-great-looking-glass-legendary-items)
   - [Halls of Oaths (Book of the Halls — Dungeon de Salas)](#94-halls-of-oaths-book-of-the-halls--sistema-de-mapas-de-salas)
   - [Sealed Ships, Forgotten Treasure Maps, Merchants e Altar of Power](#95-sealed-ships-forgotten-treasure-maps-merchants-e-altar-of-power)
10. [Catálogo Completo de Unique Gear e Unique Jewels (Onde Dropar)](#10-catálogo-completo-de-unique-gear-e-unique-jewels-onde-dropar)

---

## 1. Visão Geral, Estações de Trabalho e Atalhos

O mod congela a progressão de skills vanilla do Valheim no `0` (mantendo 50% dos bônus de sets de armadura) para que toda a evolução do personagem venha das duas árvores (**Passive Tree** e **Craft Tree**, com 6.000+ nós), do **Skill Board** e do sistema de loot e crafting estilo *Path of Exile*.

### Novas Estações de Trabalho e Estruturas Construíveis do Mod (`Hammer`)
| Nome no Jogo (EN) | Para que serve e como usar |
| :--- | :--- |
| **`Azurite Kiln`** | Forno que mói `Azurite`, `Divine Azurite` e `Corrupted Azurite` transformando-as em **`Azurite Dust`**, **`Divine Azurite Dust`** e **`Corrupted Azurite Dust`**. |
| **`Rune Carver Table`** | Bancada principal de magia rúnica: fabrica **Runes**, **Rings** (ex: `Grave Call Ring`), **Sigils**, funde 5 **Elemental Essences** em 1 de estágio maior, aplica **Enchantments** aprendidos via Scrolls e repara Unique Items (por `5 Azurite Dust`). |
| **`Runic Anvil`** | Bigorna de endgame onde você gasta o **Potential** dos equipamentos junto com **`Azurite Dust`**, **Alloys** e **Glyphs** para forjar itens **Rare** direcionados (melhorias `Iron Vise` e `Silver Matrix` abrem novos slots na bigorna!). Também repara Uniques. |
| **`Runic Chest`** | Baú dedicado para organizar Runes, Dusts, Alloys e Glyphs — a **`Runic Anvil`** puxa automaticamente materiais guardados em `Runic Chests` próximos! |
| **`Vacuum Chest`** | Baú aspirador que puxa itens caídos por perto. |
| **`Inscription Gate`** | Portal especial do Runecarver construído com `Divine Azurite` / `Divine Azurite Dust`: segure **`Shift + E`** nele para abrir a lista/mapa e vinculá-lo diretamente a qualquer portal existente no mundo! |
| **`Ballista`** (via **`Siege hammer`**) | Constructo de combate montado em qualquer lugar com o item **`Siege hammer`** (não exige `Workbench`). Copia uma Crossbow da sua hotbar e atira seus Bolts automaticamente! |

### Atalhos Principais Configurados no Seu Perfil
| Tecla | Função | Requisito / Observação |
| :--- | :--- | :--- |
| **`P`** | Abre a janela principal do Mod | Abas para **Passive Tree**, **Craft Tree**, **Skill Board**, **Builds Manager** e **Wiki**. *(Pausa o mundo jogando solo; em co-op pausa se todos abrirem!)* |
| **`R`** | Reload manual de **Crossbow** | Descarta os virotes do pente (sem gastar munição) e começa nova recarga. |
| **`Shift + Z / X / C`** | Comer comidas dos slots 1, 2 e 3 do **Belt** | Usa os slots dedicados de comida na janela de equipamento. |
| **`Shift + V / B / N`** | Beber poções/meads dos slots 1, 2 e 3 do **Belt** | Usa os slots dedicados de poção do cinto. |
| **`Shift + Q`** | Alternar tipo de flecha/bolt ativo | Alterna entre os slots extras de munição abertos pela sua **`Quiver`**. |
| **`Alt + 1..8`** | Usar ferramenta dos **Tool Slots 1–8** | Segure `Alt` para exibir a barra de ferramentas abaixo da hotbar. |
| **`Alt + Right-Click`** | **Salvage / Dismantle** (Reciclar item) | Clique no item no inventário perto da estação dele (ou use a aba de Salvage da estação). |
| **`L`** / **`K`** | **Stack nearby** / **Sort bag** | Exige a mastery **`Tidy Pack`** (alcance de `10 m` para guardar nos baús próximos). |
| **`B`** | **`Hugin's Flight`** (câmera drone de build) | Com `Hammer` ou `Hoe` na mão + mastery **`Hugin's Flight`** (alcance `30 m`). |
| **`Shift + Y`** | **`Quick Mark`** no mapa | Olhe para um depósito de minério, dungeon, baú ou portal + mastery **`Quick Mark`**. |
| **`Shift + Scroll`** | Ajustar raio de baús/alimentação | Mire numa `Workbench`, `Smelter`, `Charcoal Kiln` ou `Spinning Wheel` e role o scroll. |
| **Segurar `Space`** | **Levitation** (se desbloqueada) | Flutua a `3,5 m` gastando `8 stamina/s` (`Shift` faz voo rasante a 100% da velocidade de corrida). |

> [!TIP]
> **Regras Globais de Balanceamento do Mod sobre o Vanilla:**
> - **Food** dá **65%** de Health/Stamina/Eitr originais antes dos nós de *Nourishment* da árvore (`Global food multiplier = 0.65`).
> - **Rested** tem **50%** da regeneração vanilla e **85%** da duração base antes dos nós de *Comfort / Rested*.
> - **Stagger** base das armas começa em **20%** do valor vanilla (`Vanilla stagger share = 0.2`) e sobe conforme você pega nós de Stagger.
> - **Vertical Melee Aim** está ligado (até `70°` para cima ou para baixo): seus golpes corpo a corpo vão exatamente na altura da mira!

---

## 2. Progressão: Níveis, XP e Fontes de Pontos

Os pontos ganhos por Bosses, Dungeons e Rune Monoliths ficam **salvos no seu personagem** e funcionam em qualquer mundo, mas entrar num servidor já avançado não herda conquistas que aconteceram sem você.

```mermaid
flowchart LR
    subgraph MainTree["Passive Tree (Combate)"]
        L["Levels (Max 170)\n+1 pt/level = 169 pts"]
        B["12 Bosses\n+4 pts cada = 48 pts"]
        M["Rune Monoliths (Max 12)\n+3 pts cada = 36 pts"]
        D["Cleared Dungeons (Max 36)\n+1 pt cada (max 8 por tipo)"]
    end
    subgraph Craft["Craft Tree (Pacífica)"]
        CL["Craft Levels\nAté 250 pts"]
        CT["Profession Tasks\n+1 pt cada (Até 150 pts)"]
        RS["Runestones Lidas\n+1 pt (Max 80 / 10 por bioma)"]
        EU["Eureka! Discoveries\nAté +10 pts por profession"]
    end
```

### Escalonamento de Biomas e Penalidade de XP (*Overlevelled*)
Cada bioma tem **dois números** no código: o **Loot/Monster Level** e o **Recommended Player Level** (que define quando seu XP começa a diminuir por estar forte demais para o bioma):

| Biome | Loot / Monster Level | Recommended Level (XP) | Quando o XP começa a cair? |
| :--- | :---: | :---: | :--- |
| **Meadows** | `1` | `1` | A partir do nv. `16` (cai até o piso de 5% no nv. `26`) |
| **Black Forest** | `19` | `16` | A partir do nv. `36` (cai até 5% no nv. `46`) |
| **Swamp** | `43` | `36` | A partir do nv. `65` (cai até 5% no nv. `75`) |
| **Mountain** | `77` | `65` | A partir do nv. `82` (cai até 5% no nv. `92`) |
| **Plains** | `97` | `82` | A partir do nv. `110` (cai até 5% no nv. `120`) |
| **Mistlands** | `130` | `110` | A partir do nv. `153` (cai até 5% no nv. `163`) |
| **Ashlands** | `181` | `153` | A partir do nv. `209` (acima do level cap `170`!) |
| **Deep North** | `246` | `209` | Sem penalidade |

* **Fórmula de XP por nível:** $\text{XP}_{\text{next}} = 29,15 \times \text{Level}^{1,1}$.
* **Night XP Bonus:** Jogar à noite dá **+50% de XP extra** em tudo!
* **Shared Combat XP:** Abates (incluindo de seus Minions, Pets, Companion e `Ballistas`) dividem o XP entre jogadores a até **40 m**.
* **Penalidade de Morte:** Perde apenas **0,1 level** (10% da barra do nível atual), sem perder níveis completos nem pontos gastos.
* **Como ganhar ponto de Dungeon Clear:** Mate **todos** os monstros e destrua **todos os spawners** lá dentro. Paga até `8` dungeons de cada tipo (`Burial Chambers`, `Sunken Crypts`, `Frost Caves`, `Infested Mines`, `Putrid Holes`, `Troll Caves`, cavernas da Hildir, etc.), até `36` no total.
* **`Eureka!` (Craft Points):** Qualquer ação que dê Craft XP tem **1% de chance inicial** de dar `+1 Craft Point` na hora (cai até `0,1%` na 7ª descoberta, máximo de **10 pontos por profession**).

---

## 3. Passive Tree (Combate), Attributes e Jewels

### Os Attributes
1. **`Strength` (*Might*):** Melhora **Health Regeneration** e **Carry Weight** (+1 unarmed damage a cada 5 Strength), além de escalar o *Skill Factor* das armas de Strength.
2. **`Dexterity` (*Finesse*):** Melhora **Stamina Regeneration** e **Evasion Rating**, além de escalar armas de Dexterity.
3. **`Intelligence` (*Spirit*):** Melhora **Eitr Regeneration** e **Maximum Rune Shield**, além de escalar cajados e armas de Intelligence.
4. **Atributos de Renúncia (`Ferocity`, `Prescience`, `Augury`):** Ativados quando você equipa as Unique Jewels **`Renunciation of Strength`**, **`Renunciation of Dexterity`** ou **`Renunciation of Intellect`**, convertendo seu atributo e escalando bônus especiais por ponto.

### Tipos de Nós e Custos de Refund (Respec)
* **Travel Nodes:** Nós da estrada que deixam escolher entre `Strength`, `Dexterity` ou `Intelligence`.
* **Notables & Masteries:** Ao chegar num nó de **Mastery** (quadrado com moldura de corrente), você gasta **+1 ponto** para escolher uma opção exclusiva da lista daquele cluster.
* **Keystones:** Passivas grandes que mudam mecânicas inteiras com um trade-off (ex: **`Deathless Host`** faz Minions nunca expirarem por tempo; **`Heavy Grip`** permite segurar arma Two-Handed em uma mão com Shield/Torch; **`Free Pair`** habilita dual-wield de duas armas separadas; **`Concentrated Barrage` / `Shotgun`** permite múltiplos projéteis da mesma salva acertarem o mesmo inimigo).
* **`Knowledge Portals`:** Ao alocar **1 `Knowledge Portal`**, **todos os outros `Knowledge Portals` da árvore viram vizinhos dele**! Você pode saltar para qualquer outro quadrante gastando só 1 ponto.
* **Custo de Refund (`Coins`):** `10 Coins` por nó normal | `50 Coins` (`5x`) por nó de Ascendancy | `100 Coins` (`10x`) para remover uma Mastery.

---

## 4. Ascendancy e as 16 Subclasses (Halls of Oaths)

Ao derrotar o chefe da casa do topo num mapa dos **`Halls of Oaths`** (Seção 9.4), o **`Ascension Altar`** desperta.
* Você escolhe **1 Ascendancy Class** e conquista até **8 Ascendancy Points** (`+2` pontos por Tier dos Halls: Tier I nv. 19, Tier II nv. 77, Tier III nv. 130, Tier IV nv. 181).
* Para trocar de classe depois de alocar nós, basta dar refund em todos os nós da classe por `Coins` e usar qualquer altar.

> [!IMPORTANT]
> No código atual (`classes.json`), **10 classes são abertas a todos (`common`)** e **6 estão em Early Access (`subscription` via PoV Link do Discord/Patreon)**. Todas estão detalhadas abaixo com os nomes exatos dos seus Notables em inglês:

### Ascendancies Abertas a Todos (`Common`)
| Ascendancy Class (EN) | Arquétipo | Principais Notables (EN) e Mecânicas |
| :--- | :--- | :--- |
| **`Jotun Heir`** | STR · Slams / Two-Handed | **`Rhythm of the Giant`** (a cada 2 Slams, 1 sai Charged automaticamente); **`Giant's Leap`**; **`Split the Earth`** (fissuras de `8 m`); **`The Earth Remembers`** (move 40% dos ailments restantes para o chão); **`Pin to the Wall`** (knockback contra parede vira stagger massivo); **`Stone Skin`** / **`Mountain Stance`**. |
| **`Berserker`** | STR · Rage & Armour Break | **`First Taste of Battle`** (+2 Rage por hit manual); **`Break the Limit`** (consome barra cheia de Rage em 8s para +50% mais efeito de Rage); **`Red Covenant`** (+4% mais life leech por ponto de Rage); **`Into the Open Wound`** (+60% mais dano no golpe decisivo); **`Twin Fangs`** (+16% mais dano e +50% armour break alternando machados). |
| **`Mead Jarl`** | STR · Meads, Throwing & Auras | **`Bottle in Hand`** / **`Battle Brew`** (arremessa garrafas de mead); **`Cellar on the Back`** + **`Endless Feast`** (sacrifica o slot de Cape para carregar um barril nas costas que transforma seus meads em auras!); **`To Your Health`** (cura/buffa aliados com arremesso); **`Hearth Within`** (escala com Comfort). |
| **`Dusk Marksman`** | DEX · Bows | **`One Arrow`** (+30% mais dano por flecha extra cancelada) **ou** **`Wide Volley`** / **`Arrow Rain`** (`20` flechas caindo do céu por flecha disparada); **`Overdraw`** (segurar +2s após puxada máxima dá até +100% dano); **`Spectral Archer`** / **`Off the Shoulders`** (arqueiros espectrais); **`Return Volley`** (flechas voltam perfurando por 35% dano). |
| **`Serpent Keeper`** | DEX/INT · Poison | **`Venom Reserve`** (guarda 50% do poison acima do limite); **`Squeeze the Venom`** (poison causa seu dano **2x mais rápido**); **`Serpent Brood`** (transfere 50% do poison ao morrer); **`Shed the Skin`** (dodge roll limpa 50% do poison em você e deixa trilha venenosa); **`Quiet Fever`** (até +40% mais poison damage após 2–6s sem bater). |
| **`Arena Spearman`** | STR/DEX · Spears & Shield | **`A Rank of One`** (estocadas criam Echo Thrusts de 50% dano); **`Measure of the Spear`** (+60% mais dano no eco acertando a ≥60% do alcance); **`Footwork in the Sand`** (recuo rápido de `1,8 m` após estocar); **`Champion's Answer`** (parry guarda carga de eco por 10s); **`Answering Step`** (avança no alvo após block/parry). |
| **`Fatebinder`** | STR/INT · Links, Co-op & Trinkets | **`Thread of Memory`** (mantém Link ativo por `5 s` sem o feixe); **`Shared Circle`** (vincula aliados/companion próximos a `4 m` automaticamente com 40% eficácia); **`Spectral Response`** (lança cópia espectral da sua arma com 40% dano quando aliado vinculado ataca); **`Shared Pulse`** / **`Bearer of Charms`** (Trinkets e Adrenaline compartilhados). |
| **`Element Weaver`** | INT · Ciclo Fire/Cold/Lightning | **`Three Voices`** (cargas de ressonância por 10s ao alternar elementos) **ou** **`Single Voice`** (acumula attunement focando num só elemento); **`Concord of Elements`** (ganha +30% do dano do cast como extra dividido entre Fire, Cold e Lightning); **`Elemental Mantle`**. |
| **`Seeress`** | INT · Spell Crit & Rune Shield | **`Eitr into Runes`** / **`Woven Shield`** (escala Rune Shield com Eitr); **`All Is Element`** / **`Fusion of Elements`**; **`Critical Affliction`** (críticos mágicos turbinam ailments); **`Spark into the Shield`** (recarrega Rune Shield) e penetração elemental (**`Flame Through`**, **`Frost Through`**, **`Storm Through`**). |

### Ascendancies em Early Access (`Subscription` / PoV Link)
* **`Steelskaldr`:** **`Living Steel`** anima armas guardadas nos slots para voarem e lutarem sozinhas gastando a própria durabilidade (1ª grátis, 2ª reserva `40` eitr, 3ª `80` eitr...); **`Eternal Forge`** regenera 1% de durabilidade máxima/s; **`Weapon Bulwark`** faz armas voadoras absorverem 40% dos hits em você; **`Edge of Ages`** (+3 base damage por 100 durabilidade atual) e **`Maker's Mark`** (+6% base defences por 100 max durability na armadura, até 60%).
* **`Siege Master`:** **`Siege Crossbows`** (+25% efeito de todos os implicits e affixes de Crossbow), **`Thrifty Armourer`** (25% chance da `Ballista` não gastar bolt + munição infinita nos slots de munição), **`Ballista on the Head`** (monta uma crossbow automática na sua cabeça!), **`Wound to the Limit`** / **`Ratchet Strike`** / **`Runes on the Frame`** (reparar sua `Ballista` carrega o tiro, dá +50% fire rate e transfere `Infusion`).
* **`Storm Lord`:** **`Ride the Storm`** (levitação barata), **`Mantle of Rain`**, **`Conductive Flesh`** & **`Split the Sky`** (acúmulo de Shock e Crit massivos contra alvos `Wet`), **`Will of Thunder`**.
* **`Phantom`:** Especialista em *Phantom Strikes*, com **`Muspelheim Reflection`** (fogo), **`Niflheim Reflection`** (gelo) e **`Endless Apparition`** (Phantom Strikes podem gerar novos Phantom Strikes recursivamente!).
* **`Gatesguard`:** **`Between the Roots of Yggdrasil`** (uso de `Knowledge Portals`), **`Shield in the Casting Hand`**, **`Runic Bulwark`** (usa Rune Shield para *Endurance*) e **`Shield into the Blow`**.
* **`Soulkeeper`:** Equipa **`Soul Rot Lantern`** (e **`Second Lantern`**) que acumula dano recebido e dispara feixes de Spirit encadeados; **`Pale Flame`** converte dano de Burning em Spirit Damage.
* **`Raven's Shadow`:** Mantém um bando de **Ravens imortais** (escalam com *Minion* **e** *Projectile* ao mesmo tempo), aplica cargas de **`Pecked`** (até 10x para explosão crítica), voa em **`Flock Form`**, troca Rune Shield por **`Raven's Veil`** (escudo sem teto máximo que cresce atacando/aparando) e posiciona o **`Ravens' Nest`** na árvore passiva para converter notables em sockets de jewel fortalecidos.

---

## 5. Craft Tree (16 Professions e Melhores Masteries QoL)

Na `v7.5.7`, a **Craft Tree** não tem mais névoa: todos os setores já estão abertos e visíveis desde o nível 1! Basta conectar nós a partir do centro (`1 Craft Point` por nó + `1 Craft Point` para escolher a opção de uma Mastery).

### Como Ganhar XP nas 16 Professions
1. **`Miner`:** Destruir blocos de pedra ou veios de minério (só o golpe final que quebra o bloco dá XP).
2. **`Smith`:** Criar/melhorar/reparar equipamentos de metal/pedra/obsidiana e fundir barras na `Smelter` / `Blast Furnace` (XP integral nas primeiras 60 barras/hora, 20% além disso).
3. **`Armorer` (*Tanner*):** Criar/melhorar/reciclar itens de couro/pele/osso/linho (Bows, Crossbows e Clubs contam sempre!) e fiar `Linen Thread` na `Spinning Wheel` (60/hora com XP cheio).
4. **`Runecarver`:** Criar/melhorar equipamentos mágicos (com `Refined Eitr`) e criar Runes/itens na **`Rune Carver Table`**.
5. **`Woodcutter`:** Derrubar árvores em pé (picar toras no chão não dá XP de profissão).
6. **`Builder`:** Construir peças que permaneçam por 10 min, reparar danos causados por monstros, desmontar ruínas naturais e criar equipamentos só de madeira.
7. **`Cook`:** Cozinhar no `Cauldron` / `Food Preparation Table` ou recolher carne assada sem queimar.
8. **`Brewer`:** Recolher lotes prontos do `Fermenter` e fabricar **Weapon Oils**.
9. **`Farmer`:** Colher plantações que você mesmo plantou.
10. **`Forager`:** Coletar berries, cogumelos, flores, galhos, pedras, flint, tar e enxofre na natureza.
11. **`Hunter`:** Matar animais selvagens (boars, deer, necks, wolves, bears, lox, hares, asksvin, aves, bats, drakes, serpents, bonemaws).
12. **`Herder`:** Domesticar animais, criar filhotes e alimentar animais domesticados famintos.
13. **`Fisher`:** Pescar com `Fishing Rod` (ou apanhar peixe fora d'água nunca pescado antes).
14. **`Pathfinder`:** Viajar a pé, planando ou voando por terreno novo (barco e portal não contam).
15. **`Shipwright`:** Navegar conduzindo o leme de navios e construir barcos.
16. **`Delver`:** Abrir baús do mundo pela 1ª vez e saquear suportes/baús de dungeons e dos `Halls of Oaths`.

### 🏆 Melhores Craft Masteries (Nomes Exatos em Inglês para Buscar na Craft Tree!)
Digite esses nomes na barra de busca da **Craft Tree** (`P`):
* **`Grave Tether`:** Ao morrer, você **não perde o equipamento vestido**, nem as armas/escudos da hotbar, nem as ferramentas dos Tool Slots! Também marca seu túmulo no mapa até esvaziá-lo.
* **`Nearby Chests (equipment)` / `Nearby Chests (supplies)` / `Nearby Chests (building)`:** Fabrica, dá upgrade e constrói puxando materiais direto dos baús próximos!
* **`Tidy Pack`:** Libera os botões/atalhos **`L`** (*Stack nearby*, `10 m`) e **`K`** (*Sort bag*).
* **`Ore Portals`:** Permite levar minérios, barras e alloys rúnicas por portais após matar o boss daquele bioma, pagando um pedágio de **25%** do metal (`Ore portal toll = 0.25`).
* **`Portal Web`:** Entrar em qualquer portal abre o mapa-múndi com **todos os portais do mundo** para você escolher o destino com um clique!
* **`Chest Feed`** & **`Loom Chain`:** `Smelters`, `Charcoal Kilns` e `Spinning Wheels` puxam minério/madeira/flax automaticamente do baú mais próximo (`6 m` base; olhe para a estação e use `Shift + Scroll` para ajustar o raio).
* **`Broad Sowing`:** Plantio em grade até **15×15**! Com o `Cultivator`, use `Shift + Q/E` para linhas/colunas, `Q/E` para escolher o canto/centro, `Scroll` para girar (`7,5°`) e `Shift + Scroll` para espaçamento. *(Combine com **`Cuttings`** para ganhar seeds de berries/cogumelos/ervas selvagens com 6% de chance e plantá-las com **`Any Soil`** + **`Tight Beds`**!).*
* **`Open Shipyard`** & **`Salvage Float`:** Desmontar um navio longe de `Workbench` cria um **`Packed ship`** (caixa com o barco + carga que passa por portal!). Se um barco afundar ou item cair em mar fundo, boia numa caixa marcada no mapa. *(Existe também **`Field Portal`** para empacotar/montar **`Packed portal`** sem `Workbench`!).*
* **`Any Beast`**, **`Any Saddle`**, **`Beast Bearer`** & **`Beast Portal`:** Domestica cervos, ursos, necks e lebres; monta animais sem sela (`Ctrl + E`); carrega animais pequenos no colo por portais (`Ctrl + E`) e faz pets seguindo atravessarem portais/dungeons com você. *(Para comandar seu **Companion** dedicado, use o chifre de comando / `Leader's Horn`).*
* **`Master's Mark`** & **`Fitted Set`:** Permitem dar upgrade em Armas e Armaduras **+1 Quality além do limite máximo vanilla**!
* **`Balanced Blade`** (+10% weapon damage), **`Fitted Plate`** (+10% heavy armour), **`Balanced Grip`** (-10% attack stamina) & **`Padded Fit`** (-25% light armour weight): `25%` de chance independente ao criar/melhorar o item de gravar o bônus permanentemente nele!
* **`Whetstones`:** Libera receitas de `Whetstones` (Bronze, Iron, Silver, Black Metal, Flametal) na `Forge` / `Black Forge` para reparar **25% da durabilidade** em campo com clique direito sem bancada.
* **`Every Door`** (*Delver*): Abre e fecha automaticamente qualquer porta do jogo (inclusive de dungeons se você tiver a chave na mochila) ao passar!
* **`Sleep by the Fire`:** Sente-se (`X`) perto de uma fogueira à noite para dormir até o amanhecer sem cama nem teto!

---

## 6. Skill Board (Skill Gems, Support Gems, Trigger / Meta Gems e Auras)

Na aba **Skill Board** (`P`), você monta suas habilidades ativas, passivas e automáticas num tabuleiro hexagonal:

1. **Os 3 Tipos de Uncut Gems (Drops):**
   * **`Uncut Skill Gem`:** Lapida em ataques (*Techniques*), feitiços (*Spells*), *Auras* ou *Curses* (ex: `Heavy Strike`, `Cyclone`, `Crossing Cuts`, `Flurry of Steel`, `Blade Dash`, `Fan of Knives`, `Cleave`, `Haul`, `Rage Whirl`, `Quake`, `Bonebreaker`, `Rapid Thrusts`, `Barrage`, `Scatter Bolt`, `AP Rounds`, `Firestorm`, `Frostbolt`, `Arc`, `Storm Orb`, `Comet`, `Volatile Dead`, `Ragnarok Brand`, `Rot Brand`, etc.).
   * **`Uncut Support Gem`:** Lapida em gemas de suporte que modificam gemas vizinhas (ex: `Chain`, `Duration`, `Economy`, `Echo`, `Buildup`, `Ailment Burst`, etc.).
   * **`Uncut Trigger Gem`:** Lapida em **Meta Gems** (ativadores automáticos: `Trigger on Hit`, `Trigger on Crit`, `Trigger on Block`, `Trigger on Parry`, `Trigger on Ignite / Shock / Freeze`, `Trigger on Kill Bleeding / Burning`, `Circle of Malice` / `Aura`).
   * *Como lapidar ou subir nível:* Dê **Right-Click** na Uncut Gem na mochila para escolher uma nova gema **ou** elevar em `+1 Level` uma gema existente (se a Uncut Gem for de nível maior). *(Lembre-se: cada nível extra aumenta o poder, mas também encarece o custo de Stamina/Eitr da skill!).*
2. **Conexões Hexagonaise Capacity:**
   * **Não precisa linkar com itens:** Basta colocar duas gemas em **casas vizinhas que dividam um lado** e elas já se conectam!
   * Respeite a **Capacity** total do tabuleiro (se ultrapassar, o tabuleiro inteiro fica inativo). Casas trancadas abrem cumprindo a tarefa mostrada no tooltip delas ou usando um **`Awakening Chisel`**.
3. **As 3 Fileiras de Skill Buttons (Acima do Tabuleiro):**
   * **Fileira 1 = Arma no Slot `1` da hotbar** | **Fileira 2 = Arma no Slot `2`** | **Fileira 3 = Arma no Slot `3`**.
   * Cada fileira mapeia os 3 botões do mouse: **Left-Click**, **Middle-Click (Scroll)** e **Right-Click**.
   * **Atenção:** Qualquer ataque ou feitiço manual colocado no tabuleiro **só funciona se você atribuí-lo a um desses botões**! *(Colocar uma skill no Right-Click substitui o Block enquanto aquela arma estiver na mão).*
4. **Como Usar Meta Gems (Cast Automático):**
   * Coloque uma **Trigger / Meta Gem** ao lado de uma **Spell Gem** no tabuleiro.
   * A Meta Gem vai **reservar Eitr** proporcional ao custo dos spells vizinhos, acumular **Energy** quando você bater/critar/bloquear e **disparar o Spell automaticamente com qualquer arma**!
   * **Diferença crucial (`v7.5.4+`):** Lançar um Spell manualmente pelo botão custa **Eitr + Stamina**. Um Spell disparado por uma Meta Gem custa **apenas Eitr (zero Stamina)**!
5. **Granted Skills (Faixa Inferior do Tabuleiro):** Armas como Staves, **`Sceptre of the Pious`** (que concede o Meta-Spell **`Smite`**), **`Siege hammer`** (`Siege Ballista`) e certos nós/Uniques geram gemas gratuitas abaixo do tabuleiro — arraste-as para o tabuleiro para conectá-las a Supports!

---

## 7. Fórmulas Reais de Combate, Defences e Ailments

### 7.1 Matemática de Dano (*Increased* vs *More*)
$$\text{Final Damage} = (\text{Base} + \text{Flat}) \times \text{Skill Factor} \times \left(1 + \sum \text{Increased \%}\right) \times \prod \left(1 + \text{More \%}\right)$$
* **`Increased` (`% increased`):** Todos somam juntos.
* **`More` (`% more` ou `×`):** Multiplicadores finais independentes.
* **Damage Conversion:** Acontece antes dos `%`; o dano convertido recebe aumentos **tanto do tipo antigo quanto do novo tipo**.
* **Movement Speed × Stamina:** Cada **+1%** de Movement Speed acima de 100% aumenta em **+3,33% o gasto de Stamina ao correr** (reduzível por `Reduced run stamina cost` até o piso de 15%).
* **Effective Range (Bows vs Crossbows):** Bows causam 100% de dano até **12 m**, caindo até **20%** aos **28 m** (ampliado por *Effective Range*). **Crossbows causam 100% de dano a qualquer distância** e transformam `Additional Projectiles` em **Loaded Bolts extras no pente**!

### 7.2 Ordem Exata das Defesas (Ao Receber um Golpe)
1. **`Evasion Rating` (Esquiva Passiva):** Contra a Enemy Accuracy ($\text{Acc} = 30 + 0,48 \times \text{Lvl} \times (1 + 0,15 \times \text{Stars})$).
   * Chance: $\frac{\text{Evasion}}{3 \times \text{Acc}}$ (cap pré-decay `150%`). Cada esquiva multiplica a chance por **0,8x** até ficar **8 s** sem sofrer ataques.
   * **Custo:** Esquivar passivamente consome de **4% a 18% da sua Max Stamina** conforme o peso do golpe evitado!
2. **`Glancing Blows`:** Todo personagem já tem **25% de chance base** de reduzir o dano de golpes não-bloqueados em **35%** (sujeito ao teto global de redução genérica de 60%, `DamageTakenFloor = 0.4`).
3. **`Fortification`:** `-2%` hit damage taken por stack (base `5` stacks = `-10%`, dura `4 s`).
4. **`Endurance` (*Steadfast*):** Reduz em **20% base** (cap **75%**) a porção de qualquer hit ou DoT que fique abaixo do seu *Endurance Threshold*.
5. **`Resistances` (Fire, Frost, Lightning, Poison, Spirit):** Cap padrão de **75%** (`+Max Resistance` eleva; `Blast Resistance` tem cap fixo de 75%).
   * **Fim das Imunidades de Monstros:** Monstros "Immune" do Valheim vanilla agora têm apenas **50% de resistência** (*Very resistant* = 30%, *Resistant* = 20%, *Slightly* = 10%), e **nenhum monstro tem resistência a Spirit Damage** (mortos-vivos, fantasmas e Charred ainda sofrem dano extra)!
6. **`Block / Parry`** e **`Armour`:** Shields concedem `Armour` passiva igual a **25% do seu Base Block Power**. Monstros das Mountains em diante também possuem Armour física (até 20% do dano de referência — quebre com Blunt!).
7. **`Rune Shield` (*Energy Shield*):** Camada azul sobre a barra de vida (bases como `Mage Armor` e os novos Wards mágicos `Amber Ward`, `Briar Ward`, `Mire Ward`, `Crystal Ward`, `Norn Ward`, `Seeker Ward`, `Ember Ward`, `Elder Eye Ward` dão Rune Shield base).
   * **Cuidado:** **Poison e Spirit Damage atravessam o `Rune Shield` direto na sua Health!**
   * Recarrega após **5 s** sem tomar dano (nem evadir), recuperando `10 + 6% do máximo` por segundo.
8. **`Leech` (Life / Eitr / Rune Shield):** Cada golpe cria uma instância de `2%/s`, somando até o teto de **20% do máximo por segundo**.

### 7.3 Tabela Matemática de Ailments
*(Ailment Threshold base = **62,5%** da vida base do alvo; **Low Life / Low Resource** = **≤ 35%**; **Full** = **≥ 99%**).*

| Ailment (EN) | Tipo de Dano | Como Aplica | Valores Exatos no Código |
| :--- | :--- | :--- | :--- |
| **`Burning` (*Ignite*)** | **Fire** | Camadas de *Flammability* por `8 s` (20% por threshold; Tar +30%, `Wet` corta pela metade). Chance = soma das camadas. | **25% do Fire hit por segundo** por **4 s**. *(Nota: enquanto o alvo estiver `Chilled`, o dano de Burning pausa, mas a duração continua correndo!)* |
| **`Chill`** | **Frost** | Barra de condição (*Ailment Gauge*). | Reduz **Action Speed** (ataque, cast, movimento) e pausa `Burning`. Esvazia sem novos hits de gelo. |
| **`Shock`** | **Lightning** | Camadas de *Conductivity* por `8 s` (25% por threshold). Chance = soma das camadas. | Alvo sofre **+20% mais dano de todas as fontes** (escala até **+50%**) e mais stagger por **3 s**. |
| **`Bleeding`** | **Slash** *(Pierce conta 50% se habilitado)* | **0% de chance base!** Exige `% chance to bleed` na árvore/item/gema. | **20% do Slash hit por segundo** por **4 s**, **atravessando Armour**. |
| **`Poison`** | **Poison** *(Separado de Elemental!)* | **0% de chance base!** Exige `% chance to poison` (>100% aplica múltiplos venenos). | **15% do Poison hit por segundo** por **4 s**. Acumula até **3 stacks base** por jogador (+`Limit`). |
| **`Impale`** | **Pierce** | Chance por hit perfurante. | **+5% Physical Damage recebido por stack**, até **5 stacks base** (+25%), dura **8 s**. |
| **`Armour Break` (*Corrosion*)** | **Blunt** | Barra progressiva desde o 1º hit contundente. | Reduz a Armour física do alvo para todos (já conta no próprio hit!). |
| **`Execute`** | Qualquer Hit direto | Mata na hora ao deixar HP ≤ threshold. | Fator por raridade do inimigo: Common `100%`, Magic (1–2★) `75%`, Rare (3–4★) `50%`, Unique (5★+)/Boss `33,3%`. |

---

## 8. Loot, Raridades e Runic Crafting Completo

### 8.1 Regras de Loot, Raridade, Como Ler o Tooltip (`1P + 1S` vs `3P + 3S`) e Azurite
* **Raridades e Limite de "Gavetas" (`P` = `Prefix`, `S` = `Suffix`):**
  * **`Common` (Branco):** `0P + 0S` (`0` modificadores aleatórios — item recém-criado na `Workbench`/`Forge`).
  * **`Magic` (Azul):** `1–2` modificadores, sendo **no máximo `1 Prefix + 1 Suffix` (`1P + 1S`)**. Nunca cai nem rola 2 Prefixes ou 2 Suffixes num item azul!
  * **`Rare` (Amarelo):** `3–6` modificadores, sendo **no máximo `3 Prefixes + 3 Suffixes` (`3P + 3S`)** *(em `Jewels` e `Trinkets` raros: `3–4`, máx `2P + 2S`)*.
  * **`Unique` (Laranja):** Nome e propriedades próprias fixas (ex: `Millstones of the Thornwall`); reparo custa **`5 Azurite Dust`** na `Rune Carver Table` ou `Runic Anvil`.
  * **`Legendary` (Vermelho):** Fusão de 1 `Rare` + 1 `Unique` na `Looking-Glass Anvil`.
  * *(Nota: **`Base properties` / Implicits** — o bônus fixo no topo de Rings, Belts e Crossbows — **não ocupam** vaga de `P` nem de `S`. Já **1 `Enchantment`** da `Rune Carver Table` **ocupa** 1 vaga livre de `P` ou `S`!)*
* **Como os Nomes dos Itens Aparecem no Jogo (`Segure Alt` no Tooltip!):**
  * Diferente de Diablo/EpicLoot (que renomeia o título do item para *"Shield of the Undying"*), no **Path of Valheiman** os itens **Magic** e **Rare** **mantêm o nome original do equipamento** no topo do card (ex: **`Iron Buckler`**, **`Silver Sword`**, **`Briar Ward`**) e mostram o subtítulo colorido da raridade logo abaixo (**`Magic Shield`**, **`Rare Sword`**). Apenas itens **`Unique`** mudam de nome!
  * **Segure `Alt`** passando o mouse sobre o item: o jogo exibe ao lado de cada linha a etiqueta cinza exata da gaveta e do Tier — por exemplo **`P T3`** (`Prefix Tier 3`) ou **`S T4`** (`Suffix Tier 4`) — onde **`T1` é o tier inicial (Lvl 1)**, subindo até **`T8` (Lvl 320)** e **`T0` (Exalted/Especial)**!

#### Exemplos Reais de Tooltips como Ocorrem Dentro do Jogo (Segurando `Alt`)
```text
┌──────────────────────────────────────────────────────────┐
│  Iron Buckler                              (Azul · Magic)│
│  Magic Shield · Item level 43 · Potential 65 / 65        │
├──────────────────────────────────────────────────────────┤
│  MODIFIERS (1P + 1S — Limite máximo de um item Magic!)   │
│  • 28% increased item block power                  [P T3]│
│  • +15% to poison resistance                       [S T3]│
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│  Silver Sword                             (Amarelo · Rare)│
│  Rare Sword · Item level 77 · Potential 50 / 65          │
├──────────────────────────────────────────────────────────┤
│  MODIFIERS (3P + 3S — Item Rare completo com 6 afixos!)  │
│  • 29% increased item damage                       [P T4]│
│  • Adds 16–21 frost damage                         [P T4]│
│  • 27% increased ailment buildup while wielding    [P T4]│
│  • +2.8% to item critical strike chance            [S T4]│
│  • 14% reduced stamina cost of attacks             [S T4]│
│  • +12 Strength                                    [S T4]│
└──────────────────────────────────────────────────────────┘
```
> **Dica de Ouro (`P` vs `S`):** Se a sua `Silver Sword` acima tivesse apenas `2 Prefixes` e já estivesse com os **`3 Suffixes` lotados**, usar uma **`Great Rune of Ascent`** (+1 propriedade) ou aplicar um **Enchantment** na `Rune Carver Table` **obrigatoriamente adicionaria um `Prefix`**! E se quiser remover um Suffix ruim sem arriscar seus Prefixes perfeitos, use o **`Unbinding Glyph of Suffixes`** na `Runic Anvil`.

* **Drop Gate (`Equipment drop gate = 0`):** Um item base só começa a cair como loot mágico/raro depois que você **desbloqueou a receita dele** (conheceu todos os materiais)!
* **Mimic Chests:** Baús nunca abertos têm **5% de chance em dungeons** e **2,5% na superfície** de virarem um Mimic!
* **Mineração de `Azurite`:** Encontre **`Azurite veins`** (Black Forest em diante; muito comuns nas Mountains acima de 100m). **Picareta não funciona!** Fabrique um **`Bronze Rune Chisel`**, **`Iron Rune Chisel`**, **`Black Metal Rune Chisel`** ou **`Flametal Rune Chisel`**. Veios dão `Azurite`, `Divine Azurite` ou `Corrupted Azurite` (cinzéis mágicos podem até transformar um veio comum em Divine ou Corrupted ao bater!). Moa tudo no **`Azurite Kiln`**.

### 8.2 Todas as Runes e Punches (Clique Direito na Mochila)
*(Funcionam em Equipamentos e também nos Mapas empacotados dos `Halls of Oaths`!)*

| Item Name (EN) | Efeito Exato |
| :--- | :--- |
| **`Rune of Insight`** | Identifica um item não identificado. |
| **`Rune of Spark`** | Transforma um item **Common** em **Magic** adicionando 1 propriedade. |
| **`Rune of Weaving`** | Adiciona a 2ª propriedade a um item **Magic** com apenas 1 propriedade. |
| **`Rune of Change`** | Reforja um item **Magic**, trocando suas 1–2 propriedades por novas aleatórias. |
| **`Great Rune of the Jarl`** | Adiciona +1 propriedade a um item **Magic** e o transforma em **Rare** (nv. 43+). |
| **`Great Rune of Ascent`** | Adiciona **+1 nova propriedade aleatória** a um item **Rare** com slot livre (nv. 43+). |
| **`Great Rune of Oblivion`** | **Remove 1 propriedade** aleatória de um item (respeita propriedade selada; nv. 43+). |
| **`Great Rune of Fate`** | Rola novamente os **valores numéricos** dos modificadores explícitos do item (e atualiza itens de versões antigas; nv. 77+). |
| **`Great Rune of First Essence`** | Rola novamente os valores numéricos dos **Implicits** do item. *(Usada num item de Room dos Halls of Oaths fora da pilha, muda o tipo da sala mantendo o bioma!; nv. 77+).* |
| **`Rune of the Crimson Seal`** | **Sela permanentemente** 1 propriedade aleatória num item **Rare** cheio (nunca mais muda; um Enchantment selado vira propriedade normal!). |
| **`Rune of Corruption`** | Corrompe o item de forma imprevisível e trava futuras edições rúnicas (pesos exatos na Seção 8.5). |
| **`Tear of the Nameless`** | *(Moeda mais rara do jogo — Mirror of Kalandra!)* Cria uma **cópia espelhada (`Reflected`)** idêntica de um equipamento não-Unique, não-Corrupted e não-Reflected. |
| **`Runic Punch`** | Altera o número de sockets (0–3): **35% de chance de `+1` socket**, **65% de `-1` socket**. *(Não funciona se houver Sigils nos sockets normais; Sigils não saem, só são substituídos por outro).* |
| **`Divine Punch`** / **`Corrupted Punch`** | Recolore 1 ou mais sockets normais para **Divine Sockets** (**+50% poder do Sigil!**) ou **Corrupted Sockets**. |
| **`Rune of the Blood Challenge`** | Ofereça num Altar de Boss ou **`Altar of Summoning`**: o próximo chefe invocado nasce com **+1 Star** (acumula até **+5 Stars**!). |
| **`Great Rune of Awakening`** | Use encostado num **`Rune Monolith`** concluído, entrada de Dungeon limpa ou Fortress para **resetar e redespertar** a luta e o loot! |
| **`Great Rune of Return`** | Teleporta você direto para casa. |
| **`Rune of the Open Gate`** | Use num portão dos **`Halls of Oaths`** para remover instantaneamente o cooldown entre incursões. |
| **`Rune of Renewed Trade`** | Dê Right-Click nela com a loja aberta para renovar na hora o estoque de **Haldor (`Finds`)**, **`Sigrid Far-Road`** ou **`Hallvard Stone-Tally`**! |
| **`Rune of Guise`** / **`Rune of Resurrection`** | Aplica aparência visual (Transmog) / Ressuscita aliado caído. |

### 8.3 `Runic Anvil`: Passo a Passo, `Potential`, Uncommon Alloys e Todos os 16 Glyphs
> [!TIP]
> **Dúvida Clássica — Preciso de Minério Incomum (`Alloy`) para usar a `Runic Anvil`?**
> **NÃO!** Subir o nível normal da peça (`Quality 1 → 2 → 3 → 4`) continua sendo na **`Workbench` / `Forge` / `Black Forge`** com ferro/bronze comum. Já a **`Runic Anvil`** serve para **forjar/editar os `Prefixes` e `Suffixes` mágicos**:
> 1. **Forja sem Alloy (`Forge` puro):** Coloque qualquer equipamento (`Common`, `Magic` ou `Rare`) na `Runic Anvil` só com `Azurite Dust` e clique em **`Forge`** → ele vira imediatamente um **`Rare` completo com 6 propriedades novas (`3P + 3S`)** (ou `2P + 2S` em Jewels/Trinkets), 100% aleatórias!
> 2. **Forja Direcionada COM Alloy (`Uncommon Ore` → `Alloy`):** Colocar 1 ou mais **Alloys** nos slots antes de clicar em **`Forge`** **NÃO custa `Potential` extra** e faz os Prefixes/Suffixes daquele tema saírem **5x mais (~1/3 das rolagens)**! *(Upgrades **`Iron Vise`**, **`Silver Matrix`** + mastery **`Runic Vise`** abrem até **4 slots** na bigorna).*
> 3. **Melhoria Cirúrgica sem Reforjar (`Apply glyph`):** Coloque um **Main Glyph** sozinho (sem Alloy) e o botão vira **`Apply glyph`** — permitindo dar **`+1 Quality`** (`Glyph of Brokkr`), **`×1.25 Durability`** (`Reinforcing Glyph`), **`+5 Item Level`** (`Glyph of Ascension`) ou remover só 1 afixo ruim (`Sifting Glyph` / `Unbinding Glyph`) **sem perder os bônus que o item já tem**!

Todo equipamento normal/mágico/raro tem **65 Potential** (`BaseCost = 0 Potential`, `BaseDust = 30 Azurite Dust`, **5% base Critical Craft chance** que gasta metade do Potential). **Segredo crucial da `v7.5.7`:** Clicar em **`Forge`** usando apenas **`Azurite Dust` + `Alloys` (sem Glyphs) custa `0 Potential`** — apenas os **Glyphs** consomem `Potential`! Quando o Potential chega a `0`, o item continua funcionando normalmente, mas a `Runic Anvil` fecha novas edições nele.

* **Mapa Rápido — Onde Entra Cada Material?**
  1. **`Uncommon Ores` → `Alloys` (Slots da `Runic Anvil`):** O minério incomum bruto **não entra cru** na bigorna — derreta `1:1` na **`Smelter`** comum para virar uma barra de **`Alloy`**. Cada Alloy custa **`0 Potential`** (`+5` ou `+8 Azurite Dust`) e multiplica em **~5x (~35% das rolagens)** os bônus daquele tema:
     * **`Ember Steel`** (`Hot Iron Ore`, `+5 Dust` — Fire) | **`Rime Steel`** (`Frost Iron Ore`, `+5 Dust` — Frost) | **`Elemental Alloy`** (`Thunder Copper Ore`, `+5 Dust` — Fire/Frost/Lightning) | **`Bog Bronze`** (`Bog Scrap`, `+5 Dust` — Poison/DoT) | **`Barrow Silver`** (`Barrow Silver Ore`, `+5 Dust` — Spirit/Minions) | **`War Steel`** (`Scarlet Tin Ore`, `+5 Dust` — Physical/Melee) | **`Flying Rune Alloy`** (`Arrow Copper Ore`, `+8 Dust` — Projectiles/Ranged) | **`Whisper Silver`** (`Whisper Silver Ore`, `+8 Dust` — Spells/Eitr) | **`Bastion Alloy`** (`Heavy Tin Ore`, `+5 Dust` — Defences/Block) | **`Ancestral Alloy`** (`Runebearing Copper Ore`, `+5 Dust` — Health/Regen/Attributes) | **`Wayfarer Alloy`** (`Wind Tin Ore`, `+5 Dust` — Movement/Speed).
  2. **`Glyphs` (Slots da `Runic Anvil`):** Consomem `Potential` (além dos `30 Azurite Dust` base da ação). Entram junto com Alloys no modo **`Forge`** ou sozinhos no modo **`Apply glyph`**.
  3. **`Sigils` (Vão nos *Sockets* do item na mochila, NÃO na bigorna):** Abra `1–3 Sockets` no item com **`Runic Punch`**, transforme o buraco em dourado com **`Divine Punch`** (**Divine Socket = multiplicador `×1.5` / `+50%` no poder do Sigil!**) e dê `Right-Click` no **`Sigil`** na mochila para encaixá-lo!

* **Todos os 16 Glyphs da `Runic Anvil` (com Custos Exatos de `Potential` e `Dust`):**

| Glyph Name (EN) | 1º Bioma | Custo Adicional (`+30 Base Dust`) | O que faz na `Runic Anvil` |
| :--- | :---: | :---: | :--- |
| **`Glyph of Three Knots`** | Meadows | `8 Pot` · `+10 Dust` · `+10 Divine` | A forja gera **4 propriedades em vez de 6** (`2P + 2S`), deixando o **melhor tier disponível 2x mais provável**. |
| **`Glyph of the Norns`** | Black Forest | `5 Pot` · `+5 Dust` | Rola os valores numéricos **2 vezes** dentro do tier e fica com o melhor. |
| **`Glyph of Cleansing`** | Black Forest | `10 Pot` · `+5 Dust` | Remove **todos** os prefixes e suffixes, mantendo a base, quality e sockets. |
| **`Reinforcing Glyph`** | Black Forest | `10 Pot` · `+5 Dust` | Multiplica a **Max Durability do item por ×1,25** permanentemente a cada uso! |
| **`Glyph of the Depths`** | Swamp | `5 Pot` · `+10 Dust` · `+10 Divine` | Propriedades raras ficam **3x mais prováveis** na forja. |
| **`Glyph of Ascension`** | Swamp | `10 Pot` · `+5 Dust` | Aumenta **+5 Item Level** até o teto (liberando tiers superiores de afixos!). |
| **`Unbinding Glyph of Prefixes`** / **`Suffixes`** | Swamp | `5 Pot` · `+5 Dust` | Remove **1 Prefix** aleatório (ou **1 Suffix** aleatório). |
| **`Glyph of Echo`** | Mountain | `4 Pot` · `+10 Dust` · `+10 Divine` | **35% de chance** de preservar cada outra Alloy e Glyph usados na ação (este glyph sempre é gasto). |
| **`Glyph of Delay`** | Mountain | `2 Pot` · `+5 Dust` | **30% de chance** de **não gastar Potential** na ação! |
| **`Glyph of Memory`** | Plains | `10 Pot` · `+15 Dust` · `+30 Divine` | Ao reforjar o item, **preserva 1 propriedade existente** aleatória. |
| **`Sifting Glyph`** | Plains | `10 Pot` · `+15 Dust` · `+30 Divine` | Remove garantidamente uma propriedade do **tier mais fraco** do item! |
| **`Glyph of Tempering`** | Mistlands | `10 Pot` · `+10 Dust` · `+10 Divine` | Ao forjar com Alloys, sorteia **2 vezes o tier** de cada propriedade nova das alloys selecionadas e guarda o melhor. |
| **`Glyph of the Last Heat`** | Mistlands | `20 Pot` · `+15 Dust` · `+30 Divine` | Ao forjar com Alloys, sorteia **3 vezes o tier** das alloys selecionadas (ou aposta 50% subir todos os tiers / 50% queimar o Potential). |
| **`Glyph of Brokkr`** | Ashlands | `15 Pot` · `+15 Dust` · `+30 Divine` | Adiciona **+1 Quality permanente** mantendo todas as propriedades atuais! |
| **`Glyph of the Void`** | Deep North | `35 Pot` · `+15 Dust` · `+30 Divine` | **25% de chance** de abrir um **Phantom Socket** além do limite de 3 sockets! (2º phantom socket: `8,3%`, 3º: `2,8%`). |

### 8.4 Enchantments na `Rune Carver Table` (Scrolls T1–T5, Bosses e Todos os T0 Exalted)
* **Gasta `0 Potential`!** Encantar, remover ou trocar encantamento na aba **`Enchant`** da `Rune Carver Table` nunca consome `Potential`.
* **Os 3 Tipos de Scrolls (`Right-Click` na mochila para aprender permanentemente):**
  * **`Scroll of Enchantment`** (temas *Fire, Frost, Lightning, Poison, Spirit, War, Archery, Sorcery, Warding, Vitality, Travel, Craft, Gathering*, `I` a `V`): Cai de baús (3%), baús de dungeon (12%), elites (4–8%) e bosses (60%). Libera os tiers **`T1` a `T5`**.
  * **`Scroll of Ancient Will`** (ex: *Eikthyr, Bonemass, Moder, Yagluth, The Queen, Fader, Rungard, Morgrim, Mist Mother, The Reflection*): Cai dos Bosses e libera os **encantamentos exclusivos daquele Boss** (`T1` *Faded* até `T5` *Undying*).
  * **`Scroll of Exalted Enchantment`** (`8%` em bosses acima de Mistlands): Libera o **Tier `T0` especial**!
* **Regras de Encaixe:** Máximo de **`1 Enchantment` por item** (`Common`, `Magic` ou `Rare`; um item `Common` encantado vira `Magic`), ocupando **1 vaga livre de `Prefix` ou `Suffix`** e sem repetir o mesmo grupo de atributo já presente no item.
* **Custos na `Rune Carver Table`:** `T1` = 20 `Azurite Dust` | `T2` = 40 Dust | `T3` = 70 Dust | `T4` = 110 Dust + 10 `Divine Azurite Dust` | `T5` = 160 Dust + 25 Divine Dust | **`T0`** = 250 Dust + 60 Divine Dust | **Remover Enchantment** = **`10 Azurite Dust`**.

#### Todos os Encantamentos Especiais `T0` (*Exalted Enchantments*)
| Enchantment `T0` (EN) | Gaveta & Slot | Efeito Exato no Código |
| :--- | :---: | :--- |
| **`First Blood`** | `Prefix` · Weapon | Seu **1º golpe** contra um inimigo com vida intacta causa **`×2` de dano**! |
| **`Rhythm`** | `Suffix` · Weapon | Cada golpe seguido no mesmo alvo dá **`+3% increased attack speed`**, até `8x` (**`+24%`**; reseta se errar ou ficar `3 s` sem bater). |
| **`Cruel Eye`** | `Suffix` · Weapon | Um acerto crítico num inimigo com Ailments **prolonga a duração dos Ailments em `+2 s`**. |
| **`Riposte`** | `Suffix` · Shield | Acertar um **Parry** prepara um contra-ataque por `3 s`: seu próximo hit melee nesse inimigo **ignora `25%` da Armour dele**! |
| **`Last Breath`** | `Prefix` · Armour / Shield | Um golpe fatal deixa você vivo com **`1 Health`** (cooldown de `300 s`). |
| **`Answering Heat`** | `Suffix` · Armour / Shield | Inimigo cujo ataque de Fire atingir você **pega fogo automaticamente** (`100%` do hit recebido). |
| **`Rime`** | `Suffix` · Armour / Shield | Qualquer inimigo que atingir você recebe **`Chill`**. |
| **`Grounding`** | `Suffix` · Armour / Shield | **Imune a acúmulo de `Shock`**; ataques de Lightning recebidos adicionam **`50%` do raio ao seu próximo ataque**! |
| **`Antidote`** | `Suffix` · Armour / Shield | **`25%` do dano de `Poison`** ativo em você **cura você** em vez de machucar! |
| **`Anvil`** | `Prefix` · Heavy Armour | Golpes mais fracos que **`5%` da sua Max Health** causam **zero de dano**! |
| **`Shade`** | `Prefix` · Evasion Armour | Evadir um golpe faz os inimigos **perderem você de vista por `1 s`**. |
| **`Light Step`** | `Suffix` · Legs | Água rasa e pântanos **não desaceleram mais você**. |
| **`Unbreakable`** | `Suffix` · Weapon / Armour / Shield / Tool | Redução massiva de perda de durabilidade. |

### 8.5 Essences, Sigils, Lord's Brands e Corruption
* **4 Estágios de Essences & Sigils (`Faded` -> `Smouldering` -> `Raging` -> `Undying`):**
  * **Elemental Essences** (`Essence of Fire / Frost / Lightning / Poison / Spirit`): **100% de drop** de qualquer criatura que tenha um modificador daquele elemento! Junte **5 iguais** na `Rune Carver Table` para criar 1 do estágio seguinte.
  * **Boss Essences** (`25%` de drop dos Bosses): Adicionam 1 propriedade exclusiva daquele Boss ignorando o Item Level! (`Faded` nv. 1–42 = Tier 2; `Smouldering` nv. 43–129 = T2/T4; `Raging` nv. 130–245 = T2/T4/T6; `Undying` nv. 246+ = T4/T6/T8).
  * **Sigils** (ex: `Sigil of the First Storm`, `Sigil of the Ancient Roots`, `Sigil of the Grave Mire`, `Sigil of the Frost Wing`, `Sigil of the Ashen Crown`, `Sigil of the Misty Hive`, `Sigil of the Last Flame`, `Sigil of Broken Chains`, `Sigil of the Crimson Brood`, `Sigil of the First Oath`, `Sigil of the Oath Devourer`, `Sigil of the Other Side` e os 5 Elementais): Criados com `1 Blank Runestone + 1 Essence + Azurite/Divine Dust`. Força por estágio: `Faded` **30%**, `Smouldering` **45%**, `Raging` **65%**, `Undying` **100%** (+50% extra se encaixado num **Divine Socket**!).
* **Lord's Brands (`25%` de drop dos Bosses):** `Brand of the First Storm` (Eikthyr), `Brand of the Deep Roots` (Elder), `Brand of the Grave Mire` (Bonemass), `Brand of the Mountain Mother` (Moder), `Brand of the Dead Crown` (Yagluth), `Brand of the Misty Hive` (Queen), `Brand of the Last Flame` (Fader), `Brand of the Eternal Frost` (Kall). Usada num item, **ascende a base do item para o bioma seguinte** ao do chefe; usada num **`Altar of Power`**, ascende o bioma inteiro!
* **Pesos Reais da `Rune of Corruption`:** `~30%` nada muda (só vira Corrupted) | `~20%` altera valores (±20%, 15% chance de sumir 1 afixo) | `~17%` **preenche todos os afixos vazios e vira Rare completo** | `~15%` **adiciona um Corrupted Implicit poderoso** (+1 quality, +25% todos afixos, +25% poder de sigils, +1 socket, etc.) | `~8%` sobe ou desce 1 tier em todos os afixos | `~5%` transforma em outro item da mesma base | `~5%` **destrói o item**!

### 8.6 Tutorial Prático Completo: Escudo e Espada do Zero (`Runic Anvil` → `Sigils` → `Rune Carver Table`)

Abaixo está o ciclo completo pegando **um Escudo (`Silver Shield`) e uma Espada (`Silver Sword`) recém-fabricados limpos** na `Forge` nas Mountains (`Item level 77`, que libera até o **`Tier 4 / T4`** natural de afixos) e transformando ambos em itens `6/6` de endgame:

#### 🛡️ Exemplo A: `Silver Shield` Limpo → Escudo Tank de Parry (`3P + 3S` + `Riposte T0` + `Sigil`)

1. **Item Base Limpo (`Forge`):** `Common Shield · Item level 77 · Potential 65 / 65 · Durability 200 · 0P + 0S`.
2. **Etapa 1 — Forja Direcionada na `Runic Anvil` (`Forge`):**
   * Derreta `Heavy Tin Ore` → **`Bastion Alloy`** e `Runebearing Copper Ore` → **`Ancestral Alloy`** na `Smelter`.
   * Preencha os 4 slots da `Runic Anvil`:
     * **Slot 1 — `Bastion Alloy`** (`0 Pot`, `+5 Dust`): **~5x mais chance** (~35% dos sorteios) para *Block, Armour e Resistances*.
     * **Slot 2 — `Ancestral Alloy`** (`0 Pot`, `+5 Dust`): **~5x mais chance** para *Max Health, Regen e Attributes*.
     * **Slot 3 — `Glyph of Tempering`** (`+10 Pot`, `+10 Dust`, `+10 Divine`): Sorteia o **Tier (`T1..T4`) 2 vezes** nos bônus das Alloys e fica com o maior!
     * **Slot 4 — `Glyph of the Norns`** (`+5 Pot`, `+5 Dust`): Sorteia o **valor numérico 2 vezes** dentro do Tier e guarda o maior!
   * *Custo de clicar em `Forge`:* **`15 Potential`** (sobra `50/65`) + **`55 Azurite Dust`** (`30 base + 25`) + **`10 Divine Azurite Dust`**.
   * *Resultado:* Escudo vira **`Rare` `3P + 3S` cheio** (5 bônus `T4` e 1 Suffix `T3` mais fraco: `[S T3] 14% increased health regeneration`).
3. **Etapa 2 — Durabilidade & Limpeza Cirúrgica na `Runic Anvil` (`Apply glyph`):**
   * Coloque **`Reinforcing Glyph`** sozinho (`10 Pot`, `35 Dust`) → **`Apply glyph`** → **Max Durability `×1.25`** permanente (`200 → 250`, sobra `40/65 Pot`).
   * Como o escudo está `3P + 3S` lotado (e a `Rune Carver Table` exige 1 vaga livre!), coloque **`Sifting Glyph`** sozinho (`10 Pot`, `45 Dust`, `30 Divine`) → **`Apply glyph`** → ele **arranca garantidamente o menor Tier** (`[S T3]`), deixando o escudo **`3P + 2S`** (`1 Suffix livre`, sobra `30/65 Pot`)!
4. **Etapa 3 — Socket Dourado + `Sigil` (na Mochila):**
   * Use **`Runic Punch`** (abre `1 Socket`) + **`Divine Punch`** (vira **Divine Socket = multiplicador `×1.5`**) e encaixe **`Raging Sigil of the Frost Wing`** (`65% × 1.5 = 97.5%` da força máxima → `29.2%` do dano aparado volta como hit de Frost/Chill!).
5. **Etapa 4 — Encantamento na `Rune Carver Table` (Aba `Enchant` — `0 Potential` gasto!):**
   * Na vaga livre de `Suffix`, aplique **`+24% increased parry bonus` (`T4`, `110 Dust + 10 Divine`)** *ou* o Exalted **`Riposte` (`T0`, `250 Dust + 60 Divine`)**!

```text
┌──────────────────────────────────────────────────────────┐
│  Silver Shield                            (Amarelo · Rare)│
│  Rare Shield · Item level 77 · Potential 30 / 65         │
│  Block Power: 83 (+38%) · Parry: 1.5x · Durability: 250  │
├──────────────────────────────────────────────────────────┤
│  MODIFIERS (3P + 3S — Sendo 1 Suffix Enchanted!)         │
│  • 38% increased item block power                  [P T4]│
│  • +29 to maximum health                           [P T4]│
│  • +15 armour                                      [P T4]│
│  • +20% to fire resistance                         [S T4]│
│  • +19% to frost resistance                        [S T4]│
│  ✦ Riposte: parrying readies one counter for 3 s. [Ench ]│
│    Your next melee hit ignores 25% enemy armour.  [S T0 ]│
├──────────────────────────────────────────────────────────┤
│  SOCKETS (1/1 — Divine Socket ×1.5)                      │
│  ◆ Raging Sigil of the Frost Wing:                       │
│    Parrying chills the attacker as a frost hit of 29.2%  │
│    of the parried damage                                 │
└──────────────────────────────────────────────────────────┘
```

#### ⚔️ Exemplo B: `Silver Sword` Limpa → Espada Physical/Fire `6/6` (`0 Pot` Trick + `Three Knots` + `Yagluth Enchant`)

1. **Item Base Limpo Upado na `Forge`:** `Common Sword · Quality 4 · Item level 77 · Potential 65 / 65 · 0P + 0S`.
2. **Truque Opcional de `0 Potential`:** Colocar apenas **`War Steel`** (`Scarlet Tin Ore`) + **`Ember Steel`** (`Hot Iron Ore`) sem nenhum Glyph custa **`0 Potential`** e `40 Azurite Dust` por clique em **`Forge`**!
3. **Etapa 1 — Forja `2P + 2S` de Alta Precisão na `Runic Anvil` (`Forge`):**
   * Coloque **`War Steel`** (`0 Pot`, `+5 Dust` — ~5x Physical/Crit) + **`Ember Steel`** (`0 Pot`, `+5 Dust` — ~5x Fire/Burn) + **`Glyph of Three Knots`** (`+8 Pot`, `+10 Dust`, `+10 Divine` — gera **`2P + 2S`** com **2x mais chance do Tier máximo `T4`** e **já deixa `1 Prefix` e `1 Suffix` livres**!) + **`Glyph of Tempering`** (`+10 Pot`, `+10 Dust`, `+10 Divine` — rola o Tier 2x).
   * *Custo:* `18 Potential` (sobra `47/65`) + `60 Azurite Dust` + `20 Divine Azurite Dust`.
4. **Etapa 2 — Estourando o Limite de Quality (`Glyph of Brokkr`) + `Sigil`:**
   * Na `Runic Anvil`, aplique **`Glyph of Brokkr`** sozinho (`15 Pot`, `45 Dust`, `30 Divine`) → **`+1 Quality` permanente (`Quality 4 → 5`)** mantendo todos os afixos! *(Sobra `32/65 Pot`)*.
   * Na mochila, abra socket com **`Runic Punch`** + **`Divine Punch`** (`×1.5`) e encaixe **`Undying Sigil of the Ashen Crown`** (`7.5% × 1.5 = 11.25%` do dano físico ganho como Extra Fire Damage!).
5. **Etapa 3 — `Rune Carver Table` + Fechamento `6/6` com `Great Rune of Ascent`:**
   * Na `Rune Carver Table` (`Prefixes 2/3 · Suffixes 2/3`), como a espada já possui `% increased item damage`, não é permitido repetir outro bônus desse mesmo grupo (como `First Blood`). Coloque no **3º Prefix livre** o Boss Enchantment do **`Scroll of Ancient Will: Yagluth` (`T4`, `110 Dust + 10 Divine`)**: **`Gain 6.4% of Physical Damage as Extra Fire Damage`**! *(Agora os Prefixes estão `3/3` e falta só `1 Suffix`!)*.
   * Na mochila, bata 1 **`Great Rune of Ascent`** na espada: como os 3 Prefixes já estão cheios, ela **obrigatoriamente adiciona o 3º `Suffix`** (ex: `+6.2% increased attack speed`), fechando a espada `6/6`!
   * *(Dica Ultra-Endgame: bater uma **`Rune of the Crimson Seal`** nessa espada `6/6` tem `1/6` de chance de selar o Enchantment, transformando-o numa propriedade normal permanente e liberando a vaga de Enchantment de novo!).*

```text
┌──────────────────────────────────────────────────────────┐
│  Silver Sword +1                          (Amarelo · Rare)│
│  Rare Sword · Quality 5 · Item level 77 · Potential 32/65│
│  Slash: 129 (+30% local) · Fire: 17–22 · Spirit: 45      │
├──────────────────────────────────────────────────────────┤
│  MODIFIERS (3P + 3S Completos!)                          │
│  • 30% increased item damage                       [P T4]│
│  • Adds 17–22 fire damage                          [P T4]│
│  ✦ Gain 6.4% of Physical Damage as Extra Fire     [Ench ]│
│                                                   [P T4 ]│
│  • +2.9% to item critical strike chance            [S T4]│
│  • 44% increased burning build-up                  [S T4]│
│  • 6.2% increased attack speed (via Rune of Ascent)[S T4]│
├──────────────────────────────────────────────────────────┤
│  SOCKETS (1/1 — Divine Socket ×1.5)                      │
│  ◆ Undying Sigil of the Ashen Crown:                     │
│    Gain 11.25% of this weapon's physical damage as       │
│    extra fire damage                                     │
└──────────────────────────────────────────────────────────┘
```

---

## 9. World Encounters, Novos Bosses e Merchants

### 9.1 `Rune Monoliths` e os Chefes **`Rungard`** & **`Morgrim`**
* Existem **30 `Rune Monoliths`** no mundo (`600 m` entre eles). Até **12** pagam **+3 Passive Tree Points cada** (`36 pontos`!).
* **Como vencer:** Aguente **100 segundos** (80s nos Meadows) dentro do domo contra ondas a cada `10 s` (ou mate todas as ondas antes do tempo).
* **Invocando no `Altar of Summoning`:**
  * Monolith normal vencido garante 1 **`Visage of the First Warden`** (e revela o **`Altar of Summoning`** no mapa). Coloque **5 `Visage of the First Warden`** na hotbar e ofereça no altar para invocar **`Rungard, the Thousand-Faced Warden`**!
  * Monolith corrompido (dentro de uma `Blight Mist`) garante 1 **`Corrupted Visage of the First Warden`**. Ofereça **5** no `Altar of Summoning` para invocar **`Morgrim, the Shattered Lord`**!
  * *Mecânica obrigatória:* Quando Rungard ou Morgrim petrificarem e chamarem servos, **apenas Pickaxes causam dano neles**!

### 9.2 `Blight Mist`, Pacts e a **`Mist Mother`**
* Névoa vermelha que dura **3 dias in-game** (o timer pausa enquanto houver jogador dentro).
* **`Altar of the Pact` (até 7 por névoa):** Enquanto a janela do pacto está aberta, monstros te ignoram. Sele pactos para ganhar bônus enormes de Currency, Gems, Glyphs, Jewels e Rarity naquela névoa em troca de buffs nos monstros.
* **`Altar of the Mist Mother`:** Mate monstros blighted para encher a barra da névoa até **100%** e invoque a chefe **`Mist Mother`** (+4 Tree Points na 1ª kill, `1–2 Rune of Corruption` garantidas, `Essence of the Mist Mother` e 10% `Tear of the Mist Mother`).

### 9.3 `Looking-Glass`, **`The Reflection`** e o **`Great Looking-Glass`** (Legendary Items)
* **`Looking-Glass`:** Espelhos que surgem pelo mundo (+5 níveis acima do bioma, duram `15 min` fora de combate). Inimigos comuns lá dentro têm `14%` de chance de dropar **`Shard of the Last Reflection`**.
* **Boss `The Reflection`:** Aparece nos espelhos ou ao oferecer **`Shard of the Last Reflection`** num **`Altar of Summoning`**.
  * *Como não morrer:* Saia das nuvens de bruma antes de **9 segundos** (senão é instakill!); quando ele se esconder na névoa, ache e quebre o **espigão de vidro**; **pare de bater durante a Guard dele** (reflete **60%** do dano, 100% no Deep North!).
  * *Drops:* +4 Tree Points (1ª kill), **100% `Looking-Glass Totem`** (coloque no chão para absorver 60 monstros mortos -> vira um **`Looking-Glass Shard`** que abre seu próprio espelho customizado!), **50%** `Name in Silence` / `Answer from Mist`, **20%** em qualquer espelho de ganhar **`Vow of the Looking-Glass`** (máx 2 na árvore).
* **`Great Looking-Glass` (Como Forjar um Item LEGENDARY):**
  * **15% dos `Looking-Glass` naturais do mundo** viram um **`Great Looking-Glass`** quando você se aproxima pela 1ª vez!
  * Lá dentro fica a **`Looking-Glass Anvil`** (uso único):
    1. Coloque **1 Item `Rare`** (com **≥ 50 Potential** e não-Corrupted) + **1 Item `Unique` do mesmo tipo**.
    2. Clique em **1 propriedade do Unique** na tooltip (essa passa **100% garantida**!) e ajuste o contador se quiser tentar puxar propriedades extras (`40%` na 2ª, `16%` na 3ª... cada extra aumenta as ondas em +50%!).
    3. Clique para forjar e **sobreviva por 60 segundos**! Se vencer, os dois itens se fundem num **Item `Legendary`**. *(Se todos caírem, o espelho quebra e os dois itens somem!).*

### 9.4 `Halls of Oaths` (`Book of the Halls` — Sistema de Mapas de Salas)
* Há **1 entrada dos `Halls of Oaths` por bioma** (marcada junto com os Vegvisirs dos chefes!).
* No saguão seguro ficam o mercador **`Hallvard Stone-Tally`**, uma bancada de reparo gratuito e o **`Book of the Halls`**:
  1. Colete itens de sala (**`Armory`**, **`Treasury`**, **`Forge`**, **`Ore Hall`**, **`Burial Hall`**, **`Cartographer's Hall`**, **`Gemcutter's Hall`**, salas únicas como **`Blighted Hall`**, **`Mariner's Tomb`**, **`Hall of Three Monoliths`**, **`Runecarver's Archive`** e **`Boss Rooms`**, incluindo **`Brenna's Hall`**, **`Geirrhafa's Hall`**, **`Hall of Zil and Thungr`** e **`Lord Reto's Hall`**).
  2. No tabuleiro `8×8` do **`Book of the Halls`**, conecte um caminho de salas da entrada (embaixo) até uma **`Boss Room`** na casa do topo (mínimo 4 salas no caminho; salas laterais dão mais loot).
  3. Clique em **Pack Map** -> use **Runes** (`Rune of Spark`, `Rune of Weaving`, `Great Rune of the Jarl`, `Great Rune of Ascent`, `Rune of Change`) no mapa para encantá-lo com modificadores de perigo/recompensa -> clique em **Launch**!
  4. Vencer o Boss da casa do topo desperta o **`Ascension Altar`** (`+2 Ascendancy Points` por Tier: Tier I Black Forest/Swamp nv. 19, Tier II Mountain/Plains nv. 77, Tier III Mistlands nv. 130, Tier IV Ashlands nv. 181).

### 9.5 `Sealed Ships`, `Forgotten Treasure Maps`, Merchants e `Altar of Power`
* **`Sealed Ship`:** Navios vikings encalhados (`80 m` no mapa). Desperte os mortos e vença as ondas para abrir recompensas temáticas (*Warrior, Guard, Jarl, Smith, Runecarver, Seafarer*).
* **`Forgotten Treasure Map`:** Dê **Right-Click** nele para **colar o mapa rasgado sobre o seu World Map (`M`)**! Arraste e redimensione sobre o relevo explorado: a menos de `250 m` do baú a cruz vermelha começa a pulsar/apitar, e a `12 m` ela marca o tesouro automaticamente! Cave `0,6 m` com Pickaxe (`Wishbone` apita a `40 m`) para ganhar **12x o loot médio de um Boss**!
* **Merchants do Mod:**
  * **Haldor — aba `Finds`:** Renova a cada 3 dias com 6–8 itens Magic/Rare prontos e **5% de chance de Unique**!
  * **`Ragn Bone-Lot`:** Banca de apostas por moedas pelo mundo (`50%` Common, `35%` Magic, `14,5%` Rare, **`0,5%` Unique**).
  * **`Sigrid Far-Road`:** Visita a sua base ativa a cada ~5+ dias vendendo gear, Runes, metais (Copper até Flametal) e Treasure Maps por `Coins`.
  * **`Keeper of Forgotten Sagas`:** Encontro raro longe de bases que oferece **6 Uniques** e te dá **1 Unique de graça**!
* **`Altar of Power`:** Revelado ao matar o Boss do bioma. Aceita troféus para subir permanentemente o Monster Power/Loot (+10% por oferenda, até 5x) ou uma **Lord's Brand** para ascender o bioma inteiro.

---

## 10. Catálogo Completo de Unique Gear e Unique Jewels (Onde Dropar)

> [!TIP]
> O mod aplica um **3x boost oculto** (`loot.first-unique-boost = 3`) na chance de cada tabela de Unique até o primeiro drop daquela tabela acontecer no seu servidor!

### 10.1 Unique Gear com Fonte Específica (Bosses, Dungeon Chests, Monoliths, Blight e Looking-Glass)
| Unique Item Name (EN) | Slot / Base (Min Lvl) | Onde Dropar Exatamente | Mecânica Exclusiva |
| :--- | :--- | :--- | :--- |
| **`Ring of the First Swarm`** | Ring (`Lvl 1`) | **Matar Greylings / Greydwarfs com Stars** (60★ acumuladas garante o 1º; depois 0,5%/kill) | Concede a skill *Lesser Blood Swarm* (mosquitos que reservam Stamina), minion speed e poison resist. |
| **`Knuckles of the Thunderer`** | Fists (`Lvl 1`) | **Boss `Eikthyr`** (`4%`) | Dodge roll carrega o próximo ataque com Lightning damage e Shock; reduz custo de dodge. |
| **`Gravedigger's Needle`** | Knife (`Lvl 43`) | **Baús de `Sunken Crypts`** (`4%`) e **Boss `Brenna`** nos Halls (`8%`) | Crit chance contra alvos sangrando e críticos consomem Bleeding. |
| **`Millstones of the Thornwall`** | Tower Shield (`Lvl 43`) | **Boss `Bonemass`** (`4%`, peso 10) | Ganha Thorns por block recente e seus Thorns puxam os inimigos na sua direção! |
| **`Thorn Within the Band`** | Ring (`Lvl 43`) | **Boss `Bonemass`** (`4%`, peso 5) | Thorns acumulam **Armour Break** e causam mais dano contra armadura quebrada. |
| **`Moment Between Runes`** | Buckler (`Lvl 77`) | **Baús de `Frost Caves` (Mountains)** (`4%`) | Um Parry inicia imediatamente a recarga do `Rune Shield` e protege durante a recuperação. |
| **`Bell Beneath the Mountain`** | Sceptre (`Lvl 77`) | **Boss `Moder`** (`4%`, peso 10) | Concede a skill **`Mountain Bell`**: invoca um sino no chão que replica em onda AoE todo ataque seu ou de aliados que bater nele! |
| **`Tracks Above the Snow`** | Legs (`Lvl 77`) | **Boss `Moder`** (`4%`) e **Boss `Geirrhafa`** nos Halls (`6%`) | Projectile speed no ar, altura/custo de salto e ganha `Rune Shield` ao pousar de voo longo. |
| **`Grain Beneath the Ice`** | Ring (`Lvl 77`) | **Boss `Moder`** (`4%`, peso 5) | Matar inimigos congelados recupera Eitr, e **o Eitr excedente vira `Rune Shield`**! |
| **`Circlet of Frozen Embers`** | Ring (`Lvl 77`) | **Boss `Geirrhafa`** nos Halls (`6%`) | Fire contra frozen, Frost contra burning, congela alvos em chamas e **executa congelados com Fire**! |
| **`Forge Beneath the Ribs`** | Chest (`Lvl 97`) | **Boss `Yagluth`** (`4%`, peso 10) | Recupera como vida parte do Fire damage recebido e regenera vida enquanto você queima. |
| **`Ember Under the Tongue`** | Ring (`Lvl 97`) | **Boss `Yagluth`** (`4%`, peso 10) | Converte Poison damage recebido em Fire, reduz duração de burn em você e aumenta ignite buildup. |
| **`Censer of the Forgotten Name`** | Sceptre (`Lvl 97`) | **`Blight Mist` / Corrupted** (pool `corrupted`) | Faz o **Spirit Leech recuperar `Rune Shield`**, dá Spirit Leech e Leech rate. |
| **`Crown of the Last Shepherd`** | Helmet (`Lvl 130`) | **`Rune Monoliths`** (pool `monolith`) | Permite criar **Link com seus próprios Minions**, escalando links pelo seu `Limit`! |
| **`Staff of the Lower Sky`** | Staff (`Lvl 130`) | **`Rune Monoliths`** (pool `monolith`) | Mais Lightning por próprio Shock, mantém Lightning resist mesmo `Wet` e shock buildup contra `Wet`. |
| **`Salt of the Shared Wound`** | Ring (`Lvl 130`) | **`Rune Monoliths`** e **Bosses `Zil and Thungr`** (`5%`) | Link range, recoup de dano absorvido via Link e regen compartilhada. |
| **`Covenant of the Unbroken`** | Chest (`Lvl 130`) | **Boss `Rungard`** (`4%`) | Ganha **`Rune Shield` por Durability do peitoral** (absorver dano no shield desgasta o peitoral). |
| **`Door Without a Threshold`** | Shield (`Lvl 130`) | **Boss `Morgrim`** (`4%`) | Bloquear gasta `Rune Shield` e converte o shield gasto em hit de Spirit Damage! |
| **`Hood of Two Sentences`** | Helmet (`Lvl 130`) | **`Blight Mist` / Corrupted** (pool `corrupted`) | **+Curse Limit**, curse duration e ailment buildup contra amaldiçoados. |
| **`Unread Verdict`** | Ring (`Lvl 130`) | **`Blight Mist` / Corrupted** (pool `corrupted`) | Transfere Curses ao morrer mantendo-as ativas. |
| **`Four Voices of the Forge`** | Crossbow (`Lvl 130`) | **Baús de `Dvergr` (Mistlands)** (`4%`, peso 3) | Mais dano por tipo de bolt usado, **instant reload ao trocar de munição** e economia de munição! |
| **`Cord of Belated Thunder`** | Belt (`Lvl 130`) | **Baús de `Dvergr` (Mistlands)** (`4%`, peso 3) | Especializado em Mines e Bombs (mais área, dano e buildup em cadeia de minas). |
| **`Memorial Knot`** | Ring (`Lvl 130`) | **Boss `The Queen`** (`4%`) | Restaura recursos quando seus Minions morrem. |
| **`The Last Rank`** | Spear (`Lvl 181`) | **Baús de `Charred Fortress` (Ashlands)** (`4%`) e **`Lord Reto`** (`4%`) | Echo strikes de lança perfuram em linha e escalam dano progressivamente + alto stagger. |
| **`Hammer of the Patient Master`** | Tool (`Lvl 181`) | **Baús de `Charred Fortress` (Ashlands)** (`4%`) | Único de `Ballistas`: full reload, regen em repouso, bolt save e ailment buildup. |
| **`Oath of Embers`** | Sword (`Lvl 181`) | **Boss `Lord Reto`** nos Halls (`4%`) | Ganha grande parcela do Physical damage como Extra Fire Damage. |
| **`Measure of the Nameless`** | Trinket (`Lvl 77+`) | **Bosses dentro de `Looking-Glass`** (`7%` em `mirror-uniques`) | Armas escalam pelo seu **maior Attribute** e ganha extra Physical ao ativar Trinket! |
| **`Edge of the Unassailable`** | Sword (`Lvl 97+`) | **Bosses dentro de `Looking-Glass`** (`7%` em `mirror-uniques`) | Escala **Attack Damage por Armour** e alta attack speed (sem crits). |
| **`Bulwark of the Last Breath`** | Shield (`Lvl 97+`) | **Bosses dentro de `Looking-Glass`** (`7%` em `mirror-uniques`) | Converte Health em `Rune Shield` gigante (trava recharge em combate, recarrega rápido fora de combate). |
| **`Shroud of the Half-Living`** | Chest (`Lvl 97+`) | **Bosses dentro de `Looking-Glass`** (`7%` em `mirror-uniques`) | Redefine seu limiar de Low Life para "Half-Living" com regeneração massiva. |
| **`Right of the Only One`** | Ring (`Lvl 43+`) | **Bosses dentro de `Looking-Glass`** (`7%`, peso raro 1) | **+Level to ALL Skill Gems**, Physical resist e All Resistances (exige ser seu único Unique Ring). |
| **`Wraps of the Erased`** | Legs (`Lvl 130+`) | **Bosses dentro de `Looking-Glass`** (`7%` em `mirror-uniques`) | Ganha `Haste` em nearby kill, `Rune Shield` ao ganhar `Haste`, menos DoT recebido e dá `Haste + Furor` aos Minions! |

### 10.2 Unique Gear de Drop Global (World Drops, `Ragn Bone-Lot`, Haldor `Finds` e `Treasure Maps`)
* **Lvl 19+ (Black Forest+):** **`Song of the Reed`** (Bow rápido de Poison cujas flechas perfuram alvos envenenados) · **`Cloth Without a Table`** (Cape de Meads: elemental resist por mead ativo e stamina ao acabar).
* **Lvl 25+ (Ultra-raro):** **`Hel's Tribute`** (Belt estilo *Headhunter* que absorve poderes de inimigos abatidos!).
* **Lvl 43+ (Swamp+):** **`Fletcher's Testament`** (Bow que multiplica os bônus da sua `Quiver`) · **`Hide of the Second Wind`** (Chest que cura vida ao evadir) · **`Hearth in the Pocket`** (Ring de Comfort portátil + regen de HP/Stamina/Eitr por Comfort) · **`Tear of the Reverse Rain`** (Ring que **inverte o efeito de `Wet`** em bônus positivo!).
* **Lvl 77+ (Mountains+):** **`Blood Debt`** (Axe de Bleed/Rage/Armour Break que cura ao quebrar armadura) · **`Breach Stride`** (Legs de ataque grátis e speed após stagger) · **`Knot of the Last Pulse`** (Belt de Low Life + cura ao ativar Trinkets) · **`Quiver of Two Hunts`** (`Quiver` única que premia alternar ou repetir munições; também cai de **`Zil and Thungr`** 5%).
* **Lvl 80–97+ (Plains+):** **`Kvasir's Blood`** (`Lvl 80+`, Belt ultra-raro estilo *Mageblood*: `+1 a +3` slots de mead automático + `30–50%` All Resistances!) · **`Victor's Right`** (Sword de crítico/consumo de Armour Break) · **`Brow of the Long Grudge`** (Helmet que gera Rage ao ser atingido e dá Armour por Rage).
* **Lvl 130+ (Mistlands+):** **`Silence of the Source`** (Chest mágico: Eitr reservado vira `Rune Shield` + aura area) · **`Underside of the Storm`** (Cape que acelera recharge de `Rune Shield` e regen de Eitr enquanto `Wet`).

### 10.3 Unique Jewels da Passive Tree (Onde Dropar e Efeitos)
* **Boss Drops:**
  * **`Eikthyr` (`7%`):** **`Trail of the First Antler`** — ganha atributos/defesas escalando pelo comprimento da sua estrada na árvore!
  * **`The Elder` (`7%`):** **`Amber of the First Root`** — adiciona bônus extras a todos os small nodes e notables dentro do raio.
  * **`Bonemass` (`7%`):** **`Choir of the Unburied`** — fortalece small nodes em troca dos notables no raio.
  * **`Moder` (`4%`):** **`Heart of the Mountain Mother`** — permite começar caminhos a partir de **outro ponto inicial** da árvore!
  * **`Yagluth` (`10%`):** **`Dead Crown Shard: Flesh`** / **`Breath`** / **`Spirit`** / **`Veil`** — 4 joias que escalam Max Health, Stamina, Eitr e Rune Shield juntas quanto mais fragmentos estiverem equipados.
  * **`The Queen` (`4%`):** **`Whisper of Niflheim`** — permite alocar passivas ao redor de uma Keystone **sem precisar conectá-las**!
  * **`Fader` (`4%`):** **`Circlet of Emerald Flame`** — cria um anel para alocar passivas desconectadas em troca de resistências.
  * **`Mist Mother` (`10%`):** **`Tear of the Mist Mother`** — até `+100%` de efeito em todas as suas Corrupted Magic Jewels!
  * **`Rungard` (`7%`) / `Morgrim` (`7%`):** **`Heart of the Elder Runes`** (+25% a +100% efeito de small ou notable nodes no raio) / **`Heart of the Fallen Runes`** (converte nós no raio em um tema).
* **Eventos e Global Drops:**
  * **`Rune Monoliths` (`5%`):** **`Eye Between Worlds`** — salta através de uma fenda na árvore.
  * **Corrupted Kills (`0,2%`):** **`Womb of Corruption`** — aloca uma **Keystone** de graça + 10–20% bônus!
  * **Mistlands (`biome:Mistlands`):** **`Three Faces of Delusion`** — aloca **3 Notables distintas** da árvore sem caminho até elas!
  * **`The Reflection` / `Looking-Glass`:** **`Name in Silence`** & **`Answer from Mist`** (`50%` no Reflection; dão 1 Notable de Ascendancy!), **`Renunciation of Strength`** / **`Dexterity`** / **`Intellect`** (`5%` no Reflection nv. 43+), **`Vow of the Looking-Glass`** (`20%` ao fechar qualquer espelho) e **`Perfected Vow of the Looking-Glass`** (`3%` nv. 300+).
  * **Global Drops:** **`Barrow Volley`** (`Lvl 43+`, transforma Skeletons invocados em **Skeleton Archers** com `Barrow Bow`!), **`Seidr of the Silent`** (`Lvl 77+`, transforma Skeletons invocados em **Skeleton Mages** com `Silent Seidr Staff`!), e no `Lvl 97+`: **`Hugin's Memory`**, **`Wandering Hearth`**, **`Flame Without a Burial`**, **`Winter's Debt`** (adia 30% do dano recebido por 3s), **`The Empty Throne`** (limite de 1 único Skeleton gigante com 2x vida e 2x dano) e **`Oath of Iron`**.
