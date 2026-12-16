# Enciclopédia Interna Completa do Mod (`526` Tópicos Oficiais `@wiki.*`)

> Todos os artigos da enciclopédia embutida no cliente do `PathOfValheiman v7.5.7`, com os títulos originais em **INGLÊS** ao lado da explicação em português.

### Absorption (*Absorção*) — `absorption`
Com Reunir os elementos e um cajado na mão, ficar sobre o seu próprio solo - de feitiços ou de qualquer outra fonte - o absorve: a área encolhe visivelmente e seu poder passa para a infusão. A velocidade de absorção faz a área encolher mais rápido. A absorção para enquanto o estoque de infusão está cheio, e o solo que apenas expira não concede nada.

### Shot accuracy (*Precisão do tiro*) — `accuracy`
Reduz a dispersão aleatória ao redor da mira, incluindo projéteis adicionais, em no máximo 70%: precisão acima de 70% não acrescenta nada. Não mira nos inimigos nem altera o dano, a velocidade ou a queda de um projétil.

### Line forms (*Formas de Linha*) — `affix-forms`
Bônus fixos somam à base. Aumentos e reduções se somam; multiplicadores finais são separados e se multiplicam entre si.

### Aftershock (*Réplica sísmica*) — `aftershock`
Uma segunda erupção no ponto de um golpe no chão um instante depois, com o dano e os modificadores do próprio golpe. É sorteada uma vez por golpe, não por inimigo atingido, e nunca gera outra réplica. As outras fontes - Eco da brecha e a chance de réplica com ataques carregados - irrompem no inimigo atingido; um ataque que gerou sua réplica por uma fonte não gera nenhuma pelas outras.

### Ailment (*Enfermidade*) — `ailment`
Efeito aplicado pelo dano correspondente. A queimadura e o choque rolam contra as camadas dos golpes recentes, o sangramento e o envenenamento têm chance por golpe, o resfriamento enche uma barra; o empalamento usa cargas, e a quebra de armadura e o desequilíbrio têm regras próprias. A imunidade a uma enfermidade a anula por completo: sem acúmulo, e ela nunca se aplica.

### Ailments and resistances (*Enfermidades e resistências*) — `ailment-clusters`
É necessário causar o tipo de dano adequado para acumular uma afecção. A acumulação facilita a aplicação, o dano de afecção aumenta o dano ao longo do tempo e a duração determina quanto tempo o efeito persiste. As resistências protegem contra o dano recebido.

### Ailment damage (*Dano de enfermidades*) — `ailment-damage`
Aumenta o dano ao longo do tempo de sangramento, queimadura e envenenamento, separadamente do dano do golpe que os causou. Também deixa mais forte cada acúmulo de empalamento e mantém forte por mais tempo a lentidão do resfriamento. Os antigos bônus de dano de choque agora atuam como efeito de choque.

### Ailment gauge (*Barra de condição*) — `ailment-gauge`
O resfriamento enche a barra de enfermidade do alvo, tal como o sangramento e o veneno dos efeitos de solo; atingir o limiar da barra aplica a enfermidade. Novos golpes sustentam um resfriamento, enquanto uma pausa esvazia sua barra e encerra a enfermidade quando vazia; o sangramento e o veneno do solo duram seu próprio tempo. A quebra de armadura se acumula da mesma forma, mas atua desde o primeiro golpe, em proporção ao acumulado.

### Airborne strike (*Golpe no ar*) — `airborne`
Condição cumprida fora do chão. Bônus exigem efeito que os conceda explicitamente.

### Link (*Vínculo*) — `ally-link`
Um vínculo liga um jogador a um aliado: outro jogador que não é adversário em PvP, ou o próprio companheiro do jogador com Vínculo de companheiro. O raio de um cajado de vínculo o cria enquanto o ataque é mantido, e ele dura enquanto o raio toca o aliado; Fio da memória o mantém alguns segundos após o contato, Círculo compartilhado vincula sozinho os aliados próximos com força reduzida. Um vínculo, por si só, não transmite nada: os bônus de vínculo decidem o que passa por ele, como parte do dano recebido pelo aliado indo para o jogador que o vinculou.

### Armour-Piercing Rounds (*Munição Perfurante*) — `ap-rounds`
Gema de ataque para bestas: uma recarga carrega mais {gem.tech-ap-rounds.bolts} virotes carregados, disparados {gem.tech-ap-rounds.pace} mais rápido; cada virote atravessa todos os inimigos na sua linha e acumula quebra de armadura no valor de {gem.tech-ap-rounds.break} do seu dano perfurante, na mesma quebra que todos os jogadores veem. Cada virote disparado custa {gem.tech-ap-rounds.stamina} de vigor.

### Area of effect (*Área de efeito*) — `area`
Aumenta o tamanho ou o alcance de ataques e efeitos compatíveis. Não aumenta o dano deles; o dano de área é separado. A área de um jogador, como a das criaturas domesticadas e dos lacaios, nunca atravessa paredes: uma explosão, um golpe no chão, uma rajada ou uma corrente só atinge quem não tem nada sólido entre si e o centro dela. Só contam como paredes as construções, a rocha e o chão; móveis, baús, barris, caixotes e outros objetos pequenos não contam. As áreas dos inimigos não são detidas por paredes. A área de uma habilidade atinge qualquer corpo que toque o círculo dela, do chão até acima da cabeça, então as criaturas pequenas aos seus pés e as altas ou que pairam também são atingidas; o golpe de varredura de uma habilidade também atinge os inimigos aos seus pés e na altura da cabeça.

### Area damage (*Dano em área*) — `area-damage`
Aumenta o dano das explosões criadas pelo jogador e das habilidades que atingem uma área diretamente, como os raios do Castigo. Não aumenta o tamanho delas; isso é controlado pela área de efeito.

### Armour (*Armadura*) — `armor`
Reduz o dano que sobra depois da resistência, do bloqueio e das resistências, antes do escudo rúnico. Vem da armadura vestida e do escudo na mão; a armadura própria de um escudo é 25% do seu poder de bloqueio base. Uma propriedade da armadura própria do item («armadura do item») só aumenta o número desse item, antes dos aumentos do personagem. Absorve uma fração maior dos golpes pequenos; a penetração de armadura ignora parte dessa proteção. As criaturas também usam armadura, só contra dano físico: nenhuma nos Prados, e cresce com o nível até 20% do dano da arma de referência da terra do seu nível nas Montanhas e além. Com a opção de interface «Números de armadura dos inimigos» ligada (vem desligada por padrão), a armadura de uma criatura é o número amarelo à direita da sua barra de vida. O contra-ataque de um encantamento de aparar ignora parte da armadura do alvo aparado.

### Armour effectiveness (*Eficácia da armadura*) — `armour-effectiveness`
A eficácia da armadura aumenta o valor usado para mitigar impactos sem alterar a armadura exibida. Não aumenta o dano nem outros bônus baseados na armadura.

### Armour penetration (*Penetração de armadura*) — `armour-penetration`
Ignora parte da armadura no golpe. Não remove armadura do alvo; quebra de armadura é separada.

### Arrows and bolts (*Flechas e virotes*) — `arrows`
A conservação de munição pode evitar o consumo; a recuperação pode deixar a munição disparada onde ela cai. O alcance dos projéteis reduz a queda e prolonga a distância percorrida; aumentos acima de 100% não acrescentam mais nada.

### Ascension (*Ascensão*) — `ascension`
Cada Marca de Senhor pertence a um chefe. Usada numa peça de equipamento, ascende o item ao bioma que vem depois do bioma desse chefe; oferecida num Altar do poder, ascende todo o bioma do altar ao bioma desse chefe.

### Attributes (*Atributos*) — `attributes`
{attr.might.if}A Força melhora a regeneração de vida e o peso carregável. {attr.end}{attr.finesse.if}A Destreza melhora a regeneração de vigor e o índice de evasão. {attr.end}{attr.spirit.if}O Intelecto melhora a regeneração de eitr e o escudo rúnico. {attr.end}Atributos da arma também aumentam o dano pelo multiplicador de habilidade.

### Augury (*Augúrio*) — `augury`
{attr.augury} Augúrio também contribui para o multiplicador de habilidade das armas que governa.

### Aura — `aura`
Uma aura atua sobre quem a porta e sobre os aliados no seu raio: jogadores que não são adversários em PvP e, nas auras de berloques, na Lareira Acolhedora e no Círculo de Dádivas, também pets, companheiros e lacaios. Cada pulso renova o efeito e nunca o acumula. As auras do tabuleiro de habilidades funcionam enquanto a gema delas funciona e reservam eitr; as auras de berloques são ativadas pela adrenalina por tempo limitado.

### Axes (*Machados*) — `axe`
Serve de arma e ferramenta de corte. Bônus contra árvores afetam corte, não golpes contra criaturas.

### Axe swing speed (*De velocidade de ataque com machado por 2 s após atingir uma árvore*) — `axe-work-speed`
Acelera golpes de machado ao cortar. O ritmo de trabalho persiste brevemente após atingir uma árvore; as demais condições do bônus também são necessárias.

### Azurite (*Azurita*) — `azurite`
Pedra do entalhador de runas. Os veios de azurita são trabalhados com cinzéis, não com picaretas: os veios comuns dão azurita, os corrompidos azurita corrompida e os divinos azurita divina. O Forno de azurita mói cada uma em seu próprio pó, que a Mesa do entalhador de runas transforma em runas. Um cinzel rúnico pode ter propriedades próprias: mais dano aos veios, golpes mais rápidos e baratos, azurita extra e, a cada golpe, uma chance de tornar divino um veio comum - ou corrompido, com um cinzel de ferro ou melhor.

### Backstab (*Facada nas costas*) — `backstab`
Dano adicional contra inimigo que ainda não notou o atacante, independentemente da direção. Armas não têm bônus próprio de golpe nas costas: ele vem só de bônus de dano de ataque furtivo.

### Ballista (*Balista*) — `ballista`
Um constructo de besta, montado com o martelo de cerco por qualquer personagem. É uma habilidade, não uma construção: não custa nada e pode ficar em qualquer lugar, limitada apenas pelo limite de balistas; uma nova acima do limite desmonta a mais antiga do seu construtor. Os jogadores a atravessam, como aos lacaios. Ela copia uma besta aleatória da barra rápida do seu construtor e dispara os virotes ativos do construtor a partir do inventário. Ao ser montada, registra o dano próprio da besta, os próprios bônus de balista por inteiro e uma parcela dos bônus de besta, projétil, recarga e cadência de tiro do seu construtor; trocar de equipamento depois não a altera. O martelo de cerco concede a gema de habilidade Siege Ballista: com o martelo na mão, os suportes ao lado dessa gema no tabuleiro de habilidades contam como bônus próprios de cada balista montada nesse momento. Sua durabilidade é a da besta e se esgota sozinha durante o tempo de vida, 12 segundos na base; cada disparo a desgasta um pouco mais, em zero ela cai, e o martelo a repara. Ela só dispara enquanto seu construtor está por perto. Se não houver nenhuma criatura à vista, atira em pássaros selvagens.

### Barrage (*Saraivada*) — `barrage`
Gema de ataque para arcos: o disparo tensionado solta {gem.tech-barrage.arrows} flechas uma após a outra ao longo da mira, com {gem.tech-barrage.interval} s de intervalo. A primeira é a flecha real; as outras são etéreas e não gastam munição. Projéteis adicionais entram na linha em vez de se abrirem em leque. O nível da gema é mais dano para a linha inteira.

### Biome level (*Nível de bioma*) — `biome-level`
Experiência do bioma diminui quando o personagem supera seu nível. Depende do bioma, não do inimigo; recompensas diretas de pontos não mudam.

### Black Forest (*Floresta Negra*) — `blackforest`
Bioma de Floresta Negra. Seu nível de bioma regula experiência local.

### Blade Dash (*Investida de lâmina*) — `blade-dash`
Gema de ataque para facas: uma investida de 6 m na direção da mira em 25% s, através dos inimigos - cada inimigo no caminho é atingido uma vez pelo golpe da faca com a parte de dano da habilidade. As linhas de alcance sobre a habilidade alongam a investida; uma parede a para.

### Blast resistance (*Resistência a explosões*) — `blast-resist`
Reduz o dano de explosão antes de aplicar as resistências por tipo de dano. Tem seu próprio limite de resistência de {resist.cap}, que as linhas de resistência máxima não aumentam.

### Bleeding (*Sangramento*) — `bleed`
O dano cortante pode causar sangramento por chance (0 de base). O sangramento causa por segundo 20% do dano cortante do golpe que o causou durante 4 s, ao longo do tempo e através da armadura. Cada jogador mantém seu próprio sangramento mais forte em um alvo; um igual ou mais forte o renova.

### Block (*Bloqueio*) — `block`
Poder de bloqueio absorve parte ou todo o golpe; o resto passa. Gasto de vigor depende da força do golpe.

### Knockback power (*Poder de repulsão*) — `block-force`
Força com que bloqueio empurra o atacante. É separada do poder de bloqueio que absorve dano.

### Blunt damage (*Dano de contusão*) — `blunt`
Dano físico que acumula quebra de armadura. Desequilíbrio usa o poder de desequilíbrio separado do golpe.

### Bomb bounce (*Ricochete de bomba*) — `bomb-bounce`
Bomba explode a cada contato com chão. Cada rebote reduz dano de explosões seguintes.

### Bomb drop (*Queda de bombas*) — `bomb-drop`
Solta automaticamente as bombas carregadas em intervalos enquanto você está no ar. Projéteis adicionais aumentam as bombas por soltura, e a velocidade de recuperação das recargas encurta o intervalo.

### Second blast (*Segunda explosão*) — `bomb-echo`
Chance de uma bomba explodir de novo no mesmo lugar após um breve atraso. O eco não se repete nem adiciona golpe ao Combo.

### Mine (*Mina*) — `bomb-mine`
Faz com que uma bomba arremessada, ao cair, se fixe como mina e espere por um inimigo em vez de explodir; uma bomba que atinge uma criatura diretamente ainda explode na hora. Um jogador mantém no máximo 8 minas: uma nova acima do limite faz a mais antiga se apagar sem explodir. A mina expira após um tempo e não danifica o dono, a menos que Fusível de retorno tenha sido escolhido.

### Returning fuse (*Fusível de retorno*) — `bomb-return`
Após explodir, a bomba volta ao arremessador e explode novamente. Ambas podem atingir o dono; a bomba não retorna ao inventário.

### Bonebreaker (*Quebra-ossos*) — `bonebreaker`
Gema de ataque para maças: os golpes da maça acumulam mais atordoamento, e um golpe em um inimigo atordoado o despedaça: tudo a {gem.tech-bonebreaker.radius} m dele sofre {gem.tech-bonebreaker.burst} do dano da arma, o portador incluído por {gem.tech-bonebreaker.self} dessa explosão. Essa parte é um golpe que o portador sofre: ativa seus efeitos ao ser atingido, fúria incluída, e seu escudo rúnico a absorve.

### Extra-item cascade (*Cascata de itens extras*) — `bonusloot`
Uma rolagem de item extra pode se repetir depois de um sucesso, e cada chance repetida fica mais fraca. Os extras inteiros garantidos são entregues primeiro; a chance fracionária restante inicia a cascata.

### Boss (*Chefe*) — `boss`
Chefe invocado do bioma. Derrotá-lo pode abrir progressão; pendurar troféu nas Pedras de Sacrifício libera seu poder de Renegado.

### Boss Enchantments (*Encantamentos de chefe*) — `boss-enchantments`
Um Pergaminho da vontade antiga abre os encantamentos de um chefe na bigorna rúnica, um para cada tipo de item: arma, armadura de torso, elmo, pernas, capa, joias e aljava. O pergaminho carrega o estágio do chefe abatido, como uma essência: um pergaminho Esmaecido abre o primeiro tier, um Fumegante até o segundo, um Furioso até o terceiro, um Imortal até o quarto. Um encantamento de chefe nunca supera uma essência do mesmo estágio: ele é a escolha certa, a essência é a aposta para cima. Um chefe de estágio mais alto deixa seu pergaminho de novo para quem leu um inferior. Uma propriedade de chefe num item bloqueia as essências, e seus números seguem o tipo de item como os de qualquer propriedade. Um encantamento que já está num item mantém os números com que foi aplicado; números novos vêm apenas com um novo encantamento.

### Bows (*Arcos*) — `bow`
Dispara flechas após tensionar. Tensão fortalece tiro até o máximo; manter consome vigor.

### Bow draw (*Puxada do arco*) — `bow-draw`
Tempo para tensionar completamente o arco. Mais velocidade reduz a espera sem fortalecer um tiro totalmente tensionado.

### Brands (*Marcas*) — `brands`
Uma marca é um feitiço lançado em um inimigo ou em um ponto. Ela marca o inimigo mirado, ou o mais próximo do ponto mirado; sem inimigos por perto fica no chão como uma runa e marca o primeiro que se aproximar. Enquanto se mantém, ativa a cada poucos segundos durante sua duração. Quando o inimigo morre, ela o solta e marca o mais próximo, ou espera no chão. Só algumas marcas do mesmo tipo podem estar ativas ao mesmo tempo, e um inimigo carrega uma de cada tipo. Ragnarok Brand faz cair uma pedra ardente sobre o inimigo a cada ativação. Rot Brand ganha uma carga a cada ativação e apodrece o inimigo com veneno por carga; quando o inimigo morre ela salta para o próximo, mantendo parte das cargas. Ambas são lançadas de qualquer cajado.

### Mead potency (*Potência do hidromel*) — `brew`
Potência fortalece hidromel e duração controla seu tempo de efeito. Bônus ficam na garrafa após transferência; poder de poção é separado.

### Build-up (*Acúmulo*) — `build-up`
Facilita a aplicação de enfermidade pelo dano correspondente. Na queimadura e no choque aumenta a camada que cada golpe deixa; no sangramento e no envenenamento aumenta a chance, e a forma fixa é uma chance fixa. O resfriamento e a quebra de armadura continuam a encher uma barra; o empalamento usa chance de aplicação.

### Burning (*Queimadura*) — `burn`
Cada acerto de fogo deixa no alvo uma camada de inflamabilidade por 8 s, maior quanto mais do limiar de enfermidade do alvo tiver causado; as camadas somam até 100%, e cada acerto incendeia com chance igual a elas. A queimadura causa por segundo 25% do dano de fogo do acerto que a acendeu durante 4 s, ao longo do tempo; cada jogador mantém sua própria queimadura mais forte em um alvo. O alcatrão torna o alvo mais inflamável, Molhado menos e encurta a queimadura; o resfriamento interrompe o dano dela enquanto dura, e o tempo dela continua correndo. A Chama Pálida converte o dano de ignição em espírito. Os aumentos de dano de fogo e espírito se somam na parte convertida.

### Burning Ground (*Solo em chamas*) — `burning-ground`
Causa dano de fogo ao longo do tempo e acumula queimadura pelo seu próprio canal de enfermidade. Feitiços o criam ao atingir o terreno se você tiver a fonte correspondente. Solo idêntico sobreposto não se acumula.

### Out of combat (*Fora de combate*) — `calm`
Condição alcançada após tempo sem dar ou receber golpes. Outro golpe reinicia espera.

### Capacity (*Capacidade*) — `capacity`
Aumenta tamanho máximo de pilhas do grupo indicado neste inventário. Não muda pilhas dos outros nem adiciona posições.

### Cart (*Carrinho*) — `cart`
Um contêiner de carga com rodas puxado por um personagem. Bônus de tração de carroça reduzem a massa efetiva dela, em no máximo 60%, enquanto o personagem está atrelado.

### Chain (*Encadeamento*) — `chain`
Após acertar, um projétil ou uma habilidade de ligação (um feixe, uma lança, um relâmpago que salta) busca um inimigo próximo ainda não atingido. Cada cadeia permite outro salto com dano reduzido.

### Last blow of a chain (*Último golpe de uma cadeia*) — `chain-finisher`
O último golpe da cadeia de ataque de uma arma (a terceira estocada de uma faca, o terceiro golpe de uma espada). As linhas «com o último golpe de uma cadeia» alcançam só esse golpe; o dano de finalização próprio do jogo fica como está.

### Channeling (*Canalização*) — `channeling`
Uma ação mantida em vez de feita de uma vez: dura enquanto o botão é segurado e é paga a cada segundo. As linhas de canalização - custo de eitr, dano ao canalizar - só alteram essas ações. Cada volta ou pulso de um ataque canalizado é um novo ataque: o que conta por ataque - Eco da brecha, o combo, seu próximo ataque - conta a cada volta.

### Charged attack (*Ataque carregado*) — `charged-attack`
Uma carga fortalece o próximo ataque com arma liberado e é consumida mesmo se errar. As cargas não se acumulam nem expiram. Uma fonte de carga só pode carregar o ataque de novo após sua recarga: 2 s, para um acerto crítico 120% s, contados a partir da última carga bem-sucedida. Uma esquiva perfeita ignora a recarga e sempre carrega o ataque, se o rolamento do personagem carregar o ataque. Gastar uma carga não reinicia as recargas e tentativas malsucedidas não as prolongam. Todos os acertos e projéteis do ataque liberado compartilham sua carga. Lançamentos de feitiços não a consomem. A carga em si concede 25% de aumento de dano; os nós de ataques carregados acrescentam outros bônus.

### Unbound Charge (*Carga desenfreada*) — `charged-effects-double`
Um teste para o ataque carregado original. Em caso de sucesso, dobra os bônus numéricos e as quantidades de efeitos adicionais concedidos pela carga, incluindo projéteis adicionais, réplicas sísmicas e as cargas dos golpes fantasma. Não é um segundo uso do ataque. Permissões de comando, regras de alvo, custos e atrasos não dobram.

### Chest item quantity (*Quantidade de itens de baús*) — `chest-item-quantity`
Aumenta o saque de baús do mundo na primeira abertura ou após reposição. Não afeta recipientes construídos por jogadores; quantidades extras fracionárias são sorteadas.

### Chest loot rarity (*Raridade do saque de baús*) — `chest-item-rarity`
Pode substituir o saque de um baú do mundo por entradas menos comuns da tabela de saque desse bioma na primeira abertura ou depois de um reabastecimento. Na primeira abertura, também aumenta a raridade do equipamento encontrado no baú: mais itens mágicos, raros e únicos. É um efeito separado da quantidade de itens.

### Chilled Ground (*Solo gelado*) — `chilled-ground`
Causa dano de frio ao longo do tempo e acumula resfriamento. Todos os personagens no chão escorregam nele, incluindo seu criador e aliados. Escorregar altera a aderência e a frenagem, não a velocidade de movimento. Solo idêntico sobreposto não se acumula.

### Chopping series (*Série de corte*) — `chopping-series`
Sequência de golpes de machado em árvores seguindo ritmo. Pressionar ataque na janela continua; segurar não basta. Bônus crescem com golpes aceitos até o limite.

### Chopping series speed (*Velocidade de série de corte*) — `chopping-series-speed`
Acelera golpes de machado conforme a série cresce. Não altera janela temporal para continuar.

### Chopping series window (*Janela de série de corte*) — `chopping-series-window`
Tempo para pressionar ataque e continuar série. Ampliar facilita ritmo sem aumentar diretamente velocidade dos golpes.

### Cleave (*Rachadura*) — `cleave`
Uma varredura larga com um machado de uma mão, machados em par ou uma espada: a sequência de golpes própria da arma, com o arco alargado a 180° e alcançando 50% m mais longe, atingindo todo inimigo dentro dele; o golpe é executado a ×90% do ritmo, e os machados em par no seu próprio ritmo. Os talhos são acertos de área: as linhas de área sobre a habilidade ampliam o alcance.

### Clubs (*Porretes*) — `club`
Maças e martelos usam bônus de clava. Tocha só os recebe com maestria que a faz contar como clava.

### Cluster Charge (*Carga de Fragmentação*) — `cluster-charge`
Gema de ataque para bombas: a bomba lançada se parte onde toca o chão pela primeira vez - explode ela mesma e {gem.tech-cluster-charge.bomblets} bombinhas se espalham {gem.tech-cluster-charge.scatter} m ao redor, cada uma explodindo com a explosão da própria bomba por {gem.tech-cluster-charge.share} do dano da arma em {gem.tech-cluster-charge.area} do seu raio. Uma bomba que atinge uma criatura explode inteira; uma que vira mina ou fica grudada nunca se parte.

### Coal (*Carvão*) — `coal`
Combustível para fundições, feito no forno de carvão. Os bônus de peso de fundição o incluem.

### Cold (*Frio*) — `cold`
Estado ambiental que reduz recuperação de vida e vigor. Congelamento também causa dano à vida; calor e equipamento adequado protegem.

### Chain finisher (*Finalizador de sequência*) — `combo-finisher`
Último ataque da sequência de ataques de uma arma com pelo menos dois ataques. Não depende do Combo.

### Comfort (*Conforto*) — `comfort`
Móveis próximos e abrigo determinam conforto. Só conta o melhor item de cada grupo compatível; aumenta duração e cargas de descanso.

### Companion (*Companheiro*) — `companion`
Uma criatura domesticada que você nomeia com a Trompa do líder; ela é pet e companheiro ao mesmo tempo. Com a trompa na mão: o ataque a envia contra um inimigo ou um ponto, o segundo ataque alterna entre esperar e seguir, bloqueio + ataque a chama de volta, bloqueio + segundo ataque define uma patrulha. Nomear outra criatura libera a anterior.

### Companion states (*Estados dos companheiros*) — `companion-states`
O companheiro está alimentado enquanto seu temporizador estiver ativo. Proximidade ao dono usa o alcance dessa condição; os bônus vêm da árvore do dono.

### Conditional bonus (*Bônus condicional*) — `conditional-affix`
O bônus funciona só enquanto sua condição for cumprida. Na ficha, os bônus de cada condição são uma linha própria, apagada enquanto a condição não for cumprida; o dano da arma na ficha e na sua descrição conta uma condição (por exemplo, «no ar») enquanto for cumprida. Os bônus contra um tipo de alvo só contam no golpe.

### Consecutive hits (*Acertos consecutivos*) — `consecutive-hits`
Golpes consecutivos no mesmo inimigo ativam o bônus após a quantidade exigida. Trocar alvo ou sair da janela «Recentemente» reinicia a contagem; o golpe ativador ainda não recebe o bônus.

### Construct (*Constructo*) — `construct`
Um constructo é um objeto que um personagem monta ou cria e que age por conta própria: balistas, cristais de gelo, esporos, fragmentos de armadura, Sinos da Montanha, os espigões de pedra de Espigões de Rocha, os segmentos de terra de Muralha de Escudos e as armas vivas de um Steelskaldr. Sua durabilidade é sua vida, e ela se esgota sozinha durante o tempo de vida; espigões de pedra e segmentos de terra são obstáculos que os inimigos e seus projéteis também desgastam: a duração dos efeitos prolonga o tempo de vida e a redução do desgaste retarda a perda. Em zero, uma balista cai e os criados se desfazem. As armas vivas não se desgastam: a durabilidade delas é a de um item real. Um bônus para constructos alcança todo constructo que tenha a propriedade bonificada.

### Damage conversion (*Conversão de dano*) — `conversion`
Transforma parte de um tipo de dano em outro antes da aplicação dos bônus percentuais. O dano convertido usa as enfermidades e resistências do novo tipo e os aumentos tanto do novo tipo quanto do original, e não pode ser convertido novamente; parcelas de conversão excessivas são reduzidas proporcionalmente. A conversão do dano da arma altera a própria arma: sua descrição mostra o novo tipo, e esse dano é a base de cada golpe.

### Cooked Fuse (*Pavio Aceso*) — `cooked-fuse`
Gema de ataque para bombas: enquanto você segura, a bomba fica na mão com o pavio aceso (canalização) - cada {gem.tech-cooked-fuse.step} s mantida dá a ela {gem.tech-cooked-fuse.bonus} mais de dano, até {gem.tech-cooked-fuse.max} mais. A bomba lançada explode ao contato e nunca quica. Segurada por mais de {gem.tech-cooked-fuse.cap} s ela explode na mão: a explosão atinge tudo ao redor e o portador por {gem.tech-cooked-fuse.self} do seu dano - nunca um aliado. Essa parte é um golpe que o portador sofre: ativa seus efeitos ao ser atingido, fúria incluída, e seu escudo rúnico a absorve.

### Ability cooldown (*Recarga de habilidade*) — `cooldown`
O tempo de espera até uma habilidade poder ser ativada novamente: a base dividida por 1 mais todos os aumentos de velocidade de recuperação, então +100% corta pela metade e nada o leva a zero. É separado do carregamento do carregador de uma besta.

### Armour break (*Quebra de armadura*) — `corrosion`
Golpes contundentes reduzem a armadura progressivamente, incluindo para o golpe causador. A redução é compartilhada no alvo e desaparece após uma pausa sem golpes contundentes. As criaturas também têm armadura: com a armadura quebrada elas recebem mais dano físico.

### Corruption (*Corrupção*) — `corruption`
Uma ação que altera um item de forma imprevisível: pode torná-lo melhor ou pior, deixá-lo como estava ou despedaçá-lo. Um item corrompido não pode mais ser alterado por outras runas, na Bigorna rúnica nem por uma melhoria na estação; ainda pode ser reparado e receber sigilos nos encaixes que tem, e uma Marca de Senhor ainda o ascende.

### Aged Mead (*Hidromel envelhecido*) — `craft-aged-mead`
Hidromel guardado tempo suficiente em baú construído pelo personagem ganha potência. Melhoria permanece nas garrafas.

### Anchor (*Âncora*) — `craft-anchor`
Navios construídos com esta maestria recebem uma âncora acionável por qualquer pessoa no leme com {key.altplace} + {key.use}. Ancorar impede a deriva sem impedir o balanço e o giro do navio.

### Ancient Grain (*Fibra antiga*) — `craft-ancient-grain`
Madeira antiga, fina e Yggdrasil recebem testes extras independentes de rendimento.

### Any Beast (*Qualquer fera*) — `craft-any-beast`
Permite domesticar animais que o jogo não deixa domesticar: cervos, lebres e outros animais de pasto, necks e ursos. Eles ainda precisam de comida e das condições exigidas para a domesticação, e a domesticação só avança enquanto um personagem com esta maestria estiver a até 25 m.

### Any Saddle (*Qualquer sela*) — `craft-any-saddle`
Permite montar criaturas domesticadas normalmente sem suporte de sela. A criatura ainda precisa estar domesticada. Para montar, pressiona-se {key.crouch} + {key.use} sobre a criatura.

### Any Soil (*Qualquer solo*) — `craft-any-soil`
As plantas plantadas com esta maestria crescem fora dos seus biomas habituais; a permissão fica guardada em cada planta. Solo cultivado e espaço suficiente para crescer continuam necessários quando exigidos.

### Auto Doors (*Portas automáticas*) — `craft-auto-doors`
As portas construídas por um personagem que tem esta maestria se abrem quando alguém se aproxima e se fecham depois que a pessoa passa. As pontes levadiças ficam como estão: não são abertas nem fechadas.

### Auto Repair (*Reparo automático*) — `craft-auto-repair`
Interagir com uma estação de trabalho repara automaticamente todos os itens carregados que essa estação admite. Itens únicos, cujo reparo custa pó de azurita, nunca são reparados automaticamente.

### Bait (*Isca*) — `craft-bait`
Jogar alimento adequado atrai animais selvagens correspondentes próximos. Uma isca ativa até expirar ou ser comida; tamanho dos grupos atraídos é limitado.

### Balanced Blade (*Lâmina equilibrada*) — `craft-balanced-blade`
Fabricar ou aprimorar armas que usam materiais de ferreiro tem 25% de chance de adicionar um afixo de item que aumenta o dano delas. Cada maestria elegível rola de forma independente.

### Balanced Grip (*Empunhadura equilibrada*) — `craft-balanced-grip`
Fabricar ou aprimorar armas com materiais de Curtidor tem 25% de chance de adicionar um afixo de item que reduz o custo de vigor dos ataques. Cada maestria aplicável rola separadamente.

### Batch Cook (*Cozinha em lote*) — `craft-batch-cook`
Interagir com estação enche todas posições livres com comida crua compatível do inventário.

### Beast Bearer (*Portador de feras*) — `craft-beast-bearer`
Você pode carregar no colo um animal domado pequeno (até o tamanho de um lobo: javali, lobo, galinha, filhotes), também por portais: aperte {key.crouch} + {key.use} nele para pegar e de novo para soltar. Você não pode atacar enquanto carrega. Um animal que você também pode montar com o Any Saddle é pego segurando {key.use}: um toque simples monta nele.

### Beast Portal (*Portal das feras*) — `craft-beast-portal`
Os animais domados que te seguem passam com você por portais e entradas de masmorras: os que estão ao alcance do chamado da manada aparecem ao seu lado do outro lado. Seu companheiro no modo seguir vem de onde estiver, mesmo preso atrás da soleira de uma masmorra.

### Bed Watch (*Vigilância de cultivos*) — `craft-bed-watch`
Mostra tempo restante de crescimento ao mirar plantas próprias.

### Belt Lantern (*Lanterna de cinto*) — `craft-belt-lantern`
Permite equipar lanterna dvergr em posição de cinto separada. Ilumina sem ocupar mão.

### Grave Tether (*Laço com a cova*) — `craft-bound-gear`
Depois da morte, o equipamento vestido fica com o personagem, assim como as armas, escudos e ferramentas da fileira da barra rápida e as ferramentas nos espaços de ferramentas da janela de equipamento. Todo o resto - o resto da barra rápida, o equipamento no fundo da bolsa, materiais, minério, comida, poções, munição e uma mochila vestida com seu conteúdo - vai para o túmulo. O túmulo fica marcado no mapa, e a marca some quando ele é esvaziado.

### Breadcrumbs (*Migalhas de pão*) — `craft-breadcrumbs`
Registra corredores percorridos da masmorra no minimapa, incluindo os salões. As salas únicas e secretas dos salões são laranja; as secretas aparecem no mapa desde o início. O mapa de uma masmorra é esquecido 300 s depois de sair dela.

### Brewmaster's Eye (*Olho do cervejeiro*) — `craft-brewmaster-s-eye`
Mostra tempo restante de fermentação ao mirar fermentador.

### Broad Sowing (*Semeadura ampla*) — `craft-broad-sowing`
Com esta maestria, selecionar uma planta ativa o plantio em massa. Q/E alterna o centro e os quatro cantos, marcados por um feixe verde. A roda gira o canteiro e Shift+roda ajusta o espaçamento. Shift+Q/E aumenta linhas ou colunas, voltando a 1 depois de 15. Cada planta ainda exige materiais e terreno válido. A âncora selecionada se encaixa nos plantios próximos e nos pontos de encaixe das construções, alinhando as linhas com eles. A pré-visualização mostra só as plantas que suas sementes e seu vigor pagam, e um canteiro incompleto diz o que acabou. Um passo da roda gira o canteiro 7,5°: três passos fazem uma rotação de construção, e os canteiros ficam alinhados com as paredes.

### Careful Builder (*Construtor cuidadoso*) — `craft-careful-builder`
Seus ataques não causam dano às construções de jogadores, incluindo as suas. Ataques inimigos e objetos naturais não são afetados. Você ainda pode desmontar construções com o martelo. Carroças, navios e máquinas de cerco, que o martelo não consegue desmontar, ainda podem ser quebrados.

### Cascade (*Cascata*) — `craft-cascade`
Quebrar depósito pode quebrar outro próximo. Cada depósito quebrado assim pode continuar a cadeia.

### Chest Feed (*Alimentação por baús*) — `craft-chest-feed`
Fundições e fornos de carvão pegam entradas aptas de baús próximos acessíveis. Processamento usa bônus do dono do baú fonte.

### Chest Sight (*Detecção de baús*) — `craft-chest-sight`
Marca baús próximos em mapa e minimapa. Somem fora do alcance.

### Clean Felling (*Corte limpo*) — `craft-clean-felling`
Árvores derrubadas pelos golpes do próprio personagem não deixam toco: a madeira do toco cai junto com a árvore derrubada. Uma árvore derrubada por um tronco que cai mantém seu toco.

### Clean Kill (*Abate limpo*) — `craft-clean-kill`
Uma criatura morta por um único ataque a partir da vida cheia deixa cair seu troféu com garantia, se essa criatura tiver troféu. Chefes estão excluídos.

### Clean Split (*Ruptura limpa*) — `craft-clean-split`
Uma picareta quebra o bloco atingido de um depósito num só golpe quando seu nível de ferramenta está pelo menos dois acima do nível exigido pelo depósito.

### Clean Trunk (*Tronco limpo*) — `craft-clean-trunk`
Um machado derruba uma árvore num só golpe quando seu nível de ferramenta está pelo menos dois acima do nível exigido pela árvore; as toras caídas se partem da mesma forma.

### Cosy Hives (*Colmeias aconchegantes*) — `craft-cosy-hives`
O conforto aumenta a velocidade de produção de mel das colmeias do próprio personagem por meio desta maestria. Uma colmeia recebe o conforto do construtor enquanto ele estiver perto dela e mantém o último valor depois.

### Cuttings (*Mudas*) — `craft-cuttings`
Colher plantas selvagens aptas pode dar sementes. Semeadura selvagem usa sementes para plantar espécies selvagens.

### Deep Cast (*Lançamento distante*) — `craft-deep-cast`
Aumenta distância máxima do lançamento de pesca.

### Deep Hold (*Porão profundo*) — `craft-deep-hold`
Navios construídos com maestria recebem outra linha de carga.

### Double Batch (*Lote duplo*) — `craft-double-batch`
Fermentadores construídos com esta maestria podem deixar um segundo lote na fila. Ele começa a fermentar depois que o primeiro lote pronto é recolhido. Para isso, pressiona-se {key.use} em um fermentador que já esteja fermentando, com base de hidromel no inventário.

### Double Jump (*Salto duplo*) — `craft-double-jump`
Permite um salto adicional no ar antes de aterrissar. Gasta vigor normal sem consumir rebote de parede.

### Double Pick (*Coleta dupla*) — `craft-double-pick`
Colher recurso apto por interação pode dar outra cópia da quantidade. Chance é separada do rendimento extra.

### Double Pot (*Panela dupla*) — `craft-double-pot`
Cozinhar no caldeirão produz outro lote da receita e consome materiais de ambos.

### Draft Animals (*Animais de tração*) — `craft-draft-animals`
Pressionar {key.crouch} + {key.use} em um carrinho permite atrelar uma criatura domesticada próxima que segue o personagem. A capacidade de tração depende da criatura, não do personagem.

### Dungeon Sight (*Detecção de masmorras*) — `craft-dungeon-sight`
Marca entradas próximas em mapa e minimapa. Somem fora do alcance.

### Every Door (*Qualquer porta*) — `craft-every-door`
Qualquer porta - construída por alguém ou numa masmorra - abre quando você chega perto e fecha atrás de você. Uma porta com chave ainda exige a chave na bolsa. Pontes levadiças continuam manuais.

### Craft experience (*Experiência artesanal*) — `craft-experience`
Obtida com o trabalho pacífico: a experiência de cada habilidade pacífica, a caça de animais, as ações de ofício e as tarefas de ofício. Ela enche o nível de ofício e, com ele, os pontos de ofício; é separada da experiência do personagem.

### Field Dressing (*Esfolamento de campo*) — `craft-field-dressing`
Envia o saque dos animais mortos pelo personagem direto para o inventário: tudo da tabela de saque do próprio animal, não só peles e carne. Outras criaturas não são afetadas. Os itens que não cabem, ou que o filtro de saque ignora, caem normalmente.

### Field Portal (*Portal de campo*) — `craft-field-portal`
Permite construir e desmontar portais sem bancada próxima. Outros requisitos de posição e materiais permanecem.

### Fitted Plate (*Placas ajustadas*) — `craft-fitted-plate`
Fabricar ou aprimorar armadura pesada tem 25% de chance de adicionar um afixo de item que aumenta sua armadura. Cada maestria aplicável rola separadamente.

### Fitted Set (*Conjunto ajustado*) — `craft-fitted-set`
Permite melhorar armadura um nível de qualidade além do máximo normal. Exigências de estação e materiais permanecem.

### Floor as Roof (*Piso como teto*) — `craft-floor-as-roof`
Pisos construídos com maestria abrigam como teto. Objetos e personagens sob eles recebem proteção e verificações normais de cobertura.

### Focused Seam (*Veio focado*) — `craft-focused-seam`
Os pontos fracos do minijogo de mineração aparecem só no depósito que você está minerando.

### Forager's Nose (*Faro do coletor*) — `craft-forager-s-nose`
Revela plantas selvagens próximas por trilhas visuais até o personagem.

### Forge Comfort (*Conforto da forja*) — `craft-forge-comfort`
O conforto aumenta a velocidade de fundição por meio desta maestria. A fundição trabalha com o conforto do jogador que a construiu ou que por último colocou minério nela à mão: segue o conforto atual desse jogador enquanto ele estiver por perto e mantém o último valor depois que ele sai.

### Fresh Kitchen (*Cozinha fresca*) — `craft-fresh-kitchen`
Comida feita com maestria mantém nutrição total até expirar. Duração normal permanece.

### Guard Bees (*Abelhas guardiãs*) — `craft-guard-bees`
Abelhas danificam inimigos perto de colmeias construídas com maestria.

### Guided Fall (*Queda guiada*) — `craft-guided-fall`
Árvore cai na direção em que o personagem olhava no golpe final.

### Harbor Mark (*Marca portuária*) — `craft-harbor-mark`
Marca navios construídos pelo personagem em qualquer localização.

### Hearth Comfort (*Conforto do lar*) — `craft-hearth-comfort`
O conforto aumenta a velocidade de cozimento por meio desta maestria. O bônus é gravado na estação de cozinha quando a comida é colocada nela e segue o conforto atual do cozinheiro enquanto ele estiver por perto; depois que ele sai, o último valor se mantém.

### Herd Call (*Chamado do rebanho*) — `craft-herd-call`
Ordem de seguir ou ficar se transmite às criaturas domesticadas próximas. As que saem do alcance param de seguir.

### Hidden Vein (*Veio oculto*) — `craft-hidden-vein`
Minerar pedra pode dar minério de bioma liberado. É separado do rendimento normal e depende de chefes derrotados.

### Hive Chain (*Cadeia de colmeias*) — `craft-hive-chain`
Colher uma colmeia colhe vizinhas conectadas. Segue cadeia em vez de círculo único.

### Honey Stores (*Reservas de mel*) — `craft-honey-stores`
Colmeias construídas com maestria armazenam mais mel antes de encher.

### Hugin's Flight (*Voo de Hugin*) — `craft-hugin-s-flight`
Com martelo ou enxada equipados, {key.hugin} move a vista em um alcance de voo limitado e deixa o corpo para trás. Colocar usa o alcance de construção a partir da vista e ainda exige materiais e estação apta. Durante o voo, {key.jump} sobe, {key.crouch} desce e {key.run} acelera; {key.hugin} novamente devolve a vista ao corpo.

### Crafting basics (*Noções básicas de artesanato*) — `crafting-basics`
O artesanato na bancada cria um item e define sua qualidade; a reciclagem, as runas e a bigorna rúnica depois o alteram. A raridade de cada item limita seus afixos aleatórios.

### Irrigation (*Irrigação*) — `craft-irrigation`
Cultivos plantados com maestria crescem mais rápido. Bônus fica em cada planta.

### Kitchen Bell (*Sino da cozinha*) — `craft-kitchen-bell`
Estações com comida colocada pelo personagem avisam ao terminar. Permanecem marcadas até recolher ou queimar essa comida.

### Light Frame (*Estrutura leve*) — `craft-light-frame`
Peças construídas com maestria exigem menos apoio. Propriedade fica em cada peça.

### Line Keeper (*Linha intacta*) — `craft-line-keeper`
Impede linha de pesca quebrar.

### Loom Chain (*Cadeia de fiação*) — `craft-loom-chain`
As rocas construídas pelo personagem pegam linho automaticamente do baú construído mais próximo dentro do seu raio; se esse baú estiver vazio ou aberto, elas esperam e nunca procuram outro. A produção usa os bônus aplicáveis do dono do baú de origem. Olhe para a roca e use [Shift] + roda do mouse para mudar o raio dela.

### Master's Mark (*Marca do mestre*) — `craft-master-s-mark`
Permite melhorar arma um nível de qualidade além do máximo normal. Exigências de estação e materiais permanecem.

### Mending at Sea (*Reparo no mar*) — `craft-mending-at-sea`
Permite reparar navios com martelo sem bancada próxima.

### Named Herd (*Rebanho nomeado*) — `craft-named-herd`
Não está mais disponível: a maestria foi removida da árvore de artesanato e não marca nada no mapa. Agora só um companheiro tem nome, e ele é marcado no mapa sem nenhuma maestria.

### Native Bait (*Isca local*) — `craft-native-bait`
Permite peixes do bioma atual morderem sem isca. Outros peixes mantêm exigências normais.

### Nearby Chests (ammo) (*Baús próximos: munição*) — `craft-nearby-chests--ammo-`
A fabricação de suprimentos - munição, bombas, comida, hidromel, óleos e materiais - pode usar materiais de baús próximos acessíveis. Baús próximos define o alcance da busca.

### Nearby Chests (tanner) (*Baús próximos: armadura*) — `craft-nearby-chests--armor-`
Fabricar e melhorar equipamento - armas, armaduras, escudos e ferramentas - pode usar materiais de baús próximos acessíveis, sejam quais forem os materiais. Materiais da forja, como bronze e pregos, também saem deles.

### Nearby Chests (brewing) (*Baús próximos: fabricação de bebidas*) — `craft-nearby-chests--brewing-`
Antigo nome de Baús próximos (suprimentos): a fabricação de suprimentos - munição, bombas, comida, bases de hidromel, óleos e materiais - pode usar ingredientes de baús próximos acessíveis. Baús próximos define o alcance da busca.

### Nearby Chests (building) (*Baús próximos: construção*) — `craft-nearby-chests--building-`
Permite construir com materiais de baús próximos acessíveis; plantar sementes e mudas não está incluído. As receitas da bancada e do cortador de pedras que não são equipamento, como flechas e materiais, também tiram deles. Baús próximos define o alcance da busca.

### Nearby Chests (cooking) (*Baús próximos: cozinha*) — `craft-nearby-chests--cooking-`
Esta opção agora faz parte de Baús próximos (suprimentos): a fabricação de suprimentos - munição, bombas, comida, hidromel, óleos e materiais - pode usar materiais de baús próximos acessíveis. Baús próximos define o alcance da busca.

### Nearby Chests (equipment) (*Baús próximos: equipamento*) — `craft-nearby-chests--equipment-`
Fabricar e melhorar equipamento - armas, armaduras, escudos e ferramentas - pode usar materiais dos baús próximos acessíveis, sejam quais forem os materiais. Materiais da forja, como bronze e pregos, também saem deles.

### Nearby Chests (supplies) (*Baús próximos: consumíveis*) — `craft-nearby-chests--supplies-`
Fabricar consumíveis - munição, bombas, comida, hidromel, óleos e materiais - pode usar materiais dos baús próximos acessíveis.

### Nearby Chests (smith) (*Baús próximos: armas*) — `craft-nearby-chests--weapons-`
Fabricar e melhorar equipamento - armas, armaduras, escudos e ferramentas - pode usar materiais de baús próximos acessíveis, sejam quais forem os materiais.

### Night Forager (*Coletor noturno*) — `craft-night-forager`
Objetos coletáveis próximos brilham à noite e dão recursos extras. Caminhante noturno pode estender a condição ao entardecer.

### Night Walker (*Caminhante noturno*) — `craft-night-walker`
Bônus condicionados à noite funcionam também ao entardecer.

### No Bounds (*Sem limites*) — `craft-no-bounds`
É possível construir e desmontar onde o mundo proíbe: masmorras, altares de chefes, o templo inicial, acampamentos de mercadores e outras zonas sem construção. Peças que normalmente não podem ser colocadas em interiores podem ser colocadas nas masmorras. As proteções de outros jogadores continuam protegendo a área delas, e nada pode ser construído nos Salões dos juramentos nem do outro lado de um Espelho.

### On the Move (*Em movimento*) — `craft-on-the-move`
Coletar arbustos, galhos, pedras e outros recursos não interrompe a corrida: as mãos pegam o achado enquanto as pernas seguem correndo.

### Open-Air Bench (*Bancada ao ar livre*) — `craft-open-air-bench`
Permite que a bancada, e qualquer outra estação de trabalho que precise de teto, funcione sem ele. Os outros requisitos continuam valendo.

### Open-Air Cellar (*Adega ao ar livre*) — `craft-open-air-cellar`
Fermentadores construídos com maestria trabalham sem teto.

### Open Shipyard (*Estaleiro aberto*) — `craft-open-shipyard`
Permite construir e desmontar navios sem bancada. Longe de uma bancada, desmontar empacota o navio e a carga em uma caixa; remontá-lo a partir dela restaura o mesmo navio. Ninguém pode estar a bordo durante o empacotamento. Desmonta-se com o martelo ({key.remove}); para remontar, seleciona-se a caixa na barra rápida e coloca-se o navio como qualquer peça de construção. A caixa passa por portais enquanto seu porão não carregar nada que um portal recuse.

### Ore Portals (*Minério por portais*) — `craft-ore-portals`
Permite minério e barras, incluindo minérios rúnicos e suas ligas, por portais após derrotar o chefe exigido. Consome a parte configurada do metal.

### Ore Sight (*Detecção de minério*) — `craft-ore-sight`
Marca no mapa e no minimapa os depósitos de minério dentro do raio de revelação do mapa; uma marca some quando seu depósito sai desse raio. Só são marcados os minérios liberados por chefes derrotados, e um depósito esgotado em mais de 75% deixa de ser marcado.

### Pack Hunter (*Caçador de matilha*) — `craft-pack-hunter`
Lobos domesticados próximos entregam peles de suas vítimas ao personagem.

### Padded Fit (*Ajuste acolchoado*) — `craft-padded-fit`
Fabricar ou aprimorar armadura leve tem 25% de chance de adicionar um afixo de item que reduz seu peso. Cada maestria elegível rola de forma independente.

### Craft points (*Pontos artesanais*) — `craft-points`
Gastos nos nós da árvore de artesanato. Vêm dos níveis de artesanato (um por nível de experiência pacífica, até 250, a menos que o mundo defina outro limite), das descobertas Eureka feitas durante o trabalho artesanal e das pedras rúnicas lidas no mundo. O «i» ao lado do contador no meio da árvore de artesanato lista todos eles.

### Portal Web (*Rede de portais*) — `craft-portal-web`
Entrar em um portal não teletransporta na hora: o mapa se abre com todos os portais do mundo marcados. Um clique em um deles e em Aceitar leva a sair por esse portal. Cancelar ou fechar o mapa mantém no lugar. Valem as regras habituais dos portais: um portal que não aceitaria a carga ou que está fechado por uma luta contra um chefe não abre o mapa.

### Precise Strike (*Golpe preciso*) — `craft-precise-strike`
Acertar ponto fraco dá outra parte do minério do depósito.

### Pull-Up (*Escalada*) — `craft-pull-up`
Segure o pulo e empurre contra uma parede no ar para subir em uma saliência ao alcance. Subir custa 15 de vigor, uma saliência baixa metade disso. Um toque curto de pulo perto da parede continua sendo um ricochete.

### Quick Haul (*Captura rápida*) — `craft-quick-haul`
Recolhe imediatamente peixe fisgado trazido à distância exigida.

### Quick Mark (*Marca rápida*) — `craft-quick-mark`
Pressione {key.quickmark} para marcar no mapa aquilo cujo nome aparece sob a sua mira: uma jazida, a entrada de uma masmorra, uma criatura, um baú, um portal, uma pedra rúnica e mais. A marca ganha seu próprio ícone e o nome do objeto, fica no mapa e é removida como qualquer marca. O compartilhamento pela mesa de cartografia é definido nas configurações do mapa (engrenagem no mapa grande).

### Quick Replant (*Replantio rápido*) — `craft-quick-replant`
Colher cultivo apto replanta no local se carregar materiais necessários. Materiais são consumidos.

### Rare Sight (*Detecção de raros*) — `craft-rare-sight`
Marca criaturas raras e únicas próximas em mapa e minimapa. Somem fora do alcance.

### Return Path (*Caminho de volta*) — `craft-return-path`
Sentar-se dentro de uma masmorra oferece um voo até a saída por 3 núcleos de surtling; sem núcleos suficientes, o voo não fica disponível. Pode ser usado uma vez por masmorra até o reinício dessa masmorra.

### Runecarver mastery (*Maestria do gravador de runas*) — `craft-runecarver-mastery`
O entalhador de runas é uma profissão jogável da árvore de artesanato. Fabricar e melhorar equipamento de entalhador de runas e fabricar runas e outros itens na Mesa do entalhador de runas contam como trabalho de entalhador de runas, e suas maestrias são escolhidas nos nós de entalhador de runas da árvore.

### Smith Salvage (*Desmontagem de armas*) — `craft-salvage`
Desmontar não exige maestria: qualquer personagem pode desmontar equipamento na sua estação de fabricação ou de reparo (reciclagem de itens), com a aba de reciclagem da estação ou [Alt] + clique direito no item no inventário. Os nós de ferreiro da árvore de artesanato acrescentam uma chance de recuperar cada unidade de metal perdida.

### Tanner Salvage (*Desmontagem de armadura*) — `craft-salvage--armor-`
Não é mais preciso maestria: qualquer um pode desmontar equipamento de curtidor na sua estação de fabricação ou de reparo. A reciclagem de itens devolve parte dos materiais gastos no item e nas suas melhorias. Na estação, use a aba de reciclagem, ou [Alt] + clique direito no item no inventário.

### Salvage Float (*Carga flutuante*) — `craft-salvage-float`
O mar não leva nada. O porão de um navio construído com esta maestria flutua numa só caixa, e um item que você solta e afunda em águas profundas sobe numa caixinha acima do local. As caixas ficam onde emergiram e são marcadas no mapa até serem esvaziadas.

### Scarecrow (*Espantalho*) — `craft-scarecrow`
Protege cultivos plantados com maestria de dano não jogador perto de construções do plantador. Dano de jogadores não muda.

### Sea Legs (*Equilíbrio marítimo*) — `craft-sea-legs`
A bordo de um navio, a linha de pesca nunca arrebenta, por mais longe que o navio leve a vara da boia.

### Second Sweep (*Segunda visita*) — `craft-second-sweep`
Baús esvaziados totalmente pelo personagem podem reabastecer após prazo. Novo saque usa bônus aptos de baú; mirar mostra tempo restante.

### Seed Scatter (*Dispersão de sementes*) — `craft-seed-scatter`
Semente extra de corte pode virar semente de árvore de bioma liberado. Depende de chefes derrotados.

### Shared Map (*Mapa compartilhado*) — `craft-shared-map`
Troca exploração e marcas com usuários próximos do mod. Basta um participante com maestria.

### Shoal Sight (*Detecção de cardumes*) — `craft-shoal-sight`
Marca cardumes próximos em mapa e minimapa.

### Sleep by the Fire (*Sono junto ao fogo*) — `craft-sleep-by-the-fire`
Permite dormir sentado junto ao fogo sem cama nem teto: à noite, um aviso oferece dormir até a manhã. Quem dorme junto ao fogo conta como um jogador deitado em uma cama, e a noite passa quando todos os jogadores dormem. É possível sentar-se com {key.sit} ou em uma cadeira perto do fogo.

### Sliding Down a Slope (*Deslizamento em encosta*) — `craft-sliding-down-a-slope`
Agachar descendo permite deslizar rápido e dirigir. Gasta vigor como movimento furtivo.

### Smelted Lode (*Veio fundido*) — `craft-smelted-lode`
Minério extraído pode surgir como metal fundido. Não precisa fundição nem combustível.

### Snacking (*Lanche*) — `craft-snacking`
Frutas e cogumelos crus dão nutrição reduzida sem ocupar uma posição de comida. Cada espécie tem um lanche ativo, até 3 lanches ao mesmo tempo; comer a mesma espécie renova sua duração.

### Stable Keeper (*Guardião do estábulo*) — `craft-stable-keeper`
Interagir com criatura domesticada prolonga alimentação perto de estruturas de jogadores. Efeito permanece nela.

### Steady Series (*Série constante*) — `craft-steady-series`
Cada golpe aceito de série de corte produz um tronco adicional.

### Storm Keel (*Quilha de tempestade*) — `craft-storm-keel`
Em uma tempestade, navios construídos com esta maestria respondem ao leme com o dobro da força e balançam muito menos. Uma tempestade é vento com força de 70% ou mais.

### Strong Cask (*Barril robusto*) — `craft-strong-cask`
Aumenta máximo de pilhas de hidromel neste inventário. Outros jogadores mantêm pilhas normais.

### Stump Breaker (*Quebra-tocos*) — `craft-stump-breaker`
O segundo ataque de um machado parte qualquer toco com um só golpe, não importa quem derrubou a árvore. A madeira do toco cai como de costume.

### Swarm Split (*Divisão de enxame*) — `craft-swarm-split`
Colmeia cheia não colhida construída com maestria pode dar rainha no teste diário.

### Taste Test (*Prova de sabor*) — `craft-taste-test`
Beber hidromel feito pelo personagem pode preservar garrafa em vez de consumir.

### Tidy Pack (*Bolsa arrumada*) — `craft-tidy-pack`
Aparecem dois pequenos botões abaixo do peso, ao lado da bolsa. Empilhar envia tudo da bolsa para os baús próximos construídos por jogadores que já têm o mesmo item, sem abri-los. Ordenar junta as pilhas e ordena a bolsa por tipo e nome.

### Tight Beds (*Canteiros compactos*) — `craft-tight-beds`
Reduz espaço necessário entre plantas. Outros requisitos de solo e crescimento permanecem.

### Timber Luck (*Sorte florestal*) — `craft-timber-luck`
Árvore caindo não pode matar o personagem. Golpe fatal deixa 1 vida.

### Tracker's Eye (*Olho rastreador*) — `craft-tracker-s-eye`
Revela rastros frescos de animais. Seguir rastro válido pode cumprir bônus de rastreamento.

### Trail Runner (*Corredor de trilhas*) — `craft-trail-runner`
Reduz vigor gasto correndo em trilha. Exige trilha sob o personagem.

### Treasure Map (*Mapa do tesouro*) — `craft-treasure-map`
Abrir baú pode marcar o não aberto mais próximo. Revelação depende de chance.

### Headhunter mastery (*Maestria do caçador de cabeças*) — `craft-unnamed-mastery`
Profissão reservada, ainda indisponível no jogo.

### Wall Rebound (*Rebote de parede*) — `craft-wall-rebound`
Pressionar salto perto de parede no ar lança o personagem. Uma vez antes de aterrissar; gasta vigor normal e não consome salto duplo.

### Watchful Cook (*Cozinheiro atento*) — `craft-watchful-cook`
Impede comida cozinhar demais até virar carvão.

### Weatherproof (*Proteção climática*) — `craft-weatherproof`
As peças construídas com esta maestria não se desgastam com a chuva nem por ficar na água. Outros danos, incluindo os impactos de um navio nas ondas, não são afetados.

### Weather Sense (*Sentido climático*) — `craft-weather-sense`
Mostra próximo clima comum e chegada sob minimapa. Não prevê clima especial de eventos ou zonas.

### Weightless Forage (*Coleta sem peso*) — `craft-weightless-forage`
Materiais de coleta aptos não pesam neste inventário.

### Whetstones (*Pedras de afiar*) — `craft-whetstones`
Esta maestria libera as receitas de pedras de amolar na forja e na forja negra, uma pedra para cada nível de metal. Clicar com o botão direito numa pedra de amolar e depois com o esquerdo num equipamento danificado restaura 25% da durabilidade dele sem bancada; uma pedra funciona até o seu nível de metal.

### Wildflower Meadow (*Prado florido*) — `craft-wildflower-meadow`
Cada planta em flor a até 10 m - dente-de-leão, cardo, linho ou cevada - acelera em 5% a produção de mel das colmeias construídas com esta maestria. O bônus das flores é limitado a 50%.

### Wild Sowing (*Semeadura selvagem*) — `craft-wild-sowing`
As espécies selvagens - frutas silvestres, cogumelos e ervas - são plantadas com o cultivador em solo cultivado a partir das suas próprias sementes; não é preciso maestria. Mudas fornece essas sementes; as frutas e cogumelos colhidos não são materiais de plantio.

### Windfall (*Coleta aérea*) — `craft-windfall`
Estar no ar colhe recursos aptos sob o personagem. Caem no chão e ainda precisam ser recolhidos.

### Winter Hive (*Colmeia de inverno*) — `craft-winter-hive`
Permite produção de mel em biomas frios para colmeias construídas com maestria.

### Critical hit (*Acerto crítico*) — `crit`
Acerto crítico multiplica o dano do golpe. Aumento de chance crítica escala a chance base da arma; dano crítico altera o multiplicador separadamente. Uma gema de feitiço conta como a arma de onde vem - a arma que a lança ou a arma cujo golpe a ativou: a chance base e as linhas críticas próprias desse item, e as linhas do seu tipo de arma.

### Crossroads (*Encruzilhada*) — `cross`
Nó na interseção de estrada e círculo. Oferece maestria de conveniência.

### Crossbows (*Bestas*) — `crossbow`
As bestas têm carregador: os projéteis adicionais viram virotes carregados e a chance de projétil adicional é rolada uma vez quando a recarga termina. Cada disparo lança um virote; segurar o ataque continua disparando na cadência, baseada na recarga própria da besta. Um virote economizado guarda a munição e o disparo carregado.

### Crossbow fire rate (*Cadência da besta*) — `crossbow-fire-rate`
A cadência da besta define o tempo entre disparos carregados. O intervalo base de cada besta é uma parte do seu próprio tempo base de recarga: com 3,5 s de recarga, cerca de um disparo por segundo. A velocidade de recarga só muda a recarga.

### Crossing Cuts (*Cortes cruzados*) — `crossing-cuts`
Gema de ataque para espadas: dois arcos em um cone de 90° a 4 m à sua frente, o segundo espelhado um instante após o primeiro - um X no ar. Um inimigo pego em ambos os arcos é atingido duas vezes. Ambos os cortes são golpes próprios da espada com a parte de dano da habilidade e são golpes de área: as linhas de área sobre a habilidade alargam o cone.

### Cyclone (*Ciclone*) — `cyclone`
Enquanto mantida, a habilidade faz você girar (canalização): cada volta acerta com o golpe da arma todos os inimigos a 3 m ao seu redor, e aumentos de área ampliam o círculo. Cada volta é um golpe, então a velocidade de ataque faz você girar mais rápido; girando, a velocidade de ataque é ×50% e a de movimento ×50%; você anda para onde a câmera olha e não pode ficar parado: a câmera dirige. Custa a cada segundo o vigor de ataque da arma; sem vigor, o giro termina. Seus golpes são canalizados: as linhas de canalização se aplicam a eles.

### Damage over time (*Dano ao longo do tempo*) — `damage-over-time`
Sangramento, queimadura e envenenamento causam dano por segundo durante um tempo limitado. A intensidade vem do golpe que os aplicou, com aumentos próprios e multiplicadores de dano ao longo do tempo por cima.

### Damage over Time Multiplier (*Multiplicador de dano ao longo do tempo*) — `damage-over-time-multiplier`
Os bônus aplicáveis ao multiplicador de dano ao longo do tempo, gerais e por tipo, somam-se e formam um único multiplicador. +20% geral e +15% de fogo dão ×1,35 ao dano de fogo ao longo do tempo. Isso é separado do aumento de dano e não repete os modificadores de dano do acerto original.

### Damage over Time Speed (*Velocidade do dano ao longo do tempo*) — `damage-over-time-speed`
Uma enfermidade danosa causa seu dano mais rápido: queimadura, envenenamento ou sangramento com 25% de velocidade do dano ao longo do tempo aumentada causa 25% mais dano por segundo e termina mais cedo, então o dano total continua o mesmo. As linhas gerais e as da enfermidade se somam.

### Damage taken (*Dano recebido*) — `damage-taken`
Vida perdida após todas as defesas, incluindo o escudo rúnico. Um golpe totalmente absorvido causa zero dano recebido.

### Experience lost on death (*Experiência perdida ao morrer*) — `death-xp`
Muda quanto se perde ao morrer. A configuração do mundo conta em níveis: a fração é uma parte da experiência de um nível, os números inteiros são níveis inteiros e os pontos da árvore acima do que resta são devolvidos.

### Defences (*Defesas*) — `defences`
As defesas são a armadura, o índice de evasão e o escudo rúnico em conjunto. Um aumento das defesas se aplica aos três: ele se junta aos próprios aumentos de cada um em uma só soma e não é um multiplicador separado.

### Disengage (*Recuo*) — `disengage`
Gema de ataque para lanças: empurra todos os inimigos em um cone de {gem.tech-disengage.length} m de comprimento e {gem.tech-disengage.angle} graus de largura por {gem.tech-disengage.share} do dano da lança, empurrando {gem.tech-disengage.push} vezes mais forte, e o portador salta {gem.tech-disengage.hop} m para trás. Custa a estamina da estocada ×{gem.tech-disengage.cost} e descansa {gem.tech-disengage.rest} s entre saltos; as linhas de alcance alongam o salto.

### Dodge roll (*Rolamento*) — `dodge`
Rolagem controlada pelo jogador que evita golpes brevemente e gasta vigor. Penalidades de equipamento aumentam custo; evasão automática é separada.

### Sentinel of Dominance (*Sentinela da dominação*) — `dominate`
Um inimigo atingido por um golpe dominador fica dominado por 3 s. Se morrer dominado — por quem for, do que for — ele se levanta onde caiu como Sentinela da dominação do portador: a mesma criatura no mesmo nível, fantasmagórica, um lacaio do seu guardião (as linhas de lacaios o fortalecem) por 30 s, mais com linhas de duração na gema; não deixa espólio. O guardião mantém no máximo 9 sentinelas comuns, 3 de uma estrela e 1 de duas: um novo dispensa o mais antigo do seu tipo. Chefes, jogadores, criaturas domesticadas e lacaios nunca são dominados.

### Double jump (*Salto duplo*) — `double-jump`
Permite outro salto no ar antes de aterrissar. Gasta vigor normal e tem uso separado do rebote de parede.

### Hearty Meal (*Refeição farta*) — `double-meal`
Cada refeição consumida tem uma chance de virar Refeição farta: por toda a duração, essa porção dá 135% vezes a sua vida, vigor e eitr. As chances de todas as fontes se somam; a força da Refeição farta é fixa. Outros alimentos ativos, a duração e o desgaste normal não mudam; o efeito persiste após reconectar.

### Droppable spells (*Feitiços que caem*) — `droppable-spells`
Os feitiços de saque são gemas lapidadas a partir de gemas brutas. Podem ser lançados manualmente com qualquer cajado ou cetro, do qual herdam apenas seus tipos de dano, ou ativados por uma metagema com qualquer arma. Contagion e Bonestorm convertem todo o dano do cajado ou cetro em seus próprios tipos: nenhum cajado tem dano de veneno, perfurante ou cortante. Wandering Sparks rastejam pelo chão, virando ao acaso. Arc salta do inimigo mirado para os seguintes. Storm Orb flutua, para e eletrocuta os inimigos próximos, e faz isso na hora quando você lança outro feitiço perto dela. Frostbolt é um projétil lento de gelo que atravessa; Frost Nova lançada perto dele irrompe do projétil. Ice Wall ergue na sua mira uma fileira de cristais de gelo que bloqueiam o caminho e se estilhaçam numa explosão de frio. Flame Wall queima quem entra nela e dá fogo aos seus projéteis e aos dos seus aliados que a atravessam. Firestorm faz chover pedras em chamas sobre um círculo. Living Bomb planta uma semente de fogo que explode e salta para o próximo inimigo. Contagion envenena e marca um inimigo; se ele morrer marcado, o veneno se espalha. Bonestorm faz crescer espinhos de osso em volta do cajado enquanto é mantido e os solta em leque. Comet cai no ponto mirado após um longo aviso: o próprio meteoro de Yagluth. Cai um por vez, mais um para cada ponto do seu limite; um lançamento acima dele falha e não custa nada. Hydrosphere, lançado de qualquer cajado, é uma enorme esfera de água que rasteja para onde você mira: todos que ela toca ficam molhados, aliados ou inimigos, e os inimigos dentro sofrem um frio fraco; seus projéteis em cadeia a tomam como elo e saltam a partir dela. Tar Barrel, lançado com qualquer arma, faz rolar um barril pelo chão que estoura num obstáculo ou num inimigo e cobre de piche todos ao redor. Volatile Dead, lançado de qualquer cajado, faz os cadáveres frescos perto do ponto mirado soltarem orbes de fogo que buscam o inimigo mais próximo e explodem por uma parte da vida do cadáver; os cadáveres são gastos.

### Dual-wield weapons (*Armas emparelhadas*) — `dual-wield`
Uma categoria de armas que ocupa as duas mãos como um par. Ataques desarmados também contam como armas duplas quando nenhum escudo está equipado. Duas armas separadas, uma em cada mão, contam no corpo a corpo como armas duplas e nada mais.

### Dungeon loot (*Saque de masmorra*) — `dungeon-loot`
Recursos que ficam em suportes dentro de masmorras e fortalezas e caem quando o jogador interage com eles: núcleos de surtling, negros, derretidos e de gelo, cristais e obsidiana das cavernas, pelo de fenris, restos de criptas, tesouros dvergr, crânios carbonizados; tudo o que for recolhido dentro dos Salões dos juramentos também conta. Uma categoria à parte: bônus de coleta não valem para ela.

### Dungeon resource pickup (*Recursos de masmorra*) — `dungeon-pickup`
Recursos obtidos por interação com objetos coletáveis da masmorra. Rendimento extra não afeta baús ou saque de criaturas.

### Durability (*Durabilidade*) — `durability`
Desgaste restante suportado por item ou estrutura. Equipamento é reparado em estação compatível.

### Dvergr — `dvergr`
Categoria de criaturas dvergr. Normalmente ficam hostis após ataque ou dano a bens protegidos.

### Effective Range (*Alcance efetivo*) — `effective-range`
Os disparos de arco causam dano total dentro do alcance efetivo. Além dele, o dano cai primeiro gradualmente e depois mais rápido até 20% no limite distante. O aumento do alcance efetivo estende toda a curva. As bestas não têm alcance efetivo: causam dano total a qualquer distância.

### Eitr — `eitr`
Recurso gasto em magia. A comida aumenta seu máximo.{attr.spirit.if} O Intelecto acelera sua regeneração.{attr.end}

### Elemental Essences (*Essências elementais*) — `elemental-essences`
Uma essência de fogo, gelo, relâmpago, veneno ou espírito adiciona uma propriedade aleatória do seu elemento a um item normal, mágico ou raro. Ela existe nos mesmos quatro estágios de uma essência de chefe, com os mesmos tiers. Uma criatura com um modificador elemental sempre deixa cair a essência do seu elemento. O nível da criatura abre os estágios: Fumegante a partir do nível {biome.swamp}, Furiosa a partir do nível {biome.mistlands}, Imortal a partir do nível {biome.deepnorth}; entre os estágios abertos, os mais baixos caem com mais frequência. Na mesa do entalhador de runas, 5 essências de um estágio formam uma do estágio seguinte do mesmo elemento; essas receitas abrem conforme o seu nível: Fumegante a partir de 43, Furiosa a partir de 130, Imortal a partir de 170. Um item comporta uma propriedade adicionada por uma essência elemental, e uma nova a substitui. O nível do item não a limita. Um mapa dos Salões ou um Fragmento de Espelho pode ter uma propriedade elemental: cada criatura da sua luta então tem chance de usar mais um modificador desse elemento, e assim deixa cair sua essência.

### Elemental damage and ailments (*Dano elemental e enfermidades*) — `elemental-split`
Fogo, gelo e relâmpago são elementais; veneno e espírito são tipos separados. Bônus correspondentes se somam para cada tipo final; dano de enfermidade fortalece apenas a enfermidade.

### Endurance (*Resistência*) — `endurance`
A parte de qualquer dano de entrada (golpes e dano ao longo do tempo) que fica abaixo do seu limiar de resistência é reduzida, mesmo quando um golpe começa acima dele: 20% de base, no máximo 75%. Um golpe encontra a resistência logo depois da soma de dano recebido com seus golpes de relance, antes das resistências, do bloqueio e da armadura, de modo que a parte abaixo do limiar é medida no golpe como ele chega; o dano ao longo do tempo a encontra onde cai. O limiar é contado em pontos de vida. O escudo rúnico fica acima da vida: só o dano que passa por ele pode ficar abaixo do limiar, e o espírito e o veneno o atravessam. Com Baluarte rúnico, o escudo rúnico é verificado no lugar da vida, e enquanto o escudo rúnico está quebrado a resistência não funciona.

### Enemy accuracy (*Precisão inimiga*) — `enemy-accuracy`
Cada inimigo tem uma precisão que cresce com seu nível e suas estrelas. Contra uma precisão maior, o mesmo índice de evasão esquiva com menos frequência: a chance é o índice dividido por 3 × a precisão do atacante, então um índice baixo ainda esquiva, só que raramente.

### Energy consumed (*Energia consumida*) — `energy-consumed`
A energia que a ativação de uma habilidade consumiu: uma gema de Meta-feitiço consome sua energia em passos inteiros sempre que é ativada. Os atributos «por cada N de energia consumida» - na própria gema, em um item ou na árvore - contam esses passos para esse único lançamento: o «+1 golpe adicional a cada {gem.granted-smite.step} de energia consumida» do Castigo dá a ele mais um golpe a cada {gem.granted-smite.step} consumidos. A energia abaixo de um passo não é consumida e fica para a próxima ativação.

### Equipment mobility (*Mobilidade de equipamentos*) — `equipment-mobility`
Reduz penalidade de movimento de armadura e equipamento segurado. Não dá velocidade adicional sem penalidade de equipamento.

### Escape Shot (*Tiro de Fuga*) — `escape-shot`
Gema de ataque para arcos: um salto de {gem.tech-escape-shot.hop} m para trás e um disparo sem tensão do topo do salto, a flecha a {gem.tech-escape-shot.speed} da velocidade do arco. O que ela atinge recebe acúmulo de frio no valor de {gem.tech-escape-shot.chill} do dano da flecha. Linhas de alcance da gema alongam o salto.

### Essence Replacement (*Substituição por essência*) — `essence-replacement`
Um item comporta uma propriedade adicionada por uma essência de chefe. Uma nova essência usada nele substitui essa propriedade por uma do seu próprio chefe; as demais propriedades permanecem. Uma propriedade de chefe adicionada de outra forma, como um encantamento de chefe, bloqueia as essências.

### Essence Stages (*Estágios de essência*) — `essence-stages`
Uma essência de chefe existe em até quatro estágios: Esmaecida, Fumegante, Furiosa e Imortal. O estágio decide os tiers da propriedade que ela adiciona: Esmaecida sempre tier 2, Fumegante tier 2 ou 4, Furiosa tier 2, 4 ou 6, Imortal tier 4, 6 ou 8. Dentro do seu estágio, o tier é sorteado pelos pesos próprios do estágio. O estágio que cai segue o nível do chefe abatido: Fumegante a partir do nível {biome.swamp}, Furiosa a partir do nível {biome.mistlands}, Imortal a partir do nível {biome.deepnorth}. O nível do item não limita uma essência.

### Ethereal projectiles (*Projéteis etéreos*) — `ethereal`
Projéteis adicionais transformados em etéreos: voam em leque ao redor do primeiro e são o mesmo projétil em tudo, mas parecem fantasmagóricos e causam 40% do dano dele. O primeiro projétil de uma rajada nunca é etéreo. Projéteis etéreos não gastam vigor nem eitr próprios. Projéteis etéreos não concedem adrenalina ao acertar ou atordoar.

### Evasion rating (*Índice de evasão*) — `evade`
O índice de evasão permite evitar completamente um impacto de ataque ou feitiço, limitado a 150% antes da redução; cada evasão bem-sucedida multiplica a chance contra todos os atacantes por 80%, e a redução é reiniciada após 8 sem impactos recebidos válidos. O custo varia entre 4% e 18% da resistência máxima conforme o dano que chegaria à vida após bloqueio, resistências, armadura, tenacidade e escudos rúnicos, comparado com a vida máxima; aplicam-se as reduções de custo e a chance de não gastar resistência. Os pulsos de dano contínuo não podem ser evitados por evasão, e uma evasão passiva bem-sucedida ativa os efeitos ao evadir e interrompe a regeneração de resistência, salvo um efeito que o impeça; a cambalhota manual é uma ação diferente.

### Execution (*Execução*) — `execute`
Um golpe que deixa um inimigo no limiar de execução da vida máxima dele, ou abaixo, o mata na hora; isso é separado dos bônus contra inimigos com pouca vida. O limiar da linha vale para inimigos comuns; inimigos mágicos usam 75% dele, inimigos raros 50%, inimigos únicos e chefes 0.3333333. A execução ocorre uma vez por golpe, nunca por dano ao longo do tempo e nunca em jogadores ou criaturas domesticadas, e conta como um golpe mortal comum.

### Extra quality (*Qualidade extra*) — `extra-quality`
Uma rolagem bem-sucedida adiciona um nível de qualidade e permite outra rolagem com chance reduzida. A cadeia para na falha e pode passar do limite normal de aprimoramento. As chances das profissões aplicáveis se somam antes da primeira rolagem.

### Extra yield (*Rendimento adicional*) — `extra-yield`
Dá itens adicionais da ação indicada. Primeiro extras inteiros garantidos; chance restante de recursos pode repetir em cascata.

### Falling damage (*Dano de queda*) — `fall-tree`
Reduz dano de queda. Reduções comuns compartilham um limite; imunidade completa exige um efeito que a conceda explicitamente.

### Fan of Knives (*Leque de facas*) — `fan-of-knives`
Gema de ataque para facas: um leque de 5 cópias da faca, com 40° de largura, em direção à mira, voando a 30 m/s quase em linha reta por 14 m e depois caindo; a faca nunca sai da mão. A cópia do meio, que voa reto para a mira, é completa; as demais são etéreas. Cada cópia é um acerto de projétil com a parcela de dano da faca da habilidade. Facas em par também lançam o leque.

### Fermenting (*Fermentação*) — `ferment`
Transforma base de hidromel em garrafas prontas. Velocidade usa bônus do jogador que iniciou o lote.

### Ferocity (*Ferocidade*) — `ferocity`
{attr.ferocity} Ferocidade também contribui para o multiplicador de habilidade das armas que governa.

### How you fight (*Formas de combater*) — `fighting`
Bônus pode afetar categoria de ataque em vez de arma específica. Só golpes da categoria indicada recebem o benefício.

### Final Palm (*Palma final*) — `final-palm`
Gema de ataque para punhos: uma palma aberta lenta (×75% do ritmo do ataque) cujos golpes executam um inimigo com 15% da vida máxima ou menos, e mais com a linha de execução da própria gema. Uma execução devolve o vigor da palma.

### Dexterity (*Destreza*) — `finesse`
{attr.finesse} Contribui para multiplicador de habilidade das armas dependentes de Destreza.

### Fire against wood (*Fogo contra madeira*) — `fire-chop`
Converte parte do dano de fogo em dano de corte quando um golpe corpo a corpo atinge uma árvore; projéteis, armas arremessadas e cajados não cortam com fogo. O nível de ferramenta exigido continua valendo.

### Fire damage (*Dano de fogo*) — `fire-damage`
Dano elemental cujos golpes acumulam inflamabilidade no alvo e podem incendiá-lo (queimadura). O golpe é separado do dano periódico de queimadura.

### Fire and Frost (*Fogo e Frio*) — `fire-frost`
Queimadura e resfriamento coexistem. Enquanto um alvo está resfriado, a queimadura dele não causa dano, mas o tempo da queimadura continua correndo; quando o resfriamento acaba, a queimadura volta a ferir normalmente.

### Catch treasure (*Pescar um tesouro*) — `fish-treasure`
Teste bem-sucedido troca peixe por tesouro do bioma. Altera captura em vez de adicionar item.

### Fist dash (*Investida de punho*) — `fist-dash`
Antes do ataque carregado com os punhos, aproxima do alvo mirado até distância de golpe. Sem alvo avança menos; a área de efeito não aumenta o alcance.

### Fists (*Punhos*) — `fists`
Os punhos incluem ataques desarmados e armas de punho, como garras. Os bônus de punhos se aplicam a ambos; os bônus desarmados exigem ausência de arma.

### Fists as a tool (*Punhos como ferramenta*) — `fists-tool`
Permite que os punhos cortem árvores e minerem recursos usando parte do seu dano físico. O nível de ferramenta deles determina os recursos aptos e sobe à medida que os chefes do mundo são derrotados.

### Flash Powder (*Pó de Clarão*) — `flash-powder`
Gema de ataque para bombas: uma carga de clarão é lançada, sem gastar bomba, só vigor. Inimigos a menos de {gem.tech-flash-powder.radius} m do clarão perdem o alvo por {gem.tech-flash-powder.seconds} s e recebem acúmulo de atordoamento no valor de {gem.tech-flash-powder.stagger} do seu limite de atordoamento. Chefes nunca ficam ofuscados.

### Flat damage (*Dano fixo*) — `flat-damage`
Adiciona dano à base antes do multiplicador de habilidade e dos bônus percentuais. O dano fixo geral usa o tipo principal do golpe; o dano elemental fixo exige um componente elemental existente, e o dano fixo cortante, perfurante ou contundente, um golpe que já cause esse tipo.

### Flurry of Steel (*Rajada de aço*) — `flurry-of-steel`
Gema de ataque para espadas, mantida: golpes no lugar a ×180% de velocidade de ataque e ×50% de velocidade de movimento, cada golpe um estágio, até 6 (as linhas de limite sobre a habilidade acrescentam estágios). Solte e o golpe seguinte é a liberação: um corte de 180° e 3.5 m que causa o dano de um golpe por estágio. Os estágios somem 2 s após o último golpe. Golpes e liberação são canalizados.

### Food (*Comida*) — `food`
Alimentos ativos dão vida, vigor, eitr e cura temporária. Sua nutrição normalmente diminui perto da expiração.

### Extra food (*Comida extra*) — `food-extra`
Pode adicionar porções ao fabricar ou recolher comida usando bônus do cozinheiro original. Testes bem-sucedidos podem se repetir pelo rendimento extra.

### Food masteries (*Maestrias de comida*) — `food-mastery`
Converte valores ativos de comida em bônus: vida em dano físico, eitr em elemental e vigor em velocidade de ataque. Cada bônus cresce em etapas inteiras.

### Forage (*Coleta*) — `forage`
Recursos apanhados um a um onde estão: frutas silvestres, cogumelos e flores, galhos, pedras e sílex, penas, piche de um poço de piche, enxofre. A colheita faz parte da coleta, então os bônus de coleta valem para ela também. Recursos em suportes de masmorras não são coleta.

### Forest seeds (*Sementes florestais*) — `forestseeds`
Cortar árvores aptas pode dar suas sementes. Bônus de espécie melhoram chance correspondente; sucessos podem repetir pelo rendimento extra.

### Fortification (*Fortificação*) — `fortification`
Cada ponto de fortificação faz os golpes causarem {0:0.#}% menos dano a você. Os passivos da árvore a concedem ao bloquear, ao acertar, ao atordoar e afins - no máximo uma vez a cada {3:0.#} s. Dura {1:0.#} s, e cada novo ganho reinicia o cronômetro de todos os pontos. O limite base é de {2:0} pontos; os passivos podem elevar o limite e fortalecer cada ponto.

### Chill (*Resfriamento*) — `frost`
O dano de gelo enche a barra de resfriamento. O resfriamento reduz a velocidade de ação - ataques, conjurações, movimento, rolamentos e natação ficam mais lentos; ele é mais forte quando aplicado e enfraquece com o tempo. Enquanto dura, impede o dano da queimadura; criaturas resistentes a gelo ficam protegidas da lentidão. Funciona da mesma forma em jogadores e criaturas.

### Frost damage (*Dano de gelo*) — `frost-damage`
Um tipo de dano elemental que enche a barra de resfriamento. O resfriamento reduz a velocidade de ação em vez de causar dano adicional à vida.

### Fulings — `fuling`
A categoria de criaturas fuling. Bônus contra fulings e habitantes das Planícies valem para todas as criaturas da facção das Planícies, não só para os fulings.

### Furor — `furor`
Um efeito temporário que concede 15% de aumento da velocidade de ação por 3 s. Não acumula: ganhá-lo de novo reinicia o tempo. A duração dos buffs o prolonga. Nos lacaios, acelera seus ataques e movimento.

### Damage gained as extra (*Dano adicional*) — `gain-as-extra`
Adiciona outro tipo de dano sem reduzir original. Adição usa bônus do novo tipo e pode acumular sua enfermidade; bônus indica dano de origem. Um bônus de dano da arma se soma à própria arma: a descrição dela mostra o dano adicional, e cada golpe o toma como base.

### Gale (*Rajada*) — `gale`
Gema de ataque para alabardas e punhos: uma rajada em cone com {gem.tech-gale.length} m de comprimento e {gem.tech-gale.angle} graus de largura. Cada inimigo nela sofre {gem.tech-gale.share} do dano da arma, é empurrado {gem.tech-gale.push} vezes mais forte do que a arma empurra e acumula {gem.tech-gale.stagger} a mais de atordoamento; os aliados na rajada param de queimar. A única habilidade com rastros de vento brancos e sem cor de dano.

### Game (*Caça*) — `game-materials`
O que a caça traz: couros, peles, penas, carne crua e troféus.

### Gauge threshold (*Limiar da Barra*) — `gauge-threshold`
O dano necessário para encher a barra depende da vida base do alvo. Acúmulo permite que o mesmo dano preencha mais da barra.

### Glancing Blow (*Golpe de relance*) — `glance`
Chance de o golpe de uma criatura causar dano reduzido antes da armadura. Essa redução se soma às outras reduções comuns de dano recebido, sujeita ao limite compartilhado delas. Um golpe que encontra um bloqueio erguido não é verificado.

### Levitation (*Levitação*) — `glide`
Segurar salto permite voo lento enquanto houver vigor. Com voo baixo, segurar corrida desce e acelera com maior gasto.

### Grants skill (*Concede uma habilidade*) — `grants-skill`
Um nó que concede uma habilidade adiciona essa gema ao seu tabuleiro de habilidades: ela aparece na própria célula sob o tabuleiro. Coloque-a no tabuleiro para usá-la — funciona como qualquer gema de habilidade, ocupa capacidade e os suportes vizinhos a alteram; mova-a ou devolva-a à sua célula. Ela nunca vai para a mochila, para o chão nem para outra pessoa, e não há outro jeito de obtê-la. Perca o nó e a gema some de onde estiver; pegue-o de novo e ela volta à sua célula. Armas de terceiros podem conceder gemas para seus segundos ataques, e cajados de terceiros podem conceder gemas para os dois ataques.

### Great Looking-Glass (*Grande Espelho*) — `great-looking-glass`
Um Espelho do mundo pode se revelar um Grande Espelho quando um jogador se aproxima pela primeira vez: isso acontece com 15% deles; um espelho erguido de um totem, de um fragmento ou em um altar nunca vira um. No lugar dele ergue-se um portal de pedra com runas gravadas, e o vidro fica redondo em seu anel. Do outro lado fica a Bigorna do Espelho, que só pode ser usada uma vez. Coloque nela um item Raro com pelo menos 50 de potencial e um Único do mesmo tipo, indique a propriedade que o Raro leva com certeza e quantas ele pode levar no máximo. A indicada passa sempre; uma segunda passa com chance de 40%, e cada seguinte com 40% da chance da anterior, por sorteio. Ele não pode levar uma propriedade de um grupo que já tem. A bigorna não aceita itens corrompidos. Bater na bigorna fecha o espelho: ninguém entra nem sai, e quem está dentro aguenta 60 segundos contra ondas de criaturas daquela terra. As ondas usam o maior de três valores: a soma dos níveis dos dois itens, o nível do bioma multiplicado por 125% e o nível do participante mais avançado com o mesmo multiplicador. O resultado é arredondado para cima. Uma onda é a de um monólito rúnico, aumentada pelo tamanho das matilhas do mundo e em 50% para cada propriedade pedida além da primeira, e as ondas vêm mais rápido. Se aguentarem, a bigorna se vai como névoa ao vento e o item fica no lugar dela - Lendário, com as propriedades levadas em lugares próprios ao lado das suas. Um item Lendário está terminado: suas propriedades não podem mais ser modificadas de forma alguma e ele não mantém potencial. Seus encaixes continuam abertos: os punções e os sigilos funcionam neles como em qualquer item. A Runa da Corrupção ainda pode ser usada nele, uma vez. Quem cai lá dentro é expulso e não entra de novo; se não sobrar ninguém lá dentro, o espelho se quebra e os dois itens colocados na bigorna se perdem com ele. Como qualquer Espelho, ele fecha 900 segundos depois de aparecer, e o tempo para enquanto houver alguém lá dentro; o que então estiver na bigorna cai onde o espelho estava. Concluir qualquer Espelho, incluindo um Grande Espelho, tem 20% de chance de conceder um Voto do Espelho. Não podem estar engastados na árvore mais de dois Votos ao mesmo tempo, de qualquer tipo.

### Ground Effects (*Efeitos de solo*) — `ground-effects`
Os efeitos de solo ocupam zonas separadas. O limite base de solo de feitiços é 1 entre todos os tipos; o limite global de habilidades e o limite de solo o aumentam. Cada projétil pode criar uma zona: três projéteis podem deixar três zonas com limite 3. No limite, uma nova zona substitui a mais antiga. O solo deixado por outras fontes, como maestrias, não conta para o limite. Efeitos idênticos não se acumulam onde se sobrepõem. O dano do solo é dano ao longo do tempo, não um acerto nem uma aura.

### Behind the Guard (*Atrás da guarda*) — `guard-teleport`
Um ataque carregado de faca teletransporta você para trás do inimigo visado a até 8 m e golpeia dali. A maestria concede uma gema de habilidade, e o passo só funciona enquanto essa gema funcionar no tabuleiro de habilidades. Não requer escudo; sem um lugar válido para ficar atrás do inimigo, o ataque é feito de onde você está.

### Hallowed Ground (*Solo Consagrado*) — `hallowed-ground`
Gema de feitiço para cetros: o cetro golpeia o chão por {gem.tech-hallowed-ground.eitr} de eitr e consagra um disco de {gem.tech-hallowed-ground.radius} m por {gem.tech-hallowed-ground.seconds} s. A cada segundo, aliados dentro dele recuperam {gem.tech-hallowed-ground.regen} de vida e inimigos dentro dele recebem {gem.tech-hallowed-ground.share} do dano elemental do cetro como um golpe de feitiço do portador. Ao lado de uma meta-gema é ativada no lugar com qualquer arma: o disco tira o dano elemental dessa arma, e a meta-gema reserva seu eitr.

### Crop (*Colheita*) — `harvest`
O que o jogador cultivou: canteiros semeados (cevada, linho, cenouras, nabos, cebolas, couve, batatas, sementes) e frutas ou cogumelos plantados pelo jogador. A colheita faz parte da coleta: bônus de coleta também valem para a colheita, bônus de colheita só para a colheita.

### Haste (*Pressa*) — `haste`
Um buff temporário: 20% de aumento da velocidade de movimento por 3 s. Não acumula: ganhá-lo de novo reinicia o tempo, e isso conta como ganhá-lo. A duração dos buffs o prolonga. Linhas que dão Pressa aos lacaios dão o mesmo a eles.

### Haul (*Arrasto*) — `haul`
Gema de ataque para machados: lança um gancho no inimigo sob a mira a até 10 m (as linhas de alcance sobre a habilidade chegam mais longe), também para cima e para baixo: mire num inimigo numa saliência ou ladeira abaixo. Um erro numa parede ou no chão solta faíscas. Onde o gancho morde, o inimigo recebe o golpe do machado com a parcela de dano da habilidade como golpe de desequilíbrio e é arrastado pela corda a 14 m/s até 150% m à frente do jogador, por no máximo 150% s: um inimigo abaixo é erguido até você, um numa saliência é puxado e cai, um voador é trazido até o seu peito. Um chefe é só atingido, nunca movido.

### Health regeneration (*Regeneração de vida*) — `health-regen`
Percentuais fortalecem cura passiva da comida. Regeneração fixa funciona sem comida.

### Health regeneration tick frequency (*Frequência dos pulsos de regeneração de vida*) — `health-regen-ticks`
Os pulsos de regeneração são mais frequentes e restauram proporcionalmente menos vida. A cura total por segundo não aumenta. A regeneração da comida, a regeneração fixa independente, a cura rúnica e o compartilhamento por vínculos mantêm o total.

### Heavy armour (*Armadura pesada*) — `heavy-armour`
Armaduras e escudos cuja receita usa metais ou peças metálicas recebem os bônus de Ferreiro. Uma receita que também usa materiais de armadura leve conta para as duas profissões.

### Mighty Blow (*Impacto Poderoso*) — `heavy-strike`
Uma gema de habilidade sem arma própria: o ataque do que estiver em suas mãos - qualquer arma, ou os punhos nus - vira um impacto poderoso por {gem.tech-heavy-strike.share} do dano da arma com ×{gem.tech-heavy-strike.stagger} de atordoamento, com velocidade ×{gem.tech-heavy-strike.speed} e por {gem.tech-heavy-strike.cost} do vigor do ataque. É a primeira gema de habilidade de todo personagem: a lição das primeiras gemas a lapida, coloca no tabuleiro e em um botão de habilidade.

### Tanner equipment (*Equipamento de curtidor*) — `hide-equipment`
Equipamento cuja receita usa peles, couro, osso, penas, linha de linho ou juta recebe os bônus de Curtidor. Receitas mistas também recebem os bônus aplicáveis das outras profissões cujos materiais usam.

### Hit splash (*Dano ao redor do alvo*) — `hit-splash`
Espalha parte do dano do primeiro acerto de um ataque carregado num inimigo para outros inimigos próximos. A área de efeito aumenta o raio; a propagação não ativa a si mesma nem testa outro acerto crítico.

### Honey and resins (*Mel e resinas*) — `honey-resins`
O mel de uma colmeia, a seiva de um extrator de seiva, o piche de um poço de piche e a resina que cai das árvores derrubadas e das toras. A resina deixada por criaturas não conta.

### Ice crystal (*Cristal de gelo*) — `ice-crystal`
Um cristal de gelo cresce quando você congela um inimigo ou mata um com frio, se suas passivas disserem isso. Um ataque ou feitiço que o quebra, ou o fim do seu tempo de vida, libera uma explosão de frio que acumula resfriamento ao redor. O feitiço Muralha de Gelo os ergue em linha como altos espigões de gelo que bloqueiam a passagem.

### Immobilize (*Imobilização*) — `immobilize`
Um inimigo imobilizado não consegue se mover por pouco tempo (2 s de base). É aplicada com uma chance ao acertar: pela árvore e, nativamente, pelas armas de natureza das Terras das Cinzas. É um estado próprio, não uma aflição: as linhas de aflições não a afetam. As linhas de duração com o chip de imobilização a prolongam; muitas linhas são mais fortes contra inimigos imobilizados.

### Impale (*Empalamento*) — `impale`
Dano perfurante pode aplicar cargas que aumentam dano físico recebido. Acúmulo melhora chance, limite regula quantidade e duração regula persistência desde a última aplicação.

### Incoming damage (*Dano de entrada*) — `incoming-damage`
Dano antes de qualquer redução, evasão, bloqueio ou absorção. Pode haver dano de entrada sem perda de vida.

### Increased and more (*Aumentos e multiplicadores finais*) — `increased-more`
Todas as porcentagens de aumento de um valor se juntam em uma única soma; cada multiplicador final multiplica o resultado. Um aumento vale menos quanto mais já houver, enquanto um multiplicador final sempre mantém o valor integral.

### Infernal Cry (*Grito infernal*) — `infernal-cry`
Gema de ataque para tochas: um rugido que provoca cada inimigo a até 7 m por 3 s. Um inimigo que morre enquanto provocado, ou até 4 s depois que a provocação termina, explode como a gema de habilidade Chama dos Caídos faria: uma parte da sua vida máxima em dano de fogo ao redor (mais a cada nível da gema), com os aumentos de área de quem rugiu.

### Infusion (*Infusão*) — `infusion`
Absorver seu solo com um cajado encolhe a zona e acumula a infusão correspondente. A reserva guarda no máximo 10 unidades, mais com bônus de limite, e se dissipa 10 s após o último ganho. O próximo feitiço ofensivo elegível lançado manualmente consome uma vez a infusão armazenada. Seu dano adicionado é repartido entre os projéteis e as repetições do lançamento; o dano normal do feitiço não é dividido. A expiração natural do solo não concede infusão. A absorção não pode colher repetidamente uma área sobreposta nem recuperar sua própria infusão gasta com ganho líquido.

### Item affixes (*Afixos de item*) — `item-affixes`
Afixos gravados num equipamento modificam apenas esse item. Os bônus de fabricação permanecem quando ele é trocado ou quando o artesão muda de maestrias. Aprimoramentos repetidos mantêm o bônus mais forte de cada fonte. Uma rolagem de fabricação falha nunca remove afixos existentes.

### Item quantity (*Quantidade de itens*) — `item-quantity`
Aumenta saque de mortes, incluindo itens Epic Loot compatíveis. Extras fracionários são testados; cascata de itens e raridade são separados.

### Item rarity (*Raridade de itens*) — `item-rarity`
Bônus de raridade do saque de inimigos estão inativos e não alteram os itens obtidos. A raridade do saque de baús é um efeito separado.

### Salvaging items (*Reciclagem de itens*) — `item-salvage`
Qualquer um pode desmontar equipamento na estação que o fabrica ou repara: Alt + clique direito no item, ou a aba Desmontar. Devolve 20% dos materiais da receita, incluindo melhorias, e o item é consumido. Cada unidade perdida pode voltar com a chance de uma profissão: Ferreiro para metal, Curtidor para couro e peles, Construtor para madeira, Entalhador de runas para materiais mágicos.

### Javelin Burst (*Dardo explosivo*) — `javelin-burst`
Gema de ataque para lanças: arremessa uma cópia etérea da lança, e a verdadeira fica na mão. A cópia voa a {gem.tech-javelin-burst.speed} m/s quase em linha reta por {gem.tech-javelin-burst.range} m, depois cai, crava-se no primeiro inimigo ou superfície por {gem.tech-javelin-burst.stick} do dano da lança, pulsa e, {gem.tech-javelin-burst.fuse} s depois, explode por {gem.tech-javelin-burst.burst} do dano da lança a até {gem.tech-javelin-burst.radius} m, desenhada na cor do maior tipo de dano da lança. As linhas de perfuração de projéteis a fazem atravessar essa quantidade de inimigos antes de se cravar.

### Jewel (*Joia*) — `jewel`
Um item colocado em um encaixe de joia da árvore passiva. Uma joia comum apenas adiciona os atributos escritos nela; as mais raras atuam sobre a própria árvore - reforçando, remodelando ou desbloqueando as passivas em seu raio.

### Jump height and distance (*Altura e distância do salto*) — `jump`
Segurar salto no começo aplica bônus de altura; toque breve mantém altura normal. Altura contribui para distância; bônus de distância só alteram esta.

### Keystone (*Passiva fundamental*) — `keystone`
Passiva importante que altera uma mecânica e traz desvantagem. Multiplicadores finais da desvantagem são separados dos bônus de aumento.

### Kill (*Abate*) — `kill`
Um inimigo morre pelo seu próprio dano: o seu golpe, ou um tique da sua própria queimadura, veneno ou sangramento - o dano ao longo do tempo que você causa mata por você. Todo efeito ao abater o conta: linhas da árvore e dos itens, sigilos e os ativadores de abate das gemas de habilidade. Um abate pelos seus lacaios, companheiro, pets ou balista é seu para experiência e saque, mas não inicia nenhum dos seus efeitos ao abater (o abate próximo o conta). O golpe mortal é mais estreito.

### Killing blow (*Golpe mortal*) — `killing-blow`
O golpe que mata um inimigo. Dano ao longo do tempo nunca dá um golpe mortal: uma morte por um tique da sua queimadura, veneno ou sangramento continua sendo o seu abate, mas os efeitos de um golpe mortal não a contam.

### Knives (*Facas*) — `knife`
Usa bônus de faca. Arremesso substitui o segundo ataque só com maestria ativa.

### Dagger throw (*Lançamento de adaga*) — `knife-throw`
Substitui o segundo ataque da faca de uma mão por arremesso. Continua ataque de faca, mas usa bônus de distância e de arremesso em vez dos de corpo a corpo; sem retorno da arma, a faca fica onde cai.

### Knockback (*Repulsão*) — `knockback`
Empurrão do golpe. Não interrompe ataques sozinho; derrubar e empurrar inimigos próximos exige efeitos separados.

### Knowledge portal (*Portal do saber*) — `knowledge-portal`
Uma entrada para a árvore passiva. Todo portal do saber conta como vizinho de todos os outros: depois de pegar um, qualquer outro pode ser pego com um ponto próprio, e os caminhos continuam a partir de cada portal pego.

### Level scaling (*Escalonamento por nível*) — `level-scaling`
Cada bioma tem um nível, assim como cada criatura. A experiência diminui quando o personagem ultrapassa o nível do bioma, enquanto a dificuldade dos inimigos, as estrelas e os modificadores seguem o bioma e a predefinição de dificuldade do mundo.

### Leech (*Roubo de recurso*) — `lifesteal`
Devolve uma parte do dano que você realmente causou a uma criatura - depois da armadura e das resistências - como vida, eitr ou escudo rúnico. Cada linha de roubo nomeia três coisas: o recurso que enche; um tipo de dano (físico, fogo, elemental e os demais; sem tipo, bebe todos); e como o dano foi causado - ataques (golpes de arma e disparos), feitiços (cada golpe de um cajado, de um cetro ou de uma gema de feitiço, com todo o seu dano) ou dano ao longo do tempo (tiques de enfermidades, sangramento e solo, o dano ao longo do tempo das habilidades); sem nenhum dos dois, bebe qualquer dano. Assim, «+0.5% de roubo de vida com dano físico de ataque» bebe só a parte física dos ataques, «+0.5% de roubo de vida com dano de feitiços» todo o dano dos feitiços e nada dos ataques, «+1% de roubo de eitr com dano de fogo» o fogo de qualquer coisa. Cada golpe ou tique inicia seu próprio roubo, que restaura 2% do máximo por segundo até devolver sua parte; todo o roubo de um recurso junto restaura no máximo 20% por segundo, e um recurso cheio encerra seu roubo; vida cheia encerra o roubo de vida. Cortar, minerar, espinhos, ecos e golpes fantasma não roubam, nem os golpes extras somados ao golpe próprio de um ataque (golpes, réplicas sísmicas, ondas de lâmina).

### Light armour (*Armadura leve*) — `light-armour`
Armaduras e escudos cuja receita usa peles, couro, osso, penas, linha de linho ou juta recebem os bônus de Curtidor. Uma receita que também usa metal conta para as duas profissões.

### Lightning damage (*Dano de relâmpago*) — `lightning-damage`
Dano elemental cujos golpes acumulam condutividade no alvo e podem lhe causar choque. Um alvo em choque recebe mais dano e acumula desequilíbrio mais rápido por alguns segundos.

### Limit (*Limite*) — `limit`
A quantidade máxima de um efeito nomeado que pode existir ao mesmo tempo. Um bônus de limite que nomeia um efeito altera só esse efeito; um bônus que não nomeia nenhum se soma a toda habilidade e objeto criado com limite e ao Combo, mas não às maldições: elas usam apenas seu próprio limite de maldições.

### Linen thread (*Fio de linho*) — `linen-thread`
Fio fiado a partir de linho na roda de fiar.

### Allied adrenaline (*Adrenalina aliada*) — `linked-adrenaline`
As ações originais dos aliados vinculados que geram adrenalina também concedem adrenalina ao portador. Os aliados mantêm seu próprio ganho. Os ganhos transferidos não podem ser repassados; seu multiplicador é separado dos outros efeitos de vínculo.

### Loaded bolts (*Virotes carregados*) — `loaded-bolts`
Os virotes carregados definem quantos disparos uma recarga da besta dá. Os virotes carregados fixos e os projéteis adicionais somam ao virote base; depois os aumentos e multiplicadores se aplicam à soma toda. Nunca disparam virotes extras por disparo.

### Low and full (*Baixo e cheio*) — `low-and-full`
Por padrão, um recurso está baixo abaixo de 35% do máximo e cheio a partir de 99%. Um modificador que define o limiar de vida baixa considera a vida baixa nesse limiar ou abaixo. O mesmo limiar vale para as suas condições e para efeitos que verificam a vida do alvo.

### Magazine shots (*Disparos do carregador*) — `magazine-position`
O primeiro disparo é o primeiro virote lançado após uma recarga completa. Poupar esse virote não renova seu bônus. O último disparo carregado ocorre com apenas um virote carregado restante. Essas propriedades permanecem até o impacto; um carregador de um virote tem ambas. A recarga por esquiva mantém os custos, a velocidade e a chance de recarga instantânea.

### Runecarver equipment (*Equipamento de entalhador de runas*) — `magic-equipment`
Equipamento cuja receita usa eitr refinado pertence ao futuro Entalhador de runas. Ingredientes de metal ou pele também o vinculam às profissões correspondentes; dano elemental e habilidades de arma não determinam a profissão.

### Manual — `manual`
Feito pelo próprio comando do jogador: o golpe ou o disparo de uma arma (ataque manual), o lançamento de um feitiço (lançamento manual), um rolamento de esquiva. O que um efeito dispara não é manual: feitiços em eco e ativados, golpes fantasma, réplicas, dano ao longo do tempo, espinhos, lacaios e balistas.

### Map marks (*Marcadores do mapa*) — `map-marks`
Maestrias de visão marcam objetos aptos dentro do raio de revelação do mapa no mapa e no minimapa. As marcas temporárias somem quando o objeto sai do alcance ou deixa de ser apto.

### Map reveal (*Revelação do mapa*) — `map-reveal`
O raio ao redor do personagem em que o mapa se revela durante a exploração.

### Mass gathering (*Coleta em massa*) — `mass-pickup`
Uma interação recolhe plantas e itens correspondentes por perto, a no máximo 8 m. Cada planta recolhida testa seu rendimento adicional separadamente.

### Mastery (*Maestria*) — `mastery`
Cada instância alcançada escolhe uma opção ainda não selecionada da lista compartilhada. A opção concede efeito uma vez; opções explicitamente repetíveis são exceção.

### Energy (*Energia*) — `meta-energy`
Uma meta-gema (um ativador do tabuleiro de habilidades) acumula energia no seu evento - cada ataque que acerta, um acerto crítico, um bloqueio, um aparo, o abate de um inimigo em chamas ou sangrando, uma ignição, um choque ou um congelamento que você aplica a um inimigo - segundo seu próprio ganho, uma vez por golpe (cada golpe de arma, cada volta de um giro ou pulso de um golpe é um golpe; um golpe que atinge vários inimigos de uma vez conta uma vez); as linhas de aumento de ganho de energia e seus suportes o elevam. Cheia, ela ativa um feitiço ao seu lado, um por vez, e esse feitiço paga seu próprio custo em eitr, alterado pelas linhas de custo de eitr das habilidades acionadas; com pouco eitr nada é ativado e a energia espera cheia. Uma chance de não gastar energia a mantém cheia após uma ativação. A meta-gema reserva os custos de eitr dos feitiços ao seu lado. Os feitiços ativados levam a etiqueta Acionado e funcionam com qualquer arma, tirando seus próprios tipos de dano da arma cujo golpe os ativou. Sua energia aparece como uma barra na casa dela no tabuleiro e sob o ícone do seu estado. Depois de uma ativação, ela recarrega durante seu tempo de recarga, encurtado pela velocidade de recuperação das recargas; uma gema cheia espera por ele. Um feitiço que não pode funcionar agora - sem cadáver ou sem alvo para ele, ou com seu próprio bônus ainda ativo - é pulado: não gasta nem a energia nem eitr. Uma gema de Meta-feitiço (Castigo) tem energia própria, sem limite, e a gasta como energia consumida; os suportes e as linhas de energia das meta-gemas a alcançam.

### Smith equipment (*Equipamento de ferreiro*) — `metal-equipment`
Equipamento cuja receita usa metais, peças metálicas, pedra, sílex ou obsidiana recebe os bônus de Ferreiro. Receitas mistas também recebem os bônus aplicáveis das outras profissões cujos materiais usam.

### Meta-Spell (*Meta-feitiço*) — `meta-spell`
Etiqueta das gemas de habilidade com energia própria, Castigo a primeira. Seu próprio evento (no Castigo, cada golpe ou impacto de um cetro arremessado) soma seu ganho de energia, aumentado pelos atributos de ganho de energia e pelos suportes das meta-gemas; a energia guardada não tem limite. Cada ativação lança a habilidade e consome a energia em passos inteiros do seu passo de consumo; o resto é mantido. O que uma ativação consome é sua energia consumida, lida pelos atributos «por cada N de energia consumida». Uma chance de não gastar energia mantém a energia consumida. Sem tempo de recarga.

### Strength (*Força*) — `might`
{attr.might} Contribui para multiplicador de habilidade das armas dependentes de Força.

### Minions (*Lacaios*) — `minions`
Criaturas invocadas limitadas pela distância ao dono. Ataques usam dano de lacaio separado de dano geral e de mascote. As criaturas invocadas por uma gema desaparecem quando a gema sai do tabuleiro; as da gema de um item, também quando o item não está nem nas mãos nem nos espaços 1-3 da barra rápida: guardar a arma ou pegar outra as mantém. O Enxame de Sangue Menor reserva vigor por mosquito.

### Missing health (*Vida ausente*) — `missing-health`
Diferença entre vida máxima e atual. Restaurar parte da vida ausente usa essa diferença no impacto e não restaura nada com vida cheia.

### Mistlands (*Terras Nebulosas*) — `mistlands`
Bioma avançado coberto de névoa. Seu nível de bioma regula experiência local.

### Mountains (*Montanhas*) — `mountain`
Bioma de Montanhas. Normalmente exige proteção de congelamento; seu nível regula experiência local.

### Mountain Bell (*Sino da Montanha*) — `mountain-bell`
Tags: habilidade, constructo, área, dano, acúmulo. Uma gema de habilidade que o cetro único Sino Sob a Montanha concede: funciona no tabuleiro de habilidades enquanto esse cetro estiver nas suas mãos. Segure a habilidade para ver o local e o eitr que ela vai reservar; solte para chamar o Sino: ele cai do céu no chão à sua frente, a até 14 m, e sua queda não fere ninguém. Um local ruim ou eitr insuficiente recusa o chamado e não custa nada. Recarga de 8 s, a mesma para todos os cetros deste personagem. Ele fica de pé por {bell.now-life} s (base 20), sua onda alcança {bell.now-radius} m (base 4), e você mantém até {bell.now-limit}: um novo Sino no limite substitui o seu mais antigo. Cada Sino reserva {bell.now-reserve} de eitr ({bell.now-share} do máximo) até ir embora ou você morrer. Ele fica de pé o tempo todo, seja o que for que você segure: guarde o cetro e golpeie-o com qualquer arma. Todo acerto de arma nele, seu ou de um aliado, disparos incluídos, o faz soar: uma onda transmite {bell.now-relay} desse acerto a cada inimigo ao redor, tanto o dano quanto cada acúmulo. Crítico, roubo e abates pertencem a quem golpeou; defesa, resistências e condições são do próprio inimigo. Acertos inimigos, dano ao longo do tempo e outras ondas não o fazem soar. Golpeá-lo não é acertar um inimigo: o golpe em si não dá nenhuma recompensa ao acertar. Escala com: nível da gema (a parte que cada toque transmite), área de efeito (aumenta a área, então o raio cresce como sua raiz quadrada), duração dos efeitos, linhas de constructo e de Sino, eficiência de reserva de eitr; a onda, com o dano, o acúmulo e o dano de área de quem golpeou.

### Movement skills (*Habilidades de movimento*) — `movement-skills`
Gemas de habilidade que movem você, todas com a etiqueta e o chip Movimento: as linhas de alcance e de recarga das habilidades de movimento alcançam todas. Passo Relâmpago, Deslize Gélido, Corrida de Brasas, Troca de Ossos e Corrente Ascendente (como Voo do Corvo) são feitiços: custam eitr ({gem.tech-lightning-step.cost}, {gem.tech-frost-glide.cost}, {gem.tech-ember-rush.cost}, {gem.tech-bone-swap.cost}, {gem.tech-updraft.cost}), e ao lado de uma meta-gema são ativados com qualquer arma - até o ponto mirado, para a frente, para cima no lugar ou até o lacaio mais próximo da mira. Mergulho na Terra e Virote-Gancho são ataques e custam vigor. Passo Relâmpago (cajados de relâmpago) - um lampejo até um ponto visível a até {gem.tech-lightning-step.range} m, atingindo os inimigos nas duas pontas; Deslize Gélido (cajados de gelo) - um deslize de {gem.tech-frost-glide.length} m sobre uma faixa de gelo que resfria; Corrente Ascendente (arcos, bestas) - uma rajada joga você {gem.tech-updraft.height} m para cima e você cai devagar para atirar; Corrida de Brasas (tocha) - {gem.tech-ember-rush.duration} s de corrida rápida que custa muito menos vigor, deixando chamas; Troca de Ossos (cajados de invocação) - você e um lacaio trocam de lugar. Mergulho na Terra (clavas de duas mãos) - você viaja sob a terra até {gem.tech-earth-dive.range} m e irrompe; Virote-Gancho (bestas) - um virote numa corda puxa você para onde acerta, ou apenas atinge um inimigo.

### Movement speed (*Velocidade de movimento*) — `movement-speed`
Correr mais rápido custa mais vigor: cada 1% de velocidade de movimento acima do normal adiciona 3.333333% ao vigor gasto na corrida. Reduções do custo de corrida também atuam contra esse custo extra: em qualquer velocidade, a corrida pode cair para 15% do custo normal, mas quanto mais rápida a build, mais redução isso exige. A habilidade Corrida e a lentidão da armadura não contam.

### Murder (*Bando Negro*) — `murder`
Gema de aura dos corvos: reserva eitr e não gasta nenhum corvo. Cada corvo que circula acima de você te dá {gem.aura-murder.armour} de armadura, {gem.aura-murder.regen} de aumento na regeneração de eitr e {gem.aura-murder.run} de aumento na velocidade de movimento. Os corvos circulando comem os cadáveres a {gem.aura-murder.radius} m de você, um cadáver por corvo a cada {gem.aura-murder.every} s: cada um te cura {gem.aura-murder.life} da sua vida máxima, o dobro se morreu Bicado, e é consumido - nenhum feitiço de cadáveres pode usá-lo depois.

### Nearby chests (*Baús próximos*) — `nearby-chests`
Permite ações compatíveis usarem materiais de contêineres próximos acessíveis. A ação define centro e alcance; exclui os que não podem ser abertos.

### Nearby kill (*Abate próximo*) — `nearby-kill`
Um inimigo morre a até 10 m de você, e o abate é seu: seu próprio golpe ou dano ao longo do tempo, ou um dos seus lacaios, seu companheiro, seus mascotes ou suas balistas. Ao contrário dos efeitos ao abater, abates das suas criaturas contam.

### Tanner equipment (*Equipamento de curtidor*) — `nonmetal-equipment`
Equipamento cuja receita usa peles, couro, osso, penas, linha de linho ou juta recebe os bônus de Curtidor. Receitas mistas também recebem os bônus aplicáveis das outras profissões cujos materiais usam.

### Nourishment (*Nutrição*) — `nourishment`
Vida, vigor e eitr da comida. Bônus culinários ficam no item após transferência; duração é separada.

### Oils (*Óleos*) — `oil`
Adiciona dano elemental extra aos golpes da arma por tempo limitado. Uma arma tem um óleo por vez; um óleo novo substitui o anterior. Espadas, facas, machados, picaretas, lanças e armas de haste aceitam óleos; clavas, cajados e punhos exigem uma maestria, e as outras armas, arcos e bestas incluídos, não podem receber óleo.

### Oil potency (*Potência dos óleos*) — `oil-strength`
Fortalece dano elemental adicional do óleo. O bônus do cervejeiro fica na garrafa e depois na arma, independentemente do dono atual.

### One-handed weapons (*Armas de uma mão*) — `one-handed`
Uma arma que deixa a outra mão livre para um escudo. Ataques desarmados contam como de uma mão enquanto um escudo está equipado. Uma arma de uma mão usada em par com uma arma na outra mão conta, no corpo a corpo, apenas como arma dupla.

### Onslaught (*Investida*) — `onslaught`
Efeito temporário ganho por teste bem-sucedido ao matar. Melhora ataques, feitiços, movimento e regeneração de vigor; sua potência fortalece esses efeitos.

### Outgoing damage calculation (*Cálculo do dano causado*) — `outgoing-damage`
Composição do dano de um golpe: dano base, dano fixo, conversão e dano adicional, aumentos de dano, multiplicadores finais e, por fim, o acerto crítico, a camada do alvo e as resistências do alvo.

### Overflowing chance (*Chance transbordante*) — `overflow-chance`
Uma chance sem limite de 100%. Cada 100% completos concedem um extra garantido, e o restante é a chance de mais um: com 150%, um é garantido e há 50% de chance de um segundo.

### Own (*Propriedade*) — `own`
Identifica personagem que fabricou, plantou, carregou ou iniciou objeto ou ação. Registro fica no objeto e permite efeitos do dono em interações de outros jogadores.

### Own ship (*Navio próprio*) — `own-ship`
Um navio construído por este personagem. Os bônus perto dele aplicam-se ao nadar junto a ele.

### Parry (*Desviar*) — `parry`
Bloqueio imediatamente antes do impacto. Usa o bônus de aparo do escudo e pode desequilibrar o atacante. O aparo também gasta vigor.

### Adrenaline for a parry (*Adrenalina por aparar*) — `parry-adrenaline`
Aparo bem-sucedido enche a barra de adrenalina do jogo. Limite, perda e efeitos de barra cheia dependem de equipamento e regras do jogo.

### Block and Parry Response (*Resposta de Bloqueio e Desvio*) — `parry-reply`
Devolve parte do golpe bloqueado ou aparado ao atacante, separado de espinhos. Outros bônus de aparo fortalecem ataque ou feitiço seguinte, ou afetam inimigos próximos.

### Pecked (*Bicado*) — `pecked`
A enfermidade própria dos corvos. Cada golpe de corvo põe uma carga no alvo, até 10, durante 4 s; as cargas aparecem sobre o inimigo como pequenas marcas, uma por carga; cada carga dá aos golpes de corvo 3% de chance de acerto crítico contra ele. Com todas as cargas postas, o próximo acerto crítico de corvo consome todas e acrescenta 1 ao seu multiplicador crítico. Nós de classe podem fazê-lo durar mais, deixar seus próprios golpes usá-lo e arrancá-lo, levar um arranque aos inimigos ao redor do alvo e dar aos seus golpes chance e multiplicador críticos por cada carga no alvo.

### Bonus from another stat (*Bônus por outro atributo*) — `per-stat-affix`
Um bônus que cresce com outro atributo ou recurso em etapas inteiras. Etapas incompletas não dão bônus adicional, exceto as fontes contadas em frações: cargas de Descansado, vida ausente, adrenalina além do máximo e eitr reservado.

### Pets (*Mascotes*) — `pets`
Criaturas domesticadas agindo sozinhas. Ataques usam dano de mascote separado do dano geral do dono.

### Endless Apparition (*Aparição sem fim*) — `phantom-recursion`
Golpes fantasma podem gerar outros golpes fantasma. Cada geração sucessiva multiplica sua chance de ativação pelo fator indicado; a penalidade global separada à chance de golpes fantasma também se aplica. Cada novo golpe fantasma procura seu alvo a até 6 m do inimigo atingido pelo anterior.

### Phantom socket (*Engaste fantasma*) — `phantom-socket`
Um engaste além do limite do item, aberto pelo Glifo do vazio. O glifo abre o primeiro com 25% de chance; cada engaste fantasma que o item já tem divide a chance por 3: o segundo, {=runic.void.chance * 100 / runic.void.falloff}%; o terceiro, {=runic.void.chance * 100 / runic.void.falloff / runic.void.falloff}%. Uma tentativa que falha gasta o glifo mesmo assim. Aceita o mesmo que um normal e permanece com punções, reforjas e reparos.

### Phantom Strikes (*Golpes fantasma*) — `phantom-strikes`
Um acerto de ataque corpo a corpo pode causar um golpe fantasma contra um inimigo próximo aleatório, incluindo o alvo original. Só conta o golpe da própria arma: projéteis, feitiços e golpes em área como o raio do Castigo de um cetro não contam. Causa 24% do dano calculado do acerto original antes das defesas do alvo. Os modificadores de dano não são aplicados de novo, e ele não ativa efeitos ao acertar. Ele rola seu próprio acerto crítico com a chance e o dano de acerto crítico do acerto original mais os de golpes fantasma. Não acumula enfermidades, e acumula 50% do desequilíbrio do acerto original, aumentado pelo acúmulo de desequilíbrio para golpes fantasma. Cada 100% completo de chance garante um golpe fantasma; o restante rola por mais um. Só Aparição sem fim permite que golpes fantasma ativem mais golpes fantasma.

### Physical damage (*Dano físico*) — `physical`
Abrange dano cortante, perfurante e contundente. Cada tipo tem sua própria enfermidade; o dano convertido continua se beneficiando também dos bônus do tipo original, enquanto as resistências e as enfermidades seguem o novo tipo.

### Pickaxes (*Picaretas*) — `pickaxe`
Ferramenta de mineração capaz de atacar criaturas. Contra elas, dano de mineração se torna perfurante.

### Pickaxe damage (*Danos à picareta*) — `pickaxe-damage`
Dano de mineração se torna perfurante contra criaturas. Bônus de arma afetam ambos usos, mas contra minério só mineração.

### Pickaxe swing speed (*Velocidade de giro da picareta*) — `pickaxe-work-speed`
Acelera golpes de picareta ao minerar. O ritmo persiste brevemente após atingir minério ou pedra; as demais condições também são necessárias.

### Pierce damage (*Dano perfurante*) — `pierce`
Dano físico capaz de aplicar empalamento. Cada empalamento aumenta dano físico recebido pelo alvo.

### Pitch Grenade (*Granada de Breu*) — `pitch-grenade`
Gema de ataque para bestas: um frasco de breu lançado com o braço da besta, sem gastar virote. Onde cai fica uma mancha de piche de {gem.tech-pitch-grenade.radius} m por {gem.tech-pitch-grenade.seconds} s que cobre de piche os inimigos que estão nela (o piche do jogo: mais lentos). O fogo que chega à mancha - um golpe de fogo em alguém dentro dela, um projétil ou uma explosão de fogo - a incendeia: solo em chamas por {gem.tech-pitch-grenade.burn} s, fogo por segundo no valor de {gem.tech-pitch-grenade.share} do dano do frasco.

### Plains (*Planícies*) — `plains`
Bioma de Planícies. Seu nível de bioma regula experiência local.

### Poison (*Envenenamento*) — `poison`
O dano de veneno pode envenenar por chance (0 de base), e cada 100% completo de chance acrescenta um envenenamento garantido. Cada envenenamento causa por segundo 15% do dano de veneno de seu golpe durante 4 s, com seu próprio tempo; um jogador mantém até 3 em um alvo, o limite de envenenamentos aumenta isso, e um novo substitui o mais fraco se for mais forte. O veneno não é dano elemental.

### Poison damage (*Dano de veneno*) — `poison-damage`
Pode envenenar por chance. É separado do dano elemental e do dano periódico de envenenamento.

### Poisoned Ground (*Solo envenenado*) — `poisoned-ground`
Causa dano de veneno ao longo do tempo e acumula envenenamento pelo seu próprio canal de enfermidade. O veneno é um tipo de dano próprio. Solo idêntico sobreposto não se acumula.

### Polearms (*Armas de haste*) — `polearm`
Tem ataque de estocada e um segundo ataque de varredura. Os bônus de arma de haste afetam ambos.

### Polevault (*Salto com vara*) — `polevault`
Gema de ataque para armas de haste: lança o portador até o ponto mirado a até {gem.tech-polevault.range} m, e ele aterrissa com a varredura em círculo completo da arma de haste por {gem.tech-polevault.share} do seu dano. Um anel brilha no chão no ponto de pouso. As linhas de alcance alongam o salto; os inimigos desequilibrados sofrem mais com o pouso.

### Ore through portals (*Minério pelos portais*) — `portal-ore`
Permite minério e barras, incluindo minérios rúnicos e suas ligas, por portais após derrotar o chefe exigido. Consome a parte configurada do metal; cada metal tem seu próprio requisito.

### Potential (*Potencial*) — `potential`
O orçamento de artesanato rúnico de um item: {potential.max} em todo equipamento comum. Cada ação rúnica custa {potential.action} mais o custo dos seus glifos (ligas não custam potencial); um crítico custa metade. Em zero o item continua funcionando, mas o artesanato rúnico fecha. Reparar ou melhorar na bancada não o restaura. Joias base também têm potencial. A propriedade «potencial do item aumentado» eleva o máximo; o item lembra o que gastou, então uma nova rolagem só devolve potencial se sair acima do valor com que foi gasto.

### Potion Power (*Poder da poção*) — `potion-strength`
Fortalece as poções feitas pelo alquimista. Uma criatura engarrafada, como a Geada engarrafada, recebe em vez disso o poder de poção do personagem que a liberta: sua vida, dano e tempo de vida crescem nessa proporção. Não afeta hidroméis nem óleos.

### Prescience (*Presciência*) — `prescience`
{attr.prescience} Presciência também contribui para o multiplicador de habilidade das armas que governa.

### Talent turned off (*Talento desativado*) — `prof:off`
Desativado pelo administrador do servidor. Não pode ser escolhido e não concede efeitos enquanto estiver desativado.

### Profession progression (*Progressão de profissão*) — `profession-progress`
A árvore de artesanato não tem névoa nem áreas a abrir: os nós de todas as profissões ficam visíveis desde o início. Um nó é pego por um ponto de artesanato assim que uma estrada de nós pegos a partir do centro chega até ele; a opção de um nó de maestria custa um segundo ponto.

### Profession task (*Tarefa de profissão*) — `profession-task`
Cada ofício tem tantas tarefas quanto custa sua próxima área. Só são dadas tarefas possíveis no progresso atual, e elas crescem com o nível do ofício. Uma tarefa concluída fica marcada até o conjunto terminar; uma tarefa por dia pode ser trocada.

### Tanning work (*Trabalho de armeiro*) — `profession-work-armorer`
Fabrique, melhore e recicle equipamento de curtidor e fie linha de linho. A produção de linha concede experiência ao jogador que colocou o linho: integral nas primeiras 60 linhas por hora, um quinto dela além disso.

### Beekeeping work (*Apicultura*) — `profession-work-beekeeper`
Extraia mel das colmeias. A experiência pertence a quem construiu a colmeia; a coleta intensiva de mel tem rendimento decrescente.

### Brewing work (*Produção de bebidas*) — `profession-work-brewer`
Recolha lotes de fermentação concluídos e fabrique óleos. A experiência de fermentação pertence a quem iniciou o lote.

### Building work (*Trabalho de construção*) — `profession-work-builder`
Construa peças novas que permaneçam por dez minutos, repare danos estruturais não causados por jogadores ou criaturas domesticadas e desmonte ruínas do mundo. Reconstruir com materiais recuperados não concede experiência de construção novamente.

### Cooking work (*Trabalho de cozinha*) — `profession-work-cook`
Prepare receitas ou recolha comida cozida e não queimada de uma estação de cozinha. A experiência da estação pertence a quem colocou a comida crua.

### Delving work (*Busca de tesouros*) — `profession-work-delver`
A experiência de exploração de masmorras vem de abrir baús do mundo pela primeira vez, de recolher os itens liberados pelos recursos interativos das masmorras e de tirar saque dos baús das masmorras. Reabrir um baú não concede experiência de novo.

### Farming work (*Trabalho agrícola*) — `profession-work-farmer`
Colha culturas maduras e plantas de sementes que você plantou. Plantar por si só e colher culturas de outro jogador não concede experiência agrícola.

### Fishing work (*Trabalho de pesca*) — `profession-work-fisher`
O trabalho de pesca é pegar peixes com uma vara de pesca; um peixe fora da água que nunca foi pescado também conta quando recolhido à mão. Cada peixe conta uma vez: um peixe pescado que é largado e recolhido de novo não concede experiência de pesca.

### Foraging work (*Coleta*) — `profession-work-forager`
O trabalho de coleta é recolher tudo o que cresce ou está solto na natureza: frutas silvestres, cogumelos, cardos e dentes-de-leão, além de galhos, pedras e sílex. Culturas plantadas e coletas dentro de masmorras não contam como coleta.

### Animal husbandry (*Criação de animais*) — `profession-work-herder`
Domestique animais, crie seus filhotes até a idade adulta e alimente animais domesticados famintos. A experiência pertence ao criador registrado; a alimentação repetida tem limites.

### Hunting work (*Trabalho de caça*) — `profession-work-hunter`
Mate javalis, cervos, necks, lobos, ursos, lox, lebres, asksvin, galinhas, gaivotas, corvos, morcegos, dracos, voltures, serpentes ou bonemaws selvagens. Outras criaturas, animais domesticados e os guardiões de um monólito rúnico não concedem experiência de caça.

### Mining work (*Trabalho de mineração*) — `profession-work-miner`
Destrua blocos mineráveis de minério ou pedra. Golpes sem destruir o bloco não concedem experiência de profissão.

### Exploration work (*Exploração*) — `profession-work-pathfinder`
A experiência de exploração vem de viajar a pé; voar e planar também contam, nadar não. Passar repetidamente por terreno visitado recentemente concede menos experiência; teletransporte e viagens como passageiro não contam.

### Shipwright work (*Trabalho naval*) — `profession-work-shipwright`
Percorra distâncias ao leme e construa barcos. Construir barcos concede experiência apenas uma vez por etapa atual da profissão.

### Smithing work (*Trabalho de forja*) — `profession-work-smith`
Fabricar e melhorar equipamento de ferreiro, reparar por completo equipamento de ferreiro quebrado e fundir barras de metal contam como trabalho de ferreiro. A experiência de fundição pertence ao jogador que colocou o minério; além de 60 barras por hora, cada barra seguinte dá um quinto dela.

### Woodcutting work (*Trabalho de lenhador*) — `profession-work-woodcutter`
Derrube árvores. Cada árvore concede experiência uma só vez; cortar seus troncos caídos não concede experiência.

### Projectiles (*Projéteis*) — `proj`
Um ataque que percorre o mundo antes do impacto. A perfuração atravessa alvos, o encadeamento procura outro inimigo e o ricochete em superfícies reflete o projétil com dano reduzido. O aumento do dano de projéteis entra na mesma soma que todos os outros aumentos de dano. Um disparo de arco ou besta tem duas partes: o dano de projéteis e de flechas (ou virotes) aumenta só a flecha ou o virote; o dano de arcos, bestas, armas de disparo e armas de duas mãos aumenta só a própria arma; todo o resto aumenta o disparo inteiro. Os projéteis adicionais que não são etéreos custam cada um tanto vigor ou eitr quanto o principal, exceto no Cajado de tempestade, que paga uma vez por toda a rajada; se não houver o suficiente, um projétil extra não sai junto. Projéteis adicionais e etéreos não concedem adrenalina ao acertar ou desequilibrar.

### Projectile bounce (*Rebote de projétil*) — `projectile-bounce`
Reflete um projétil depois que ele atinge uma superfície. Cada ricochete reduz o dano seguinte; o ricochete de bomba tem seu próprio comportamento de explosão.

### Projectile pierce (*Perfuração de projétil*) — `projectile-pierce`
Permite que projéteis compatíveis - virotes de besta, armas arremessadas e habilidades de projétil - atravessem um alvo e continuem voando. Cada perfuração disponível permite atravessar mais um alvo.

### Projectile volleys (*Salvas de projéteis*) — `projectile-volleys`
Os arcos espalham flechas adicionais ao redor do disparo mirado. As bestas convertem os projéteis adicionais em disparos carregados do carregador. Perfuração, cadeia e ricochete continuam cada projétil separadamente e não gastam outro disparo carregado. Uma salva atinge um inimigo uma vez: as explosões e áreas que seus projéteis deixam atingem cada inimigo uma vez por salva, e os projéteis seguintes de um feitiço atravessam um inimigo que sua salva já atingiu. Flechas, virotes e armas arremessadas podem todos atingir um inimigo diretamente. A passiva fundamental Rajada concentrada suspende a regra.

### Provocation (*Provocação*) — `provoke`
Força inimigo a atacar provocador por prazo após último golpe provocante. Termina antes se ele morrer ou se afastar demais.

### Quake (*Terremoto*) — `quake`
Gema de ataque para maças: uma pancada no chão cuja réplica sempre vem, {gem.tech-quake.delay} s depois, {gem.tech-quake.size} vezes mais larga, por {gem.tech-quake.aftershock} do dano da arma (a pancada em si causa {gem.tech-quake.slam}). As linhas de chance de réplica transbordam em uma segunda réplica, nunca mais de duas. Um anel no chão mostra onde ela cai; os aliados o veem mais fraco.

### Item quality (*Qualidade do item*) — `quality`
Nível de melhoria do item. Melhora propriedades compatíveis e exige nível de estação adequado, salvo maestria que amplie o limite.

### Profession tracking (*Acompanhamento de profissão*) — `quest-follow`
Acompanhar um ofício mostra as suas tarefas na tela sob o nome dele, com uma caixa de seleção em cada uma. Novas tarefas continuam acompanhadas até o ofício deixar de ser acompanhado.

### Rage (*Fúria*) — `rage`
Um recurso que só os ganhos de fúria acumulam. Cada ponto dá 1% a mais de dano de ataque; os feitiços não se beneficiam. O máximo base é 30. Os ganhos por acertar, receber golpes e bloquear ocorrem no máximo uma vez a cada 50% s. Após 4 s sem ganhar fúria nem sofrer dano, ela cai 5 por segundo.

### Rage Whirl (*Turbilhão de fúria*) — `rage-whirl`
Gema de ataque para machados emparelhados ou de duas mãos: o giro da arma gasta toda a fúria e deixa um vórtice no lugar por 2 s. A cada 40% s atinge todo inimigo a 3 m (+4% m por fúria gasta) com o golpe do ataque mais 4% do dano da arma por fúria gasta. As linhas de duração sobre a habilidade o alongam, as de área o alargam; os golpes são de área. Sem fúria é um vórtice simples.

### Rapid Thrusts (*Rajada de estocadas*) — `rapid-thrusts`
Gema de ataque para lanças: enquanto você segura, uma série de {gem.tech-rapid-thrusts.count} estocadas rápidas a ×{gem.tech-rapid-thrusts.speed} de velocidade, cada uma por {gem.tech-rapid-thrusts.share} do dano da lança e {gem.tech-rapid-thrusts.cost} da sua estamina. A última vai a ×{gem.tech-rapid-thrusts.last-speed}, causa {gem.tech-rapid-thrusts.final}, explode a {gem.tech-rapid-thrusts.burst} m do alvo e o empala com certeza. As linhas de limite de combo nesta habilidade adicionam estocadas; os golpes são canalizados. Soltar encerra a série.

### Rarity (*Raridade*) — `rarity`
Itens: os comuns não têm afixos aleatórios. Os mágicos têm 1–2 afixos: no máximo 1 prefixo e 1 sufixo. Os raros têm 3–6 afixos: no máximo 3 prefixos e 3 sufixos; berloques e joias raros têm 3–4, no máximo 2 prefixos e 2 sufixos. As propriedades implícitas não contam para estes limites. Os itens únicos e lendários têm propriedades e regras próprias. Criaturas: sem estrelas são comuns, com 1–2 estrelas mágicas, com 3–4 raras e com 5 ou mais únicas. Cada estrela concede um modificador e aumenta a vida, o dano e o saque.

### Raven Flight (*Voo do corvo*) — `raven-flight`
Gema de feitiço para qualquer arma ou mãos nuas: segure-a para mirar, solte e seu corpo explode em um bando de corvos que voa até {gem.tech-raven-flight.range} m até o ponto mirado em {gem.tech-raven-flight.time} s; o alcance cresce com a velocidade de voo dos corvos. Paredes param o bando; em voo você não pode ser alvo nem atingido, mas o dano ao longo do tempo continua. Onde você pousa, cada corvo que circula acima de você, no máximo 10, bica cada inimigo a {gem.tech-raven-flight.radius} m por {gem.tech-raven-flight.peck} de todo o dano da arma, causado como dano físico - cada bicada é um golpe de corvo e uma carga de Bicado; o voo não gasta nenhum corvo. Custa {gem.tech-raven-flight.cost} de eitr e {gem.tech-raven-flight.stamina} de vigor e descansa {gem.tech-raven-flight.rest} s; o nível da gema e a recuperação das habilidades de movimento encurtam o descanso. Ao lado de uma meta-gema, o feitiço é ativado por ela em vez disso - o eitr é pago pela meta-gema, o vigor e o descanso continuam dele - e voa até o ponto mirado.

### Ravens (*Corvos*) — `ravens`
Um corvo é ao mesmo tempo um projétil e um lacaio: as linhas de projéteis e de lacaios aumentam seu dano. A velocidade de voo dos corvos é velocidade de projétil: as linhas de velocidade de projétil também aceleram os corvos. Um nó de classe pode fazer os bônus de velocidade de voo dos corvos aumentarem também o dano dos corvos. A Sombra do Corvo e a primeira habilidade de corvos equipada concedem 4 corvos cada uma. As demais habilidades de corvos compartilham o mesmo bando. +2 corvos para cada 1 de limite; os corvos livres voam em círculo sobre você, um corvo gasto parte e volta conforme sua velocidade de voo. Os golpes de corvo causam 3% de dano aumentado por cada corvo voando em círculo, até 30%. Os corvos não têm vida: nada pode matá-los. Um corvo que volta voa baixo, sobe perto de você e atinge cada inimigo no caminho uma vez, com 50% do seu golpe. O Manto de Penas envia os corvos a pelo menos 176 m. A Tempestade de Corvos os envia a pelo menos {gem.spell-raven-storm.sortie} m. Cada corvo volta do ponto onde seu projétil termina o voo.

### Ravens' Nest (*Ninho dos corvos*) — `ravens-nest`
O ninho dos corvos é colocado a partir do nó de classe dele: clique no nó e depois no lugar da árvore onde o ninho deve ficar; até aplicar, outro clique o muda de lugar e cancelar remove os dois. Dentro do círculo os nós adormecem e não dão nada, com uma pena escura sobre cada um, e os notáveis de maestria viram engastes de joias cujas joias são mais fortes; joias únicas não vão para lá. Inícios, nós de viagem e portais ficam como estão. Depois de aplicado, o ninho fica: para mudá-lo de lugar, devolva o nó dele, o que não é possível enquanto houver joias nos engastes. Os dois Votos do Espelho cabem nesses encaixes. O ninho aumenta o efeito de seus modificadores explícitos.

### Raven spells (*Feitiços dos corvos*) — `raven-spells`
Gemas de feitiço dos corvos de Odin; seus golpes são golpes de corvo (cargas de Bicado, dano do bando). Marca de Muninn: Muninn pousa em um inimigo por {gem.spell-muninn-mark.duration} s; ele e os inimigos a {gem.spell-muninn-mark.radius} m dele ficam avistados - contornados e marcados no mapa para o seu grupo - e seus golpes contra inimigos avistados têm {gem.spell-muninn-mark.crit} de aumento na chance de golpe crítico. Muninn lembra de cada golpe de corvo que ele sofre e no fim devolve {gem.spell-muninn-mark.share} deles em um só golpe, {gem.spell-muninn-mark.per-charge} a mais por cada carga de Bicado sobre ele, e retira essas cargas. Tempestade de corvos: mirada em um inimigo, cada corvo que circula acima de você o bica a cada {gem.spell-raven-storm.every} s por {gem.spell-raven-storm.duration} s, e cada bicada atinge também os inimigos a {gem.spell-raven-storm.radius} m dele; mirada no chão, eles mergulham em fluxo sobre os inimigos ao redor do ponto; segurada, é lançada de novo e de novo. Cada bicada e cada mergulho gasta um corvo que circula acima de você - ele parte e volta na sua velocidade de voo - por isso mais corvos e um voo mais rápido dão mais bicadas. Manto de penas: por {gem.spell-feather-cloak.duration} s, um golpe que te atingiria gasta 4 corvos circulando em vez disso e erra; sem limite além dos corvos. Tempestade de Corvos usa todo o dano da arma, causado como dano físico: repartido como o dano físico da arma, perfurante se ela não tiver. Os suportes vinculados de dano emprestado podem adicionar outros tipos. O Manto de Penas envia os corvos a pelo menos 176 m e a Tempestade de Corvos a pelo menos {gem.spell-raven-storm.sortie} m.

### Raven's Veil (*Véu do corvo*) — `ravens-veil`
O Véu do corvo é uma camada de proteção no lugar do escudo rúnico: não tem máximo, não recarrega sozinho e se desvanece com o tempo. Seus afixos são fontes que o acumulam (ao golpear, ao ser atingido, ao bloquear, ao aparar, ao matar, por segundo), um limiar abaixo do qual ele não se desvanece e uma retenção que o faz se desvanecer mais devagar.  <b>Como cresce e se desvanece</b> • Por segundo: (30% × escudo rúnico fixo + 50% × recarga fixa do escudo rúnico) × (1 + aumento da recarga do escudo rúnico). • Limiar: 20% da vida máxima a cada 100% de recarga mais rápida do escudo rúnico (um atraso de recarga mais curto conta como tal), mais as linhas de limiar próprias do véu. Abaixo dele, o véu não se desvanece. • Retenção: cada 1% de escudo rúnico aumentado dá 1 de 1% de retenção, mais as linhas de retenção próprias do véu. • Desvanecimento: a cada segundo o véu perde 40% da parte acima do limiar, dividido por (1 + 50% × retenção). Ele se estabiliza onde o desvanecimento se iguala aos ganhos. • Exemplo: 300 de vida máxima e 60% de recarga mais rápida dão um limiar de 300 × 20% × 0.6 = {=300 * veil.threshold * 0.6}. Com 60% de escudo rúnico aumentado ({=60 * veil.retention-share}% de retenção), o véu acima do limiar se desvanece a um ritmo de 40% / (1 + 50% × {=0.6 * veil.retention-share}) = {=veil.decay / (1 + veil.retention-soft * 0.6 * veil.retention-share)} desse excedente por segundo, de modo que 100 acima do limiar perdem um pouco menos de {=100 * veil.decay / (1 + veil.retention-soft * 0.6 * veil.retention-share)} no primeiro segundo; o véu abaixo do limiar permanece. Por ponto de escudo rúnico fixo, um golpe inimigo concede 2 de véu, um bloqueio 150% e uma aparada 4. Os três compartilham uma recarga base de 1 s, reduzida pela velocidade de recuperação.

### Recall throw (*Arremesso com retorno*) — `recall-throw`
A habilidade arremessa a arma em linha reta, sem cair. Um machado voa através de todos os inimigos até se cravar no que o detém; uma clava cai do primeiro inimigo que acerta e quica no chão e nas paredes enquanto tiver quiques, e cada pouso é um golpe no chão. Além de 40 m ela cai. Enquanto não está na mão, segurar o bloqueio a chama de volta por 8 de eitr por segundo (canalização): na volta ela atinge de novo cada inimigo pelo caminho com {=throw.recall.damage * 100}% do dano do arremesso. Sem eitr ou soltando o bloqueio, ela cai onde está; um novo toque a chama de novo. Uma arma cravada ou caída volta sozinha à mão quando você se aproxima dela (3 m). Ela volta para a mão de onde foi arremessada e seu espaço na barra a espera; o dono a vê através das paredes, com a distância.

### Recently (*Recentemente*) — `recent`
Um evento é recente enquanto estiver na janela temporal compartilhada dos eventos recentes; um bônus com janela própria mostra seus segundos entre parênteses. Cada condição acompanha seu próprio evento indicado. Inimigos que atingiram o personagem recentemente são acompanhados separadamente, por 4 s após o golpe deles.

### Recovered Damage (*Dano recuperado*) — `recovered-damage`
Uma parcela do dano de um tipo de um golpe volta como vida ao longo de 4 s após o golpe. Linhas do mesmo tipo se somam, mas no máximo 40% de cada tipo volta, não importa quantos itens as tenham.

### Reeling speed (*Velocidade de recolhimento*) — `reeling`
Velocidade de recolher um peixe fisgado. Chance de mordida e custos de vigor da pesca são separados.

### Reflected Strikes (*Golpes refletidos*) — `reflected-strikes`
Um golpe refletido repete um acerto de ataque corpo a corpo no mesmo inimigo pouco depois, causando 60% do dano que um golpe completo causaria. Ele é reconstruído a partir da arma com todos os modificadores do jogador, rola seu próprio acerto crítico, acumula enfermidades e energia de gemas e ativa efeitos ao acertar. Um golpe refletido nunca causa outro golpe refletido. Um feitiço refletido repete o lançamento inteiro após 30% segundos. O dano de golpes refletidos aumenta apenas eles.

### Refund (*Reembolso*) — `refund`
Chance de a ação indicada não consumir nada. O teste é feito uma vez por uso da ação - uma receita fabricada, uma peça colocada, um disparo, uma pesca - e um sucesso preserva tudo o que esse uso consumiria; uma chance garantida sempre preserva. Uma oferenda em um altar de chefe é poupada com, no máximo, 30% de chance.

### Regrowth (*Rebrota*) — `regrowth`
Plantas selvagens recolhidas ficam disponíveis após prazo. Velocidade de regeneração encurta espera no mesmo local.

### Crossbow reload (*Recarga de besta*) — `reload`
A recarga enche o carregador das bestas. A chance de projétil adicional é rolada ao concluir a recarga. A velocidade de recarga encurta a recarga; a cadência da besta controla o intervalo entre disparos carregados. Cancelar uma recarga não dá disparos carregados.

### Rending Line (*Fenda*) — `rending-line`
Gema de ataque para maças e picaretas: o ataque envia uma crista de rocha {gem.tech-rending-line.length} m à frente pelo chão, atingindo uma vez tudo na linha por {gem.tech-rending-line.ridge} do dano da arma; onde termina, explode por {gem.tech-rending-line.burst} em {gem.tech-rending-line.radius} m. Uma maça bate no chão aos pés para iniciá-la, uma picareta mantém seu golpe. A crista para em uma parede ou penhasco; as linhas de alcance a alongam.

### Repair (*Reparação*) — `repair`
Reparar restaura a durabilidade: equipamento gasto numa estação, estruturas danificadas com o martelo. O raio de reparo é a distância ao redor de uma estrutura reparada dentro da qual todas as outras estruturas danificadas são reparadas de uma vez; cada uma ainda precisa da sua estação de trabalho por perto.

### Resistances (*Resistências*) — `resist`
Reduz o dano do tipo correspondente até o limite de {resist.cap}. Todas as fontes somam em uma única soma por tipo: a árvore de passivos, o equipamento, os escudos ao bloquear e os efeitos de estado como hidroméis e poderes dos deuses, e cada coisa mostra seu próprio número. A resistência acima do limite não faz nada, a menos que uma maestria a use; a penetração de resistência pode reduzir a resistência efetiva abaixo de zero e aumentar o dano recebido.

### Resistance penetration (*Penetração de resistência*) — `resistance-penetration`
Ignora parte da resistência correspondente do alvo. As maldições de resistência a reduzem na mesma soma; um alvo imune continua imune a elas. A resistência efetiva pode ficar abaixo de zero, aumentando o dano daquele tipo.

### Resonating Shield (*Escudo ressonante*) — `resonating-shield`
Gema de ataque para escudos: enquanto mantido, o escudo bloqueia e ressoa a cada 50% s - um pulso de dano contundente igual a 25% do poder de bloqueio, com ×150% de acúmulo de desequilíbrio e repulsão de poder de bloqueio ×1, em cada inimigo a até 3 m, por 4 de vigor por pulso. As linhas de área e de repulsão sobre a habilidade, incluindo as da própria gema, ampliam o círculo e reforçam o empurrão. O bloqueio continua erguido; os pulsos são canalizados.

### Rested (*Descansado*) — `rested`
Descansar concede um efeito temporário cuja duração e cargas dependem do conforto. Bônus da árvore podem escalar com essas cargas; o poder do descanso fortalece esses bônus por carga e o bônus de regeneração do próprio efeito. Descansado não pode ser obtido nem renovado dentro dos Salões dos juramentos.

### Bounce (*Ricochete*) — `ricochet`
Um projétil ricocheteia no chão e nas paredes e continua voando em vez de parar. Cada ricochete permite mais um.

### Rock Spikes (*Espigões de rocha*) — `rock-spikes`
Gema de ataque para picaretas: a picareta minera como antes; um golpe numa criatura ou em chão aberto também lança para a frente uma linha de 4 espigões de pedra, a 150% m um do outro. Um espigão ao se erguer atinge os inimigos a 1.1 m por 50% do golpe; os espigões são construtos que ficam 5 s como obstáculos, e um golpe de picareta em um deles o quebra por 80% do golpe nos inimigos a 2.5 m. Golpes em rocha, minério, árvores ou construções não erguem nada.

### Rune crafting (*Artesanato rúnico*) — `rune-crafting`
Uso de uma runa em um item: clique com o botão direito na runa e depois com o esquerdo no item. As runas adicionam, removem ou sorteiam novamente as propriedades de um item; cada propriedade recebe um nível e um valor dentro desse nível.

### Rune monolith (*Monólito rúnico*) — `rune-monolith`
Uma pedra rúnica que guarda uma zona do seu bioma. A sua zona pode ser sentida à distância, antes de chegar lá.

### Runic Anvil (*Bigorna rúnica*) — `runic-anvil`
Uma estação de trabalho para ligas e glifos. O estoque tem um espaço por tipo, sem limite; as melhorias abrem até três espaços compartilhados, e um entalhador de runas acrescenta mais um próprio. A forja torna o item raro com três prefixos e três sufixos (dois e dois em berloques e joias); as ligas deixam mais prováveis as propriedades do seu tema.

### Running (*Corrida*) — `running`
Movimento no chão em disparada. A velocidade de corrida e o custo de vigor dela são bônus separados, mas a velocidade de movimento acima do normal aumenta o custo da corrida; as penalidades de movimento do equipamento podem afetar os dois.

### Sailing (*Navegação*) — `sailing`
Controla a velocidade e a manobrabilidade de um navio enquanto você o conduz. Os bônus do próprio timoneiro contam até +40% de velocidade do navio e +60% de manobrabilidade. Não altera a velocidade de natação do personagem.

### Salvage (*Salvamento*) — `salvage`
Desmontar uma estrutura devolve os materiais realmente pagos por ela depois dos descontos de construção. Uma estrutura colocada de graça por uma chance de Reembolso ou de economia de materiais não devolve nada, e nenhum bônus devolve mais do que foi pago.

### Saving materials (*Economia de materiais*) — `save-materials`
Chance de executar ação sem consumir materiais. Economia por receita preserva o conjunto; conservação por unidade testa cada uma.

### Scatter Bolt (*Virote de Fragmentação*) — `scatter-bolt`
Gema de ataque para bestas: o virote segue o voo e {gem.tech-scatter-bolt.fragments} fragmentos etéreos saem da boca em um cone de {gem.tech-scatter-bolt.cone} graus, quase em linha reta por {gem.tech-scatter-bolt.range} m, e depois caem. Um fragmento perde dano com a distância, até {gem.tech-scatter-bolt.far} no fim do voo; a menos de {gem.tech-scatter-bolt.near} m acumula mais atordoamento. O virote real mantém todo o seu dano. Cada disparo custa {gem.tech-scatter-bolt.stamina} de vigor.

### Second attack (*Segundo ataque*) — `secondary`
O segundo movimento próprio da arma: o arremesso de uma lança, a varredura de um atgeir, a estocada de uma faca. Faz parte da arma, não é um tipo de bônus: nada melhora os segundos ataques separadamente dos outros ataques da arma. Uma arma arremessada mantém este ataque até o impacto.

### Seed (*Semente*) — `seed`
Aquilo de que se planta uma cultura ou muda. Plantar consome a semente, a menos que ela seja poupada.

### Ailments on Yourself (*Enfermidades em Você*) — `self-ailment`
Encurta queimadura, envenenamento, resfriamento e choque recebidos. O limite mínimo de duração permanece.

### Combo — `series`
Um ataque de arma que atinge um inimigo adiciona um golpe ao Combo, independentemente do número de alvos. Os golpes do Combo fortalecem ataques seguintes até o limite; pausa, desequilíbrio ou feitiço encerram o Combo, mas errar não o altera.

### Shared map (*Mapa compartilhado*) — `shared-map`
Troca exploração e marcas automaticamente com usuários próximos do mod. Basta um participante com maestria; trocas têm intervalo.

### Rune shield (*Escudo rúnico*) — `shield`
Camada protetora à frente da vida: só absorve o dano que resta depois de todas as reduções (resistências, bloqueio, armadura e demais). Dano espiritual e veneno a atravessam. Após pausa sem dano, recarrega conforme atraso e regeneração. Um golpe evadido interrompe a recarga assim como receber dano. Os escudos mágicos dão escudo rúnico inato e aumentam a sua velocidade de recarga.

### Shield Wall (*Muralha de escudo*) — `shield-wall`
Gema de ataque para escudos: crava o escudo no chão, e um arco de 5 segmentos de terra, um a mais com a linha de limite da própria gema, se ergue a 2 m à frente, com 6 m de largura e 2 m de altura, por 6 s. Os segmentos são constructos: inimigos e projéteis param neles e os desgastam; sua durabilidade é o poder de bloqueio do escudo ×1, mais com as linhas de durabilidade e de vida máxima sobre a habilidade. Um segmento quebrado ou desmoronado explode em dano contundente igual a 50% do poder de bloqueio nos inimigos a até 2.5 m.

### Shock (*Choque*) — `shock`
Cada golpe de relâmpago deixa no alvo uma camada de condutividade durante 8 s, e cada golpe causa choque com chance igual ao total das camadas, até 100%. Um alvo em choque recebe 20% mais dano de qualquer fonte e acumula desequilíbrio mais rápido durante 3 s; o efeito de choque aumenta isso, até 50%. Só o choque mais forte atua, e não causa dano por si.

### Shocked Ground (*Solo eletrificado*) — `shocked-ground`
Causa dano de raio ao longo do tempo e acumula choque. A força do choque usa a potência da fonte, independentemente da frequência dos pulsos. Solo idêntico sobreposto não se acumula.

### Sigil Stages (*Estágios de selo*) — `sigil-stages`
Um selo feito de uma essência tem o estágio dessa essência: uma essência Furiosa faz um selo Furioso. O estágio define a força das linhas do selo: Esmaecido 30%, Fumegante 45%, Furioso 65%, Imortal 1 dos números completos. Um encaixe divino soma seus 50% por cima. Um selo encaixado num item antes dos estágios mantém seus números; um selo ainda guardado como item tem o estágio mais baixo da sua essência.

### Skill (*Habilidade*) — `skill`
Aqui uma habilidade é uma capacidade com tempo de recarga: um passivo da árvore ou de um item que dispara sozinho quando chega sua condição, ou uma gema de habilidade ativada por uma meta-gema, e depois espera seu tempo de recarga; a velocidade de recuperação das recargas encurta essa espera. As habilidades próprias do Valheim (espadas, corrida e as demais) são outra coisa: seu progresso vai para a experiência da árvore, e os atributos que as regem definem o dano das armas pelo multiplicador de habilidade.

### Skill buttons (*Botões de habilidade*) — `skill-buttons`
Acima do tabuleiro de habilidades ficam três fileiras de botões de habilidade, uma para cada espaço 1-3 da barra rápida: a arma que está no espaço 1 usa a primeira fileira, o espaço 2 a segunda, o espaço 3 a terceira - três armas, cada uma com suas próprias habilidades. Um escudo também ocupa uma fileira, assim como qualquer outra coisa que uma habilidade ativa use: a fileira dele funciona enquanto ele estiver na sua mão e não houver ao lado nenhuma arma dos espaços 1-3. Uma habilidade usa o que precisa das suas mãos - uma habilidade de escudo funciona na fileira de uma espada enquanto o escudo está na outra mão, a menos que não queira nenhuma arma ao lado do escudo (Arremesso de Escudo); um segundo escudo nunca é outra arma. Com um escudo em cada mão, a fileira do esquerdo tem prioridade. Uma fileira tem três botões: os botões esquerdo, do meio e direito do mouse. Só funciona a fileira da arma na mão, e ela fica iluminada; com uma arma de outro espaço ou da bolsa, ou de mãos vazias, cada botão faz a ação própria da arma. Um clique esquerdo na arma de uma fileira a coloca na mão. Qualquer habilidade ativa - uma habilidade de ataque, um feitiço lançado manualmente, um movimento, uma habilidade de escudo - vai em qualquer um deles: um clique esquerdo na casa de um botão abre a lista das habilidades ativas do tabuleiro, onde ela é escolhida, ou arrastar a gema para a casa; um clique direito na casa tira a habilidade. O botão então usa essa habilidade e nada mais: uma habilidade no botão direito do mouse toma o lugar do bloqueio. Uma habilidade ativa que não está em nenhum botão não faz nada; a gema dela continua no tabuleiro com seus suportes. Um botão cuja gema saiu do tabuleiro espera que ela volte. Uma habilidade só funciona com as armas que exige: com uma arma na mão que não serve para ela, o botão faz a ação própria da arma e a casa dele mostra uma marca vermelha - assim como o canto da casa dessa arma na barra rápida. Um botão sem habilidade faz a ação própria da arma. O «i» redondo no canto de um botão abre as estatísticas da habilidade dele ao lado do tabuleiro: todos os números da habilidade - ou, num botão esquerdo ou do meio vazio, do ataque próprio da arma - com a arma da sua fileira: o dano base da arma, os bônus fixos e aumentados, os suportes ligados, mesmo quando outra arma ou nenhuma está na mão. A barra rápida não guarda habilidades. Uma arma com uma gema de habilidade embutida (o feitiço de um cajado) a coloca no clique esquerdo da sua fileira na primeira vez que você empunha esse item específico a partir dos espaços 1-3 da barra rápida: um cajado de Fireball novo lança Fireball no clique esquerdo na hora. Isso acontece uma vez por item: troque esse clique esquerdo manualmente e empunhar o cajado de novo não muda nada. A caixa abaixo das fileiras desliga isso; então nenhuma arma altera um botão.

### Skill multiplier (*Multiplicador de habilidade*) — `skill-factor`
Multiplicador aleatório de dano cujo centro depende dos atributos da arma. Com dois atributos usa a média; habilidades normais de arma não o aumentam.

### Action speed (*Velocidade de ação*) — `skill-speed`
A velocidade de ação acelera tudo o que você faz: ataques, lançamento de feitiços, puxada de arcos e recarga de bestas, caminhada e corrida, rolamentos (um rolamento fica no máximo 60% mais rápido) e natação. Um aumento de velocidade de ação se junta aos aumentos próprios de cada uma dessas velocidades numa só soma, e um multiplicador de velocidade de ação multiplica cada uma delas. Bônus que especificam uma arma ou ação só valem nesse contexto. O resfriamento reduz a velocidade de ação.

### Slam (*Golpe no chão*) — `slam`
Um ataque em área no chão. 50% do seu dano cortante e perfurante é causado como contundente e o resto se perde; o dano contundente, elemental e qualquer outro é causado por inteiro. Golpes no chão de marretas e segundos ataques transformados em slam recebem seus bônus e réplicas, não são strikes nem dividem o dano entre alvos.

### Slash damage (*Dano de corte*) — `slash`
Dano físico que pode causar sangramento por chance. Exige dano cortante e chance de sangramento; não há chance base.

### Sliding (*Deslizando*) — `slide`
Agachar enquanto desce uma encosta vira um deslizamento mais rápido e controlável. Com a maestria de deslizamento com impulso, agachar em velocidade de corrida ou logo depois de aterrissar de um salto também inicia um deslizamento em terreno plano, onde ele perde velocidade. Deslizar gasta vigor como andar agachado.

### Minor tailwind (*Vento favorável menor*) — `small-tailwind`
Testa periodicamente a chance do timoneiro de obter vento favorável. Sucesso renova o efeito; trocar timoneiro encerra sem alterar o vento do mundo.

### Smelting (*Fundição*) — `smelt`
Fundição transforma minério em barras e forno de carvão transforma madeira em carvão. Matérias-primas e combustível são consumidos durante trabalho.

### Smite (*Castigo*) — `smite`
O feitiço do cetro: uma gema de habilidade que cada cetro concede («Concede uma habilidade»). No tabuleiro de habilidades funciona para o cetro na mão ou arremessado que a lança: cada cetro lança seu próprio Castigo, ou outro livre enquanto o seu não estiver no tabuleiro, e só essa gema acumula energia de seus golpes; as outras gemas de Castigo ficam apagadas. Dois cetros nas mãos são dois Castigos, cada um alimentado pelos golpes de seu próprio cetro. Cada golpe do cetro e cada impacto de um cetro arremessado lançam Castigo, um golpe: um raio amarelo sobre o inimigo atingido, ou à frente, que causa o dano elemental do cetro - fogo, gelo, raio, veneno e espírito - em volta do ponto como feitiço; cada golpe adicional invoca mais um raio sobre outro inimigo próximo. É um Meta-feitiço: cada lançamento primeiro soma {gem.granted-smite.gain} de energia e depois a consome em passos inteiros de {gem.granted-smite.step}, e seu próprio atributo dá +1 golpe adicional a cada {gem.granted-smite.step} de energia consumida. Cada ativação paga uma vez o eitr da gema, compartilhado por todos os seus golpes; sem eitr suficiente, o golpe fica um simples golpe contundente, sem raio nem energia. O eitr e a energia da gema são recursos distintos. O nível da gema, seus suportes e os atributos de gemas de feitiço o alteram. Sem a gema o cetro golpeia apenas com seu dano contundente e não gasta eitr.

### Smith equipment (*Equipamento de ferreiro*) — `smith-equipment`
Equipamento cuja receita usa metais, peças metálicas, pedra, sílex ou obsidiana recebe os bônus de Ferreiro. Receitas mistas também recebem os bônus aplicáveis das outras profissões cujos materiais usam.

### Sockets (*Encaixes*) — `sockets`
Até três encaixes abrigam sigilos; um implícito corrompido pode acrescentar um quarto, e os encaixes fantasmas ficam além do limite. Os punções rúnicos alteram a quantidade em +1 (35%) ou -1 (65%), entre 0 e 3; aplicam-se os bônus do entalhador de runas. Os punções divinos e corrompidos mudam a cor de 1 até todos os encaixes comuns ao acaso. Nenhum punção pode ser usado enquanto houver sigilos nos encaixes comuns. Os encaixes divinos fortalecem os sigilos em 50%. A quantidade pode cair a zero. Um encaixe alterado mostra um +1 ou −1 flutuante. Armas, armaduras e escudos recebem encaixes; joias, aljavas e itens utilitários não.

### Spears (*Lanças*) — `spear`
Arma cujo segundo ataque é um arremesso. Lança arremessada pode ser recolhida ou recuperada por retorno de arma.

### Spell Echo (*Eco de feitiço*) — `spell-echo`
Um lançamento de cajado que consumiu infusão se repete por completo depois do atraso da repetição, com o mesmo feitiço, arma e modificadores, incluindo projéteis adicionais. Só os lançamentos que disparam projéteis se repetem. O eco não paga o custo de lançamento de novo, divide com o lançamento o dano adicionado da infusão e não pode ecoar a si mesmo.

### Spell gems (*Gemas de feitiço*) — `spell-gems`
Uma gema de feitiço funciona no tabuleiro de habilidades de duas maneiras. Sem uma metagema adjacente, o feitiço é lançado manualmente a partir de um botão de habilidade, com qualquer cajado ou cetro na mão, seja qual for o elemento, ou com uma arma compatível indicada na descrição da gema (qualquer arma com dano físico para Vórtice de Lâminas, maças para Golpe de Magma). Feitiços sem tipos de dano próprios podem ser lançados com qualquer arma ou de mãos vazias. Um cajado ou cetro pode lançar o feitiço mesmo sem fornecer dano do tipo adequado. Outra arma precisa ter pelo menos um tipo usado pelo feitiço. Um feitiço que não está em nenhum botão de habilidade não é lançado manualmente. O feitiço toma da arma empunhada apenas seus próprios tipos de dano. Junto a uma meta-gema, ele é ativado por ela, com qualquer arma. A chance de crítico vem da arma ou cajado que lança o feitiço, ou da arma cujo golpe o ativou. Em ambos os casos custa seu eitr a cada vez; os apoios que aumentam os custos também o aumentam. Lançado de um botão de habilidade, custa também vigor: 50% do de um ataque da arma que o lança (um cajado: seu golpe corpo a corpo; de mãos vazias: um golpe sem arma), reduzido pelas linhas de custo de vigor de lançamentos, feitiços e dessa arma. Um feitiço ativado não custa vigor. Sem vigor suficiente o lançamento não começa. Seus próprios afixos só afetam ele e crescem com seu nível. O custo de qualquer gema de habilidade - o eitr de um feitiço, o vigor de um ataque - aumenta {gem.cost.per-level} de si mesmo a cada nível efetivo acima do primeiro, níveis bônus incluídos. As áreas que um feitiço deixa - chão derretido, lamaçal, muro de chamas, esfera, rastro de chamas - não se acumulam: um inimigo dentro de várias do mesmo feitiço só sofre o tick da mais forte, uma vez por intervalo; áreas de feitiços diferentes acertam cada uma. Feixes como a Haste Ecoante, a Lança Espiritual e o Feixe de Vínculo usam o alcance e a área de mira dos vínculos. Bônus de projéteis não se aplicam.

### Spells (*Feitiços*) — `spells`
Os feitiços de cajado e os Castigos do cetro usam bônus de feitiço em vez dos de corpo a corpo ou distância; o golpe do cetro em si é corpo a corpo, assim como o golpe de cajado. Conjurar encerra o Combo e não recebe bônus de golpe correndo.

### Intelligence (*Intelecto*) — `spirit`
{attr.spirit} Contribui para multiplicador de habilidade das armas dependentes de Inteligência.

### Spirit damage (*De dano espiritual*) — `spirit-damage`
Um tipo de dano separado do físico e do dano elemental. Não enche a barra de condição e atravessa o escudo rúnico até a vida. Nenhuma criatura resiste a ele: as imunidades do jogo ao espírito foram removidas, e mortos-vivos, fantasmas e os carbonizados ainda sofrem dano extra.

### Spore (*Esporo*) — `spore`
Um esporo cresce em combate onde seu golpe toca o chão, uma parede, uma árvore ou outro obstáculo. Ele envenena levemente os inimigos próximos. Destruído, ou ao fim do seu tempo de vida, ele estoura e espalha seu veneno e todas as enfermidades que tem pelos inimigos ao redor.

### Spore Arrow (*Flecha de Esporos*) — `spore-arrow`
Gema de ataque para arcos: um disparo rápido com {gem.tech-spore-arrow.draw} de tensão. Onde a flecha cai, {gem.tech-spore-arrow.pods} vagens de esporos se espalham e ficam {gem.tech-spore-arrow.life} s; uma vagem estoura quando um inimigo chega a menos de {gem.tech-spore-arrow.trigger} m e causa {gem.tech-spore-arrow.pod} do dano da flecha, com os tipos de dano da flecha, aos inimigos num raio de {gem.tech-spore-arrow.radius} m. Um arco comum causa dano comum: o veneno vem da flecha.

### Running blow (*Golpe Corredor*) — `sprint-attack`
Exige correr no chão em velocidade por um momento logo antes de o ataque começar; andar ou empurrar contra um obstáculo não conta. O ataque de arma liberado mantém a condição até o impacto; feitiços e dano indireto não contam.

### Stacks (*Empilhamento*) — `stacks`
Aplicações separadas do efeito, contribuindo individualmente até o limite. Diferem do progresso de uma barra.

### Staves (*Cajados*) — `staff`
Arma mágica gastando eitr. Bônus de cajado afetam todos; bônus de escola só magia correspondente.

### Staff spells (*Feitiços de cajado*) — `staff-spells`
A gema de feitiço de um cajado - a sua própria «Concede uma habilidade» - é um feitiço colocado num botão de habilidade: o botão o lança com qualquer cajado ou cetro na mão - o lançamento próprio do cajado da gema, sua animação, projétil e sons, com o dano da arma na mão -, esteja ou não a gema própria dessa arma no tabuleiro; o tabuleiro pode ter quantas gemas de feitiço de cajado se quiser. O feitiço tira do cajado apenas os seus próprios tipos de dano (Bola de Fogo: fogo e contundente, Rajada de Geada: gelo e perfurante) e deixa de fora os outros tipos do cajado; recebe os bônus de feitiços, os afixos próprios da gema, seus suportes e seu nível. Uma proteção, um chamado ou um feixe cresce com o nível em vez de bater mais forte. O que um feitiço aplica em você termina quando a gema dele sai do tabuleiro; uma proteção ou um bônus (a proteção da Proteção de Sangue) dura seu tempo, seja o que for que você tenha na mão, enquanto o de um feitiço ofensivo (a esfera dos Orbes de Gelo, cujos orbes também buscam sozinhos os inimigos perto de você) também termina quando o cajado sai da sua mão. Um cajado sem feitiço no botão pressionado golpeia corpo a corpo. Ao lado de uma meta-gema, a gema é ativada em vez disso, com qualquer arma, enquanto o cajado dela estiver na sua barra rápida: um feitiço ofensivo tira seus próprios tipos de dano da arma cujo golpe o ativou e espera quando essa arma não tem nenhum deles; a meta-gema reserva o eitr de lançamento do cajado; uma proteção lançada assim dura seu tempo.

### Staff swing (*Golpe de cajado*) — `staff-swing`
Um cajado usado corpo a corpo - sozinho quando seu feitiço não funciona, ou por uma gema de ataque corpo a corpo como Ciclone ou Golpe no chão - golpeia com as duas mãos em vez de conjurar. O golpe simples causa 1 do dano próprio do cajado, de todos os seus tipos; uma gema de ataque causa a sua própria parte. Custa vigor, não eitr, seus golpes sobem a habilidade de magia do cajado e recebem os bônus de corpo a corpo e de cajado, não os de feitiço. Nada do feitiço vem junto: nem projétil, nem invocação, nem selo, nem escudo. Uma arma de conjuração importada usa um ataque corpo a corpo adaptado à sua empunhadura enquanto a gema de ataque principal está inativa.

### Stagger (*Desequilíbrio*) — `stagger`
Atingir o limiar de desequilíbrio interrompe brevemente o alvo. Seu acúmulo aumenta progresso dos golpes; acúmulo geral de enfermidades não o afeta.

### Stagger power (*Potência de desequilíbrio*) — `stagger-power`
Contribuição do golpe à barra de desequilíbrio do alvo. Barra cheia desequilibra o alvo; um inimigo desequilibrado recebe {staggered.bonus} de aumento de dano mesmo sem bônus próprio do golpe, e os bônus contra alvos desequilibrados se somam a ele.

### Stagger resistance (*Resistência a atordoamento*) — `stagger-res`
Reduz o acúmulo de desequilíbrio recebido de golpes e bloqueios, em no máximo 85%. A vida máxima, junto com 1 do escudo rúnico máximo, determina quanto acúmulo é necessário para desequilibrar o personagem.

### Stamina (*Vigor*) — `stamina`
Recurso gasto em movimento, ataques, bloqueio e ferramentas. A comida aumenta seu máximo.{attr.finesse.if} A Destreza acelera sua regeneração.{attr.end}

### Stealth (*Furtividade*) — `stealth`
Dificulta detecção de personagem furtivo por inimigos. Funciona só agachado.

### Steel Splinters (*Estilhaços de aço*) — `steel-splinters`
Gema de ataque para espadas de uma mão: uma estocada lança 3 estilhaços de aço da ponta em leque de ±12° - projéteis de aço a 35 m/s para a mira, quase em linha reta por 15 m, e depois caem. Um estilhaço que acerta um inimigo empalado consome um empalamento e causa 50% mais dano. Cada estilhaço é um golpe de projétil com a parte de dano da espada.

### Stone (*Pedra*) — `stone`
Pedra e sílex recolhidos do chão e arrancados das rochas, e outras pedras extraídas: obsidiana, grausten, mármore negro, quitina e gelo. Os bônus de peso de minério e barras podem incluí-la.

### Storm Flurry (*Rajada de tempestade*) — `storm-flurry`
Gema de ataque para punhos: os socos continuam como são, e cada 4º soco - um soco antes com a linha «acertos entre golpes invocados» da própria gema - invoca do céu um raio de tempestade sobre o inimigo atingido - um golpe de 80% do dano do soco em cada inimigo a até 2 m, ampliado pelos aumentos de área. Sem ninguém atingido, o raio cai sobre o inimigo mais próximo à frente, ou no chão. Os socos contados para o próximo raio aparecem na faixa de status; uma pequena pausa nos socos zera a contagem. Cada golpe adicional invoca mais um raio sobre outro inimigo próximo.

### Strike (*Golpe*) — `strike`
Um golpe é um acerto em um alvo. Um ataque vertical com arma corpo a corpo, primeiro ou segundo, é um golpe; ataques horizontais e golpes no chão não. Uma habilidade de golpe - Castigo, o raio de Rajada de tempestade - faz seu próprio golpe e, para cada golpe adicional e alvo de golpe do lançador (seus próprios atributos incluídos), mais um em outro inimigo próximo. Bônus de golpe, cópias de golpe e o Eco crítico se aplicam a esses acertos.

### Forced stagger (*Desequilíbrio forçado*) — `stun-chance`
Teste bem-sucedido força o golpe a desequilibrar o alvo. É separado de encher a barra; golpes de relâmpago podem ter chance adicional.

### Swimming (*Natação*) — `swimming`
Movimento na água sem barco. Velocidade e custo de vigor ao nadar são separados dos bônus de navegação.

### Swords (*Espadas*) — `sword`
Usa bônus de espada e empunhadura correspondente. Tipos de dano dependem da espada equipada.

### Taming (*Domesticação*) — `taming`
Domestica gradualmente uma criatura selvagem enquanto ela está calma, alimentada e perto de um jogador. Criaturas domesticadas aptas podem procriar enquanto bem alimentadas. A velocidade de domesticação usa o maior bônus entre os jogadores perto da criatura, até +300%; o tempo de saciedade e a chance de procriação usam os bônus de quem domesticou, até +200% cada.

### Tanner equipment (*Equipamento de curtidor*) — `tanner-equipment`
O equipamento cuja receita usa peles, couro, osso, penas, linha de linho ou juta recebe os bônus de Curtidor; arcos, bestas e a clava sempre contam como equipamento de curtidor, seja qual for o material. Receitas mistas também recebem os bônus aplicáveis das outras profissões cujos materiais usam.

### Nearby and distant enemies (*Inimigos próximos e distantes*) — `target-distance`
A distância é medida desde a origem do ataque no impacto. Projéteis mantêm o ponto de lançamento após cadeias e ricochetes.

### Thorns (*Espinhos*) — `thorns`
Causa automaticamente dano perfurante de retaliação a um atacante hostil, integral até 3 m e diminuindo até zero a 8 m. Os tipos de dano adicionados podem acumular as enfermidades correspondentes.

### Ammunition (*Munição*) — `thrown-ammo`
Bombas ou qualquer munição arremessada, incluindo hidroméis arremessados

### Returning throw (*Lançamento que volta*) — `thrown-return`
Faz uma arma arremessada voltar depois de um acerto ou no alcance máximo; não é preciso um golpe fatal, e o antigo bônus de retorno ao matar funciona da mesma forma. A arma na volta pode atingir inimigos com dano reduzido, e seu espaço no inventário fica reservado até ela voltar.

### Thunder Thrust (*Estocada do trovão*) — `thunder-thrust`
Gema de ataque para alabardas: as estocadas continuam as da arma, e a última do combo explode a partir da ponta em um cone instantâneo de {gem.tech-thunder-thrust.length} m de comprimento e {gem.tech-thunder-thrust.angle} graus de largura pelo chão, atingindo de uma vez tudo nele por {gem.tech-thunder-thrust.burst} do dano da arma, na cor do seu maior tipo de dano. Não é um projétil: nada voa.

### Tool splash (*Respingo de ferramenta*) — `tool-splash`
Espalha parte do golpe de ferramenta aos recursos próximos. Golpes secundários não testam o seu próprio rendimento extra nem adicionam golpes ao Combo.

### Tool tier (*Nível de ferramenta*) — `tool-tier`
Determina recursos que a ferramenta pode danificar. Mais dano não permite trabalhar acima de seu nível.

### Torch (*Tocha*) — `torch`
Fonte de luz capaz de atacar. Durabilidade serve de combustível; bônus melhoram luz e consumo, e os de clava exigem maestria.

### Torch Breath (*Sopro de tocha*) — `torch-breath`
Gema de ataque para tochas: enquanto você segura, a tocha sopra um cone de fogo de 5 m (35°) a partir da ponta; a cada 25% s, cada inimigo dentro dele recebe o golpe da tocha com a parcela de dano da habilidade. Custa o vigor de ataque da tocha a cada segundo (×1) e 4 de durabilidade da tocha por segundo. Os golpes são canalizados.

### Travel node (*Nó de viagem*) — `travel`
Nó de estrada à escolha: {attr.might.nom}, {attr.finesse.nom} ou {attr.spirit.nom}.

### Triggered skills (*Habilidades acionadas*) — `triggered-skills`
Um feitiço que uma meta-gema lança quando sua energia enche, e não um lançado à mão: funciona com qualquer arma e paga seu próprio custo de eitr. Seus golpes e seus custos levam a etiqueta Acionado, por isso as linhas «com habilidades acionadas» - da árvore ou de suportes - só alcançam esses feitiços. As linhas de velocidade de recuperação para habilidades acionadas encurtam a recarga da meta-gema.

### Trinket auras (*Auras de amuletos*) — `trinket-auras`
Com «Os amuletos se tornam auras», os efeitos dos amuletos ativados e os afixos de ativação afetam também os aliados em até 6 m durante sua duração. A reaplicação da aura não repete os efeitos instantâneos. As auras não reservam eitr.

### Trinkets (*Amuletos*) — `trinkets`
Os amuletos são ativados juntos quando a adrenalina atinge a soma de seus requisitos individuais. A potência dos amuletos escala seus bônus numéricos nativos e os afixos de ativação. A penalidade exclusiva do portador não enfraquece a aura transmitida aos aliados. Projéteis adicionais e etéreos não geram adrenalina. Bases especializadas podem receber afixos do seu perfil.

### Two-handed weapons (*Armas de duas mãos*) — `two-handed`
Uma única arma que ocupa as duas mãos. Não pode ser usada com escudo e é separada das armas duplas. Arcos e bestas contam como armas de duas mãos; cajados não. Pegada pesada permite segurar uma arma de duas mãos em uma mão ao lado de um escudo, de uma tocha ou, com Par livre, de outra arma; usada em par, conta no corpo a corpo apenas como arma dupla.

### Unarmed (*Desarmado*) — `unarmed`
Os ataques desarmados usam mãos vazias, sem arma de punho. Também contam como punhos; sem escudo contam como armas emparelhadas e com escudo como arma de uma mão.

### Undead (*Mortos-vivos*) — `undead`
Categoria de criaturas mortas-vivas. Bônus de categoria exigem criatura correspondente; resistências dependem de cada criatura.

### Unusual ore (*Minério incomum*) — `unusual-ore`
Cada unidade de cobre, estanho, sucata ou prata comum extraída pode vir, com uma pequena chance, acompanhada de um minério incomum do mesmo metal. O minério incomum é fundido numa liga temática para a Bigorna rúnica.

### Utility items (*Itens utilitários*) — `utility-items`
Os itens utilitários - o Ossinho da Sorte, a Luz de Wisp, as lanternas dvergr e os outros itens do espaço utilitário que não são cintos, anéis ou aljavas - não têm raridade: não rolam propriedades nem recebem encaixes ou bônus de qualidade. Um item utilitário que rolou propriedades antes desta regra as mantém, assim como sua raridade.

### Raven's Veil instead of rune shield (*Véu do corvo no lugar do escudo rúnico*) — `veil-conversions`
Seus modificadores de escudo rúnico contam assim: • para cada 1 de escudo rúnico fixo: +75% de Véu do corvo ao golpear, +2 ao ser atingido, +150% ao bloquear, +4 ao aparar, +150% ao matar e +30% por segundo • regeneração do escudo rúnico: Véu do corvo por segundo, 50% dela • escudo rúnico aumentado: retenção do Véu do corvo, 1 dele • recarga mais rápida do escudo rúnico: limiar do Véu do corvo, 20% da vida máxima a cada 100%. Por ponto de escudo rúnico fixo, um golpe inimigo concede 2 de véu, um bloqueio 150% e uma aparada 4. Os três compartilham uma recarga base de 1 s, reduzida pela velocidade de recuperação.

### Viper Fang (*Presa de víbora*) — `viper-fang`
Gema de ataque para facas: a faca mantém suas três estocadas com a parte de dano da habilidade; a terceira - o último golpe da cadeia - é a presa: toca a ×85% de ritmo, as linhas próprias da habilidade acumulam nela muito mais veneno e seu veneno respinga no inimigo que atinge.

### Wall rebound (*Rebote de parede*) — `wall-rebound`
Saltar perto de parede no ar lança o personagem para longe dela. Gasta vigor normal e tem uso separado do salto duplo.

### War Banner (*Estandarte de Guerra*) — `war-banner`
Gema de ataque para cetros: golpes do cetro enchem a bravura, até {gem.tech-war-banner.max}. A habilidade planta um estandarte de guerra por {gem.tech-war-banner.seconds} s: aliados a menos de {gem.tech-war-banner.radius} m do estandarte têm {gem.tech-war-banner.per} de dano de ataque aumentado para cada ponto de bravura gasto. Um estandarte novo derruba o antigo.

### Wave (*Onda*) — `wave`
Um ataque com espada, arma de haste (um atgeir ou a estocada de uma lança, não o arremesso) ou faca pode liberar uma onda: a chance é rolada uma vez por ataque, acertando ou não, e nunca passa de 100%. A onda voa 10 m à frente a 20 m/s, atravessa todos os inimigos no caminho e atinge cada um uma vez com 40% do dano do ataque, todo no maior tipo de dano desse ataque. A onda de uma faca é menor; a de uma espada de duas mãos ou de uma arma de haste, maior. As linhas de dano, área e velocidade de projéteis das ondas a alteram. Uma onda não causa golpes, golpes fantasma, efeitos ao acertar nem novas ondas; giros canalizados e golpes no chão não as liberam.

### Weak spot (*Ponto fraco*) — `weak-spot`
Golpe de picareta revela ponto fraco encolhendo em minério visível. Acertar antes de fechar aumenta dano de mineração; bônus melhoram tamanho, duração e quantidade.

### Carry weight (*Carregar Peso*) — `weight`
Peso máximo antes de sobrecarga. Personagem sobrecarregado não corre nem pula.

### Wet (*Molhado*) — `wet`
Estado de chuva ou água afetando regeneração e proteção contra frio. Também encurta queimadura; bônus de Molhado exigem esse estado.

### Pure-wood equipment (*Equipamento só de madeira*) — `wood-equipment`
O equipamento cuja receita contém só madeira, ou madeira com materiais de nenhuma outra profissão, recebe os bônus de Construtor aplicáveis; a clava é equipamento de curtidor. Fabricá-lo e melhorá-lo conta como trabalho de Construtor.

### Experience (*Experiência*) — `xp`
Experiência do personagem desenvolve árvore principal; artesanal desenvolve progressão separada. Morte pode retirar experiência do nível atual sem retirar pontos investidos. As criaturas próprias da Névoa da Praga dão apenas 2% da experiência habitual.

