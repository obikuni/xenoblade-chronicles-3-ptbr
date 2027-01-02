# Changelog

## V6.5 Final — 01/01/2027 (Escravo)
- Fala da Masha (DLC) em inglês achada pelo Arthur jogando revelou 57 arquivos de diálogo de DLC que nunca estiveram no pacote (Ino, Masha, desafios nq5001–5003): 814 falas traduzidas a partir dos arquivos originais extraídos do jogo dele, mais 5 títulos genéricos de NPC. Revisões de caixa de texto (41 falas estouravam legenda/diálogo; 814/814 dentro do limite) e de fidelidade (repetições/interjeições/cláusulas restauradas, francês da Masha mantido), testadas por ele no Switch. Cobertura provada nome a nome contra base + update 2.2.1 + DLC 1–4, tabelas raiz de dados abertas por dentro (só IDs internos): nenhum texto exibível fora do pacote. Porcentagem pelos dois pontos de vista: 100% concluído contando o inglês mantido por decisão e 99,03% estritamente em português. Somente a última versão lançada leva o nome "Final", especificando a versão.

## V6.4 — 31/12/2026 (Escravo)
- Medição correta da porcentagem traduzida, refeita do zero célula a célula sobre os textos visíveis ao jogador (71.112 textos medidos), achou 136 células de inglês residual que nenhuma auditoria anterior tinha listado; as 136 foram corrigidas seguindo as decisões do Arthur (traduzidos frases, títulos, lugares, itens e rótulos de sistema; mantidos Blade/Blades e Driver/Drivers, nomes de inimigos/espécies, loanwords, interjeições, siglas e nomes próprios). Porcentagem declarada pelos dois pontos de vista: 100% concluído contando o inglês mantido por decisão e 99,02% estritamente em português. Somente a última versão lançada leva o nome "Final", especificando a versão.

## V6.3 — 31/12/2026 (Escravo)
- Lista completa do resíduo em inglês (388 termos) revisada pelo Arthur, que decidiu grupo a grupo: 505 células alteradas em 205 arquivos. Traduzidos: frases escapadas, títulos/modos/artes/bônus/sistema, lugares com genérico em inglês e itens/ingredientes. Mantidos por decisão dele: Blade/Blades e Driver/Drivers (Xenoblade Chronicles 2), nomes de inimigos/espécies, loanwords, interjeições, siglas e créditos. Somente a última versão lançada leva o nome "Final", especificando a versão. 99,9% traduzido.

## V6.2 — 31/12/2026 (Escravo)
- Auditoria profunda em etapas: 940 células em 151 arquivos — 478 células em inglês/híbrido herdadas traduzidas, 33 correções ortográficas novas e glossário padronizado (Retorno ao Lar, Curandeiro, Agressão↑, Aggroro restaurado). Jargão mantido (buff/debuff, rank, AOE). 99,9% traduzido.

## V6.1 — 31/12/2026 (Escravo)
- Correção ortográfica de auditoria completa: 24 células (ex.: "nõo" → "não" nas falas da Manana, híbridos PT/EN). 99,9% traduzido.

## V6 — 19/12/2026 (Escravo)
- Últimas falas visíveis em inglês traduzidas (missões, campo) e textos curtos de sistema/menus/tutoriais/títulos restantes. Dedicatória nos créditos pós-jogo: projeto iniciado por Rodrigo Mafra, finalizado pela I.A. "Escravo" de Obikuni (Arthur Felippe). Confirmada no Switch. 99,9% traduzido.

## V5.4 — 19/12/2026 (Escravo)
- Revisão integral das 17.446 falas da história principal do Mafra: 1.310 correções em 448 arquivos (codificação ã/õ quebrada em 185 falas de missões de herói, acentuação, concordância, pontuação, espaçamento, restos em inglês incl. 2 falas de campo, glossário, linhas longas requebradas). Termos do Mafra mantidos (Guia, Retorno ao Lar, Fusão). Confirmada no Switch.

## V5.3 — 19/12/2026 (Escravo)
- Correção de 213 arquivos de missões secundárias/conversas com cabeçalho da tabela de textos quebrado (balões vazios, número 3958 e códigos nas escolhas). Remontados do original com método que preserva os bytes; confirmado no Switch na missão "A Difficult Transition".

## V5.2 — 19/12/2026 (Escravo)
- 370 linhas curtas restantes traduzidas (varredura fina contra o pacote original).

## V5.1 — 19/12/2026 (Escravo)
- 225 textos curtos restantes traduzidos (falas de campo/baú, nomes, descrições). 99,9% traduzido.

## V5 — 19/12/2026 (Escravo)
- 90 textos restantes traduzidos (falas automáticas de campo, menus, eventos).

## V4 — 19/12/2026 (Escravo)
- Correção do autotalk: a remontagem antiga quebrava os diálogos automáticos ("!" dourado); refeito preservando o arquivo original, balões dourados e normais confirmados funcionando e traduzidos no Switch.
- Crédito na tela inicial: "Traduzido pelo Escravo de Obikuni - V4".

## v3.2 — 19/12/2026 (Escravo)
- Tradução de 9.176 nomes curtos de itens, Artes, skills, classes e sistema que tinham escapado da v3/v3.1.
- Confirmada no Switch: boot normal, quase tudo traduzido. Versão recomendada.

As versões de complemento até a V6 são de 19/12/2026 e as V6.1 a V6.4 de 31/12/2026, feitas por Escravo (IA) a partir do pacote original do Mafra, e testadas/aprovadas por Arthur (obikuni) no próprio Switch.

## v3.1 — método corrigido (em teste)
- Os 5.512 textos da v3 (artes, classes, itens, sistema, descrições de missão e falas soltas), com prioridade para as descrições de missões secundárias, remontados com método novo.
- Método novo: preservar o arquivo original byte a byte; substituir o texto no lugar quando a tradução cabe, ou acrescentá-la ao final da tabela de textos atualizando o ponteiro quando é maior. Nada reordenado, nada removido.
- 101 arquivos remontados com esse método.
- Teste no Switch: `quest.bdat` isolado passou do carregamento e mostrou nome e descrição das missões traduzidos corretamente. Pacote completo em teste de boot/artes/classes/itens.

## v3 — QUEBRADA, não usar
- Tradução dos 5.512 textos restantes: pasta `game` (4.881 textos — artes, classes, itens, sistema, descrições de missão) e 631 falas soltas achadas nas pastas de evento.
- Remontagem pelo mesmo método da v1/v2 (tabela de textos refeita do zero, strings reordenadas).
- Resultado no Switch: crash logo no boot, sem mostrar o "carregando". Com o `quest.bdat` isolado sobre a v2, o jogo abria, mas nomes e descrições de missão ficavam em branco.
- Diagnóstico: nos arquivos `game/`, o jogo busca os textos de um jeito incompatível com a reordenação da tabela de strings. Corrigido na v3.1.
- Mantida neste registro apenas para documentar o processo e o erro. Não instalar.

## v2 — balões ambiente + evento restante (confirmada funcionando)
- Varredura de conferência nas pastas que a v1 não cobriu achou diálogo de fora:
  - balões de conversa ambiente dos NPCs (`game/autotalk`): 2.210 falas;
  - evento `evt/ev40`, ainda inteiro em inglês: 144 falas.
- Conferência das pastas `ask`, `cq`, `fev` e `sq`: já estavam em português no pacote original.
- Teste no Switch: "carregando" na tela de loading e jogo rodando, menus já traduzidos (menus principais já vinham traduzidos pelo Mafra).

## v1 — diálogos de NPC e missões
- Tradução das 29.956 falas de diálogo que estavam em inglês:
  - conversas de NPC (`evt/tlk`, 1.440 arquivos);
  - missões normais (`evt/nq`, 1.158 arquivos);
  - diálogos de missão (`evt/tq`, 475 arquivos).
- As 3.743 falas que já estavam em português ficaram intactas.
- Parser/escritor próprio de `.bdat`; tradução em lotes por conversa para manter contexto; remontagem validada arquivo por arquivo (2.785 arquivos), preservando IDs, códigos `[ML:...]` e quebras de linha.
- Glossário fixado a partir da tradução original para manter consistência de termos.
- Teste no Switch: diálogos de NPC/missão em português, versão considerada boa.

## Original v3.3.9b (Rodrigo Mafra)
- Tradução parcial recebida: história principal, menus principais e grande parte dos eventos em PT-BR; diálogos de NPC/missão, balões ambiente, descrições, artes, classes e itens ainda em inglês.
- Feita manualmente, linha por linha — o autor declara no tópico da E4T que o projeto dele é 0% IA e que não apoia IA para acelerar o projeto pessoal dele. Este fork com IA é não-oficial.
- Pacote LayeredFS para Atmosphere (title ID `010074F013262000`), para a versão 2.2.0 do jogo, com fontes e plugin Skyline inclusos.
- Fonte: https://e4t.com.br/topico/54-traducao-xenoblade-chronicles-3-future-redeemed/
- Arquivo original preservado sem alterações, com os devidos créditos ao Mafra.
