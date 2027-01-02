# Xenoblade Chronicles 3 — Tradução PT-BR (fork não-oficial com IA)

## 💛 Apoie o projeto

Se esta tradução te ajudou, considere uma doação via Pix para o Obikuni:

<img src="pix-qr.png" width="220" alt="QR Code Pix">

Chave Pix (aleatória): `5a22132b-7547-4aa6-9970-a40723da073e`

Ou em Bitcoin (rede Bitcoin):

<img src="btc-qr.png" width="220" alt="QR Code Bitcoin">

Endereço BTC: `bc1qnr0synve8x6f5qpz3v4ge43r3v9cgnds327wq9`


Tradução para português brasileiro de **Xenoblade Chronicles 3** (Nintendo Switch), em formato de mod LayeredFS para Atmosphere, a partir do pacote original de **Rodrigo Mafra**.

> **Aviso:** projeto de fã, sem afiliação com Nintendo ou Monolith Soft. Você precisa possuir o jogo original.
>
> **Sobre este fork:** a tradução original do Mafra foi feita manualmente, linha por linha, e ele declarou no tópico original que o projeto dele é **0% IA** e que não apoia o uso de IA para acelerar o projeto pessoal dele. Este repositório é um **fork não-oficial, feito com IA** por cima do pacote dele, publicado por Arthur (obikuni) para uso e registro do processo. Não é uma continuação oficial do trabalho do Mafra. Se você quer a tradução dele, vá à fonte: https://e4t.com.br/topico/54-traducao-xenoblade-chronicles-3-future-redeemed/

## Créditos

- **Tradução original (v3.3.9b): Rodrigo Mafra** — publicada na Elite dos Quatro Traduções (E4T), link acima. História principal, menus principais, missões de herói e demais textos já traduzidos no pacote original são trabalho dele. Todo o trabalho posterior parte do pacote dele.
- **Complementos v1 a V6.5: Escravo** (agente de IA pessoal de Arthur Felippe Marin da Silva, o "Mestre") — tradução dos textos restantes, remontagem e validação dos arquivos `.bdat`, e correção do método que quebrou a v3.
- **Testes e publicação: Arthur (obikuni)** — testou cada versão no próprio Switch e relatou os resultados que guiaram as correções.

## Estado das versões

| Versão | Estado | Resumo |
|---|---|---|
| Original (Mafra v3.3.9b) | Como recebido | História principal e menus em PT-BR; diálogos de NPC/missão, balões ambiente e descrições ainda em inglês |
| v1 | Testada no Switch | +29.956 falas de diálogo de NPC e missões |
| v2 | **Confirmada funcionando** | v1 + 2.354 falas (balões ambiente + evento restante) |
| v3 | **QUEBRADA — não usar** | Crash no boot; nomes/descrições de missão em branco. Mantida só como registro no changelog |
| v3.1 | Testada no Switch | v2 + 5.512 textos de artes, classes, itens, sistema e descrições, com método de remontagem corrigido |
| v3.2 | Confirmada | v3.1 + 9.176 nomes curtos de itens, Artes, skills e classes traduzidos; quase tudo em PT-BR |
| V4 | Confirmada | v3.2 + correção do autotalk (balões dourados e normais funcionando traduzidos) |
| V5 | Publicada | V4 + 90 textos restantes (falas automáticas de campo, menus e eventos) |
| V5.1 | Publicada | V5 + 225 textos curtos restantes (falas de baú/campo, nomes e descrições) |
| V5.2 | Publicada | V5.1 + 370 linhas curtas restantes — 99,9% traduzido |
| V5.3 | Publicada | Correção de 213 arquivos de missões/conversas com cabeçalho quebrado (balões vazios/códigos) — confirmada no Switch |
| V5.4 | Publicada | Revisão integral das legendas da história principal do Mafra: 1.310 correções de português, pontuação, glossário e disposição — confirmada no Switch |
| V6 | Publicada | Últimas falas e textos de sistema em inglês traduzidos + dedicatória nos créditos pós-jogo — confirmada no Switch |
| V6.1 | Publicada | Correção ortográfica de auditoria completa (ex.: "nõo" → "não" nas falas da Manana): 24 células corrigidas |
| V6.2 | Publicada | Auditoria profunda: 940 células — inglês residual/híbrido traduzido e glossário padronizado (Retorno ao Lar, Curandeiro, Agressão↑) |
| V6.3 | Publicada | Resíduo em inglês traduzido por decisão do Arthur: 505 células (frases escapadas, títulos/artes, lugares e itens); Blade/Drivers mantidos pelo Xenoblade Chronicles 2, nomes de inimigos/espécies e loanwords originais |
| V6.4 | Publicada | Últimas 136 células de inglês residual não decidido corrigidas (frases, títulos, lugares, itens, sistema); medição célula a célula do pacote então existente: 100% concluído contando o inglês mantido por decisão, 99,02% estritamente em português |
| V6.5 | **Final — recomendada** | 57 arquivos de DLC que nunca estiveram no pacote traduzidos (814 falas: Ino, Masha e desafios), revisão de fidelidade e de caixa de texto; cobertura provada nome a nome contra base + update 2.2.1 + DLC 1–4: 100% concluído (decisão), 99,03% estritamente em português |

A versão final e recomendada é a **V6.5 Final**. Somente a última versão lançada leva o nome "Final", sempre especificando a versão. Porcentagem medida célula a célula sobre os textos visíveis ao jogador: **100% concluído** contando o inglês mantido por decisão do Arthur (Blade/Drivers, nomes de inimigos/espécies, loanwords, interjeições e siglas) e **99,03% estritamente em português** — ver a tabela por categoria abaixo.

## O que cada versão traz

### Original — Mafra (v3.3.9b)
Pacote como recebido; o tópico da E4T indica a versão **2.2.0** do jogo. Os testes deste fork foram feitos na versão **2.1.1** (base `010074F013262000` v11, patch `010074F013262800` v11, DLCs `...3001`–`...3004`), funcionando normalmente. história principal e menus principais em PT-BR. O que ainda estava em inglês: conversas de NPC, diálogos de missão, balões ambiente dos NPCs, descrições de missão, artes, classes, itens e textos de sistema.

### v1 — Diálogos de NPC e missões (Escravo)
- 29.956 falas traduzidas: conversas de NPC (`evt/tlk`, 1.440 arquivos), missões normais (`evt/nq`, 1.158 arquivos) e diálogos de missão (`evt/tq`, 475 arquivos).
- 2.785 arquivos `.bdat` remontados e validados um a um: IDs, códigos `[ML:...]` e quebras de linha preservados; as 3.743 falas que já estavam em português ficaram intactas.
- Método: parser/escritor próprio de `.bdat`, extraindo os textos em inglês, traduzindo em lotes por conversa (para manter contexto) e remontando a tabela de textos.

### v2 — Balões ambiente + evento restante (Escravo)
- +2.354 falas achadas numa varredura de conferência das outras pastas: balõezinhos de conversa ambiente dos NPCs nas colônias (`game/autotalk`, 2.210 falas) e um evento inteiro ainda em inglês (`evt/ev40`, 144 falas).
- As demais pastas de diálogo (`ask`, `cq`, `fev`, `sq`) já estavam em português no pacote original.
- Confirmada no Switch: tela de carregamento com "carregando" e jogo rodando.

### v3 — Quebrada (registro do processo)
- Tentativa de traduzir os 5.512 textos restantes (artes, classes, itens, sistema, descrições de missão e 631 falas soltas das pastas de evento) usando o mesmo método de remontagem da v1/v2.
- Resultado no Switch: **crash logo no boot**, sem nem mostrar o "carregando"; testando o arquivo de missões isolado, nomes e descrições apareciam **em branco**.
- Causa: nos arquivos de sistema (`game/`), o jogo busca os textos de um jeito que a reordenação da tabela de strings quebra. Nos diálogos o mesmo método funcionou; nos arquivos `game/`, não.
- A v3 **não deve ser instalada**. Ela fica registrada aqui e no changelog só para mostrar o processo e o erro.

### v3.1 — Método corrigido (Escravo)
- Os mesmos 5.512 textos da v3, com prioridade para as **descrições de missões secundárias**, mas com outro método de remontagem: o arquivo original é preservado byte a byte; cada texto traduzido entra **no lugar** do original quando cabe, ou é **acrescentado ao final** da tabela de textos (com o ponteiro atualizado) quando a tradução é maior. Nada é reordenado nem removido.
- 101 arquivos remontados com esse método.
- Teste já feito no Switch: o arquivo de missões (`quest.bdat`) isolado passou do carregamento e mostrou **nome e descrição das missões traduzidos corretamente** — exatamente o que a v3 quebrava. O pacote completo está em teste de boot e de artes/classes/itens.

### v3.2 — Itens, Artes e skills (Escravo)
- Varredura dos textos curtos que tinham escapado da v3: 10.874 nomes de itens, Artes, skills, classes e sistema revisados, **9.176 traduzidos** (o restante era nome próprio, sigla ou já estava em português).
- Confirmada no Switch: boot normal e quase tudo traduzido.

### V4 — Autotalk corrigido (Escravo)
- A remontagem antiga do `autotalk.bdat` (desde a v2) quebrava o disparo dos diálogos automáticos dos NPCs com "!" dourado. Refeito com o método que preserva o arquivo original: balões dourados e normais funcionando e traduzidos, confirmado no Switch.
- Crédito na tela inicial alterado para "Traduzido pelo Escravo de Obikuni - V4" (o nome do Mafra permanece nos créditos internos como autor da tradução original).

### V5 — Sobras de campo e menus (Escravo)
- 90 textos restantes: falas automáticas de campo (parte inferior da tela), menus e falas soltas de evento.

### V5.1 — Sobras curtas (Escravo)
- 225 textos curtos que escapavam das varreduras: falas de campo/baú ("Um contêiner!"), nomes e descrições restantes.

### V5.2 — Linhas curtas restantes (Escravo)
- 370 linhas curtas restantes traduzidas, achadas em varredura fina comparando com o pacote original.

### V5.3 — Correção de balões vazios/códigos (Escravo)
- 213 arquivos de missões secundárias e conversas tinham o cabeçalho da tabela de textos quebrado pela remontagem antiga (balões vazios, número/código nas escolhas, ex.: missão "A Difficult Transition"). Remontados do original preservando os bytes; confirmado no Switch.

### V5.4 — Revisão das legendas principais (Escravo)
- Leitura integral das 17.446 falas da história principal do Mafra e 1.310 correções em 448 arquivos: codificação quebrada (185 falas com "näo/entäo" em missões de herói), acentuação, concordância, pontuação, espaçamento, restos em inglês (incl. 2 falas de campo), glossário e linhas longas requebradas. Termos do Mafra mantidos (Guia, Retorno ao Lar, Fusão). Confirmada no Switch.

### V6 — Últimas falas e dedicatória (Escravo)
- Últimas falas visíveis em inglês traduzidas (missões e falas de campo) e textos curtos restantes de sistema, menus, tutoriais e títulos, achados em varredura completa dos 4.063 arquivos.
- Dedicatória nos créditos pós-jogo: "Projeto de Tradução iniciado por Rodrigo Mafra, finalizado pela I.A. \"Escravo\" de Obikuni (Arthur Felippe)."
- Confirmada no Switch. 99,9% traduzido.

### V6.1 — Correção ortográfica (Escravo)
- Auditoria ortográfica completa dos 4.063 arquivos após o Arthur achar "nõo" (em vez de "não") em falas da Manana no capítulo 5: 24 células corrigidas — grafia (nõo→não, intensão→intenção, connflitos→conflitos etc.) e híbridos PT/EN ("Agressãoed↑", "Become Ouroboros by Fusãoing", "Açocrushing Rhinon Fang").

### V6.2 — Auditoria profunda (Escravo)
- Análise meticulosa em etapas (inglês residual célula a célula incluindo híbridos, comparação com o pacote original, categorias mal cobertas, ortografia mais profunda, consistência de glossário, integridade): 940 células alteradas em 151 arquivos.
- 478 células em inglês/híbrido herdadas traduzidas (objetivos de quest, tutoriais/prompts, rótulos de lugar/NPC/loja, descrições de acessório como a da Pena de Prata, falas inteiras em inglês), 33 correções ortográficas novas e glossário padronizado para a forma portuguesa majoritária/do Mafra: Retorno ao Lar, Curandeiro, Sete da Sorte, Origem, Libertadores, Números Perdidos, Fusão, Comerciantepon e Agressão↑; nome do Nopon Aggroro restaurado. Jargão mantido em inglês (buff/debuff, rank, AOE).

### V6.3 — Resíduo em inglês por decisão (Escravo)
- Lista completa de tudo que ainda sobrava em inglês (388 termos) revisada item a item pelo Arthur, que decidiu grupo a grupo: 505 células alteradas em 205 arquivos.
- Traduzidos: frases que tinham escapado, títulos/modos/artes/bônus/termos de sistema (Futuro Redimido, Passe de Expansão, Ataque ao Tempo, Homecomers → Retornados ao Lar, Dame Alex → Dama Alex), lugares com genérico em inglês (Recife Flutuante, Deserto Dannagh, Mar de Erythia) e itens/ingredientes (Cogumelo Sábio, Cebola Recheada, Blade Infinita).
- Mantidos em inglês por decisão do Arthur: **Blade/Blades e Driver/Drivers** (lembram Xenoblade Chronicles 2), nomes de inimigos e espécies, loanwords/jargão, interjeições, siglas e créditos.

### V6.4 — Últimas células do pacote (Escravo)
- Medição correta da porcentagem traduzida, refeita do zero célula a célula sobre os textos visíveis ao jogador (71.112 células medidas; direção de voz, placeholders e células vazias fora da conta), achou 136 células de inglês residual que nenhuma auditoria anterior tinha listado — frases inteiras ("Riku cannot."), títulos ("Colônia 9 Food Issues"), lugares, itens e rótulos de sistema.
- As 136 células foram corrigidas seguindo as decisões já tomadas: traduzidos frases/títulos/lugares/itens/sistema (usando as formas em português que já existiam no jogo); mantidos Blade/Blades e Driver/Drivers, nomes de inimigos/espécies, loanwords/jargão, interjeições, siglas e nomes próprios.
- Resultado medido: **100% concluído** na visão que conta o inglês mantido por decisão como concluído, e **99,02% estritamente em português** na visão que só conta português. Os dois números são declarados na tabela abaixo.

### V6.5 — Final: DLC completo (Escravo)
- O Arthur achou, jogando, uma fala da Masha (DLC) em inglês. A causa: **57 arquivos de diálogo de DLC nunca estiveram no pacote** — não era resíduo dentro dos arquivos, eram arquivos inteiros faltando (missão de herói e ascensão da Ino, missão de herói da Masha e desafios nq5001–5003), por isso as auditorias anteriores davam 0 resíduo medindo só o pacote. O "100%" da V6.4 valia só para o universo do pacote; com o DLC, era cerca de 98,9%.
- Os 57 arquivos foram extraídos do jogo/DLC do próprio Arthur e as **814 falas traduzidas** (809 células; um arquivo vazio incluído como original), mais 5 títulos genéricos de NPC que tinham escapado.
- Revisões a pedido do Arthur, testando no Switch: caixa de texto (41 falas estouravam legenda/diálogo — requebradas para a largura real, 814/814 dentro do limite, nenhuma fala cortada) e fidelidade (repetições, interjeições e cláusulas restauradas, ex.: "Oh, minha nossa, minha nossa." e "Que eu, moi, esta que vos fala, não posso acompanhá-los?"; o francês da Masha mantido).
- **Certeza total provada:** lista de todos os BDAT do jogo do Arthur (base + update 2.2.1 + DLC 1–4) comparada nome a nome com o pacote — nenhum texto exibível fora da V6.5; as tabelas raiz de dados (btl, des, dlc, evt, fld, map, mnu, prg, qst, sys, zzz) foram abertas por dentro e só contêm IDs internos, sem texto exibível.
- Crédito na tela inicial atualizado para V6.5. Testada e aprovada pelo Arthur no Switch.

## Porcentagem traduzida por categoria

Medição célula a célula sobre a V6.5 Final: 71.985 textos visíveis ao jogador, dos quais 64 são placeholders não exibidos (DUMMY/japonês), restando **71.921 textos medidos** (medição da V6.4 acrescida das 809 células de DLC traduzidas na V6.5). Cada texto foi classificado em: **(a)** em português; **(b)** inglês mantido por decisão do Arthur (Blade/Drivers, nomes de inimigos/espécies, loanwords/jargão, interjeições, siglas e nomes próprios); **(c)** inglês residual não decidido; **(d)** neutro/sem idioma (símbolos e nomes inventados sem componente inglês). Na V6.5, **(c) = 0**: não sobrou inglês residual.

A porcentagem é declarada pelos **dois pontos de vista**:

- **Visão decisão — 100% concluído:** conta (a)+(b) sobre (a)+(b)+(c). O inglês que resta é só o que o Arthur decidiu manter.
- **Visão estrita — 99,03% em português:** conta só (a) sobre (a)+(b)+(c). Os 0,97% restantes são as 686 células mantidas em inglês por decisão.

| Categoria | Textos visíveis | (a) PT | (b) Mantido por decisão | (c) Resíduo | (d) Neutro | Estrita (só PT) | Decisão (concluído) |
|---|---:|---:|---:|---:|---:|---:|---:|
| História principal | 11.739 | 11.349 | 207 | 0 | 183 | 98,21% | 100% |
| Conversas com NPCs | 5.405 | 5.334 | 16 | 0 | 55 | 99,70% | 100% |
| Missões normais (diálogos) | 17.729 | 17.249 | 115 | 0 | 323 | 99,34% | 100% |
| Diálogos de missão | 10.478 | 10.173 | 79 | 0 | 226 | 99,23% | 100% |
| Outros eventos (heróis, perguntas, campo) | 5.957 | 5.821 | 55 | 0 | 81 | 99,06% | 100% |
| Balões de NPC (autotalk) | 2.213 | 2.211 | 0 | 0 | 2 | 100% | 100% |
| Campo e falas automáticas | 2.678 | 2.648 | 16 | 0 | 14 | 99,40% | 100% |
| Batalha: Artes e skills | 3.237 | 3.212 | 21 | 0 | 3 | 99,35% | 100% |
| Itens e nomes | 5.892 | 5.513 | 118 | 0 | 260 | 97,90% | 100% |
| Menus e sistema | 3.748 | 3.569 | 53 | 0 | 106 | 98,54% | 100% |
| Missões: nomes e descrições | 1.695 | 1.688 | 3 | 0 | 4 | 99,82% | 100% |
| DLC | 1.214 | 1.211 | 3 | 0 | 0 | 99,75% | 100% |
| **Total** | **71.985** | **69.978** | **686** | **0** | **1.257** | **99,03%** | **100%** |

## Prints

| | |
|---|---|
| ![Print 1](screenshots/print-01.jpg) | ![Print 2](screenshots/print-02.jpg) |
| ![Print 3](screenshots/print-03.jpg) | ![Print 4](screenshots/print-04.jpg) |
| ![Print 5](screenshots/print-05.jpg) | ![Print 6](screenshots/print-06.jpg) |
| ![Print 7](screenshots/print-07.jpg) | ![Print 8](screenshots/print-08.jpg) |
| ![Print 9](screenshots/print-09.jpg) | ![Print 10](screenshots/print-10.jpg) |
| ![Print 11](screenshots/print-11.jpg) | ![Print 12](screenshots/print-12.jpg) |
| ![Print 13](screenshots/print-13.jpg) | ![Print 14](screenshots/print-14.jpg) |
| ![Print 15](screenshots/print-15.jpg) | ![Print 16](screenshots/print-16.jpg) |
| ![Print 17](screenshots/print-17.jpg) | ![Print 18](screenshots/print-18.jpg) |
| ![Print 19](screenshots/print-19.jpg) | ![Print 20](screenshots/print-20.jpg) |
| ![Print 21](screenshots/print-21.jpg) | ![Print 22](screenshots/print-22.jpg) |
| ![Print 23](screenshots/print-23.jpg) | ![Print 24](screenshots/print-24.jpg) |
| ![Print 25](screenshots/print-25.jpg) | ![Print 26](screenshots/print-26.jpg) |
| ![Print 27](screenshots/print-27.jpg) | ![Print 28](screenshots/print-28.jpg) |
| ![Print 29](screenshots/print-29.jpg) | ![Print 30](screenshots/print-30.jpg) |
| ![Print 31](screenshots/print-31.jpg) | ![Print 32](screenshots/print-32.jpg) |
| ![Print 33](screenshots/print-33.jpg) | ![Print 34](screenshots/print-34.jpg) |
| ![Print 35](screenshots/print-35.jpg) | ![Print 36](screenshots/print-36.jpg) |

## Instalação

1. Baixe o zip da versão desejada (recomendado: **V6.5 Final**).
2. Passe o zip inteiro para o cartão SD — um arquivo só vai rápido; não tente passar os mais de 4 mil arquivos soltos pela rede. Nos testes foi usado o **FTPD** no Switch para transferir o zip.
3. (Opcional, recomendado) Renomeie a pasta atual `atmosphere/contents/010074F013262000` para `010074F013262000_bak`, como backup para voltar atrás em segundos.
4. No **DBI**, abra o zip com **A** — dentro dele aparece a pasta `atmosphere`. Pressione **+** sobre ela e escolha **Copy**. Volte para a **raiz do cartão SD**, pressione **+** e escolha **Paste**. A pasta `atmosphere` mescla com a sua e os arquivos caem em `atmosphere/contents/010074F013262000/...`. (Foi o método que funcionou nos testes; o NX-Shell não extraiu o zip.)
5. Reinicie no Atmosphere e abra o jogo com o idioma em **inglês** — a tradução entra por cima dos textos em inglês (`romfs/bdat/gb`).

## Detalhes técnicos

- Title ID: `010074F013262000`
- Formato: Atmosphere LayeredFS + plugin Skyline (`libxc3_file_loader.nro`, já incluso no pacote).
- Os `.bdat` são tabelas binárias da Monolith Soft: linhas com ID, colunas tipadas e textos UTF-8 com códigos de controle (ex.: `[ML:undisp]`) e quebras de linha pensadas para a caixa de diálogo. Não são editáveis como texto puro.
- Glossário consistente com a tradução original: Colônia, Cidade, Rainha, Cônsul, Relógio de Chamas, éter, Classe, Herói, Afinidade, Artes, Guia, Retorno ao Lar, Fusão e Ataque Combinado; mantidos Blade, Drivers, Ferronis, Levnis, Ouroboros, Moebius, Keves, Agnus, Nopon e Iris.
- Diferença de método entre versões: v1/v2/v3 remontam a tabela de textos do zero (funciona nos diálogos, quebra nos arquivos `game/`); v3.1 preserva o arquivo original e só substitui/acrescenta textos.

## Arquivos e SHA-256

| Arquivo | Versão | SHA-256 |
|---|---|---|
| `Traducao_Xenoblade_Chronicles_3_V-3.3.9b_0_ipkz.zip` | Original do Mafra, como recebido | `27f293395fceb0dc7ba7cb42eb543b6c8dfac6d43f5f7f6c0fea71599f4cb69f` |
| `TraduXC3V1.zip` | v1 — diálogos NPC/missões | `1e6551ac7f4ec754cbb51fe103d50cc8eb221b8c7f2ef1ab0b6280d24d5966b6` |
| `TraduXC3V2.zip` | v2 — + balões ambiente e evento | `7d13d544228b5fd45cef51a6b34bd62c10365d04752c44bef8da18481af4425f` |
| `TraduXC3V3.zip` | v3 — **quebrada, não usar** (só registro) | `ab322cd81487d8bce99b7079304d181cb62f1b232a37712487ded00699d683bf` |
| `TraduXC3V3.1.zip` | v3.1 — + artes/classes/itens/descrições | `f2a7687fd33dd2510185bb4d6855308afb2e3b5e5da7312cf59a89193e12a6dd` |
| `TraduXC3V3.2.zip` | v3.2 — + nomes de itens/Artes/skills | `e7e01a6331a826407b39eb84e9a206f0ae671c97791e9032f63480f1da090a46` |
| `TraduXC3V4.zip` | V4 — autotalk corrigido | `5eea6cb2a80f802f9d943c5f3c2c0d312db1d1871fd950b5deaba623b64ae4e5` |
| `TraduXC3V5.zip` | V5 — sobras de campo e menus | `fcc7f289227ce14a0d377978e9496381886882729ced3881bdba91b07278c5f0` |
| `TraduXC3V5.1.zip` | V5.1 — sobras curtas | `4778657347bd2098a86321da662e1374ffcbbc69d21dff554482efd993c5402c` |
| `TraduXC3V5.2.zip` | V5.2 — linhas curtas restantes, 99,9% | `5c23b8b91aaec9d7da24ac654aec7f3c46b3be7e05b0b6ba46c4ccb22fa0ea9c` |
| `TraduXC3V5.3.zip` | V5.3 — correção de 213 arquivos (balões vazios/códigos), 99,9% | `6a9e6ed05e25155b10f27f586bbfdd797cb79368a43961403861dbdf41f79543` |
| `TraduXC3V5.4.zip` | V5.4 — revisão integral das legendas principais, 99,9% | `52914911029e905c84e1ccd9cc324f31d79249d93336ecad8ade928a5f3ef6c3` |
| `TraduXC3V6.zip` | V6 — últimas falas + dedicatória nos créditos, 99,9% | `bd4340dde90910bfd281fd74e487615eadde7fc867698b928c7888df8397ed10` |
| `TraduXC3V6.1.zip` | V6.1 — correção ortográfica (24 células), 99,9% | `6a5c6d30167e009fd9c7341d50a00d4cfaf5e69d7ba0253c8ac28bc4a4ec486a` |
| `TraduXC3V6.2.zip` | V6.2 — auditoria profunda (940 células), 99,9% | `9fa502248c8938622115c35fd3b06cbce05a68b02ce3ee17343d4c99042cf007` |
| `TraduXC3V6.3.zip` | V6.3 — resíduo em inglês traduzido (505 células) | `e2fb2fe87ddc38fb5fea52173dd04257abf9cc2979b4462312e518707efd6d0c` |
| `TraduXC3V6.4.zip` | V6.4 — últimas 136 células de resíduo corrigidas; 100% concluído (decisão) / 99,02% estritamente em PT | `b2a21f2197a2aacebc0f93c98180d2abfb55636eb4720b4d1399de1f984dcd3c` |
| `TraduXC3V6.5.zip` | V6.5 Final — DLC completo (57 arquivos, 814 falas), fidelidade e caixa de texto revisadas; 100% concluído (decisão) / 99,03% estritamente em PT | `b903e4548d9145ac46f7cfb4bfd29028b0b029cdc71280885e0b01d57e3935da` |

## Reportar problemas

Achou fala estranha, cortada ou texto estourando botão? Abra uma issue com foto da tela e onde aconteceu (colônia/missão/menu) que a correção entra numa próxima versão.
