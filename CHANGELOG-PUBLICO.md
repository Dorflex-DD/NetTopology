## v3.0.115 — 2027-01-01

- Na redundância, o Antes e o Depois saem em folhas separadas, cada um na largura inteira e com os equipamentos no mesmo lugar.
- As portas ficam afastadas umas das outras, os membros do stack aparecem lado a lado e nenhum fio passa colado em outro nem atrás de etiqueta ou quadro. O cabo do acesso direto ao core contorna a distribuição.
- A folha é A3 sempre que o desenho cabe. Com muitas portas, ela passa para A2, A1 ou A0, e a letra continua do mesmo tamanho.
- Em Melhorias de Ligações, a porta Gigabit em cobre que já está em uso fica no lugar. Só o lado FastEthernet muda para uma porta Gigabit livre do próprio switch.
- Se a porta livre só aceita SFP, o documento pede um módulo SFP de cobre (RJ45) para essa porta. Antes da compra, confira no modelo do switch se ele aceita o módulo.
- O MCP informa esse módulo no campo modulo e recusa a troca da porta Gigabit em cobre por uma porta SFP do mesmo switch.

## v3.0.114 — 2027-01-01

- No desenho de redundância, o cabo entre dois equipamentos que ficam um abaixo do outro desce reto. A porta de cima e a de baixo ficam na mesma linha, inclusive quando um dos equipamentos tem mais cabos.
- O desenho de redundância pode destacar as portas de 100 Mb/s. O botão Mostrar 100 Mb liga e desliga o destaque e inclui a lista desses cabos.
- Em Melhorias de Ligações, o botão Gigabit passa a se chamar FastEthernet, porque mostra as ligações a 100 Mb/s que precisam de melhoria. O aviso que cobria o desenho foi retirado.

## v3.0.113 — 2027-01-01

- Na redundância, um core em stack vale como dois cores. Cada distribuição recebe um cabo em dois chassis diferentes do stack.
- O desenho de redundância mostra o Antes e o Depois lado a lado, com as portas de cada cabo, os cabos novos e o que ainda falta.
- Em Melhorias, duas portas Gigabit a 100 Mb/s ficam nas mesmas portas, com o pedido de conferir o cabo. Só a ponta limitada a 100 Mb/s muda para uma porta Gigabit livre do próprio switch.
- As portas indicadas em um mesmo switch ficam próximas umas das outras, para facilitar a passagem dos cabos. Os cruzamentos entre cabos têm a lombada em todos os desenhos.
- O MCP traz instruções mais curtas para montar cada desenho. Ele recusa uma troca de porta inválida e explica o que corrigir.
- A aba Diagnóstico foi retirada.

## v3.0.112 — 2027-01-01

- No desenho em Cascata de Melhorias, a pilha de switches fica inteira dentro da folha e separada do equipamento ao lado.
- Cabos paralelos entre os mesmos dois switches aparecem lado a lado, e cada ponta recebe a cor da sua porta.
- Ao reler uma coleta ainda em gravação, o aplicativo conserva os equipamentos já lidos e não duplica o arquivo. Coletas de mesmo nome vindas de pastas diferentes ficam com nomes distintos.
- No estudo de redundância, um switch reconhecido como distribuição só pela posição pede confirmação do papel antes de receber cabos. O par vPC comprovado completa a dupla de destinos.
- O MCP informa qual campo corrigir quando o pedido chega em formato inválido e avisa quando o desenho não mostra todas as ligações.
- Um aviso de ligações não confirmadas só aparece quando há ligação de hoje no estudo, com a quantidade exata.
## v3.0.111 — 2027-01-01

- Nos desenhos, os switches de um stack aparecem um sobre o outro, com a série abaixo do modelo de cada chassi identificado.
- Em Melhorias, duas portas Gigabit a 100 Mb/s ficam em âmbar. A porta limitada a 100 Mb/s fica em vermelho e a ponta que suporta Gigabit fica em verde.
- Consulte no MCP a velocidade informada por cada ponta e a capacidade de cada porta. O filtro somenteLentas seleciona as ligações candidatas a melhoria.
- Ao reabrir um estudo sem ligações para atualizar, o aplicativo conserva o painel de trunks gerado pelo MCP.
- O guia incluído no aplicativo orienta o agente a gerar o mapa, avaliar a mudança para Gigabit e examinar a redundância em pedidos separados.

## v3.0.109 — 2027-01-01

- Veja a porta física nas duas pontas de cada cabo no desenho de redundância. O contorno acompanha a cor do cabo.
- Confira os cabos paralelos de cada par vPC, o grupo de portas e o enlace de controle em linhas separadas.
- Abra a vista ampliada do desenho em X no aplicativo ou no relatório exportado pelo MCP.

## v3.0.108 — 2027-01-01

- Em Melhorias de Ligações, abra Redundância para comparar a rede atual com a proposta em X. Confira se cada acesso chega a duas distribuições diferentes e cada distribuição a dois cores.
- Simule a perda de um switch ou cabo para ver quais acessos mantêm um caminho até o core. Uma pilha conta como um destino, mesmo com vários cabos.
- Nos pares vPC identificados, o desenho mostra o domínio e o agregado de portas. O cabo de keepalive aparece na tabela como controle e fica fora dos caminhos de dados.
- Veja as portas sugeridas nas duas pontas. Os cabos em azul entram na simulação e as ligações em laranja ficam pendentes de definição.
- A opção Gigabit procura portas livres nos mesmos equipamentos para as ligações abaixo de 1 Gb/s. Quando falta capacidade, o relatório indica quantas portas são necessárias.
- Escolha Cascata ou Estrela e os dados dos equipamentos. Gere o relatório pela janela ou pelo MCP integrado ao aplicativo.

## v3.0.107 — 2027-01-01

- Melhorias de Ligações mostra o que fazer em cada ponta de uma ligação lenta. Se só uma ponta tem porta Gigabit livre, ela aparece como candidata até a outra ponta estar pronta.
- Quando faltam portas, a proposta indica quantas faltam e quantas conexões Gigabit o switch substituto deve atender, mantendo os vizinhos e as fibras em uso.
- A cascata alinha os equipamentos em colunas. As portas acompanham os cabos com texto regular e fundo branco por padrão.

## v3.0.106 — 2027-01-01

- O desenho de Melhorias pode mostrar cada membro da pilha lado a lado, etiquetas preenchidas com a cor da ligação e a legenda grande acima do desenho. Os desenhos atuais continuam iguais quando essas opções não são pedidas.
- A ligação de hoje e a ligação proposta aparecem juntas, com cores próprias. O quadro de portas pinta também a porta proposta de uma ligação nova.

## v3.0.105 — 2027-01-01

- Melhorias de Ligações abre em cascata e oferece a opção Estrela em Dados do documento. O projeto guarda a escolha para a próxima abertura.
- As portas acompanham a direção dos cabos na tela e nas exportações. O estudo Gigabit distingue os cabos em análise, as ligações existentes de referência e os casos ainda sem uma troca definida.

## v3.0.104 — 2027-01-01

- A consulta de ligações do MCP pode estudar uma segunda conexão por outro vizinho, sem remover o cabo de 100 Mb/s. Mostra as portas, a ligação de apoio e o que ainda precisa ser verificado.
- O estudo identifica os membros de uma pilha pelo inventário, sinaliza portas disputadas com o plano Gigabit e compara os caminhos físicos ao retirar um cabo ou um vizinho.

## v3.0.103 — 2027-01-01

- Melhorias de Ligações mantém os dois equipamentos do cabo ao sugerir portas Gigabit. Mostra onde há uma vaga compatível, onde falta capacidade e onde as duas portas já suportam a velocidade.
- As caixas de Melhorias mostram nome, modelo e número de série por padrão, inclusive por membro de uma pilha. É possível escolher os campos, incluir IP ou versão e guardar a seleção no projeto.
- O MCP permite gerar apenas o documento de Melhorias ou escolher os formatos do mapa. A leitura de projetos e a organização dos cabos aproveitam os cálculos já feitos.
- A leitura do inventário reconhece o número de série e a versão em mais formatos de saída de switches Dell.

## v3.0.102 — 2026-12-31

- Os cartões dos mapas mostram o ícone e o nome. Dados técnicos ficam nas fichas e dicas, e as portas ficam nos cabos. Pontos de acesso estimados sem identificação ficam no diagnóstico.
- Se o equipamento não tem tipo identificado, o mapa usa siglas do nome, como RO, SW, AP e SRV, para escolher um ícone. Escolhas manuais e identificação técnica têm prioridade.
- Melhorias de Ligações usa a largura da janela para a prévia. O botão Editar abre e recolhe os controles sem perder as escolhas.
- Os equipamentos e ícones mantêm a mesma escala nos quadros de ligações atuais e recomendadas. A caixa reserva espaço para o maior conteúdo do documento.
- O quadro de trunks separa origem, porta de origem, porta de destino, destino e ação. As portas seguem a ordem física mesmo com tipos de cabo diferentes.
- A Central de Exportação oferece PDF, Excel, Word, CSV, JSON, HTML, PNG, SVG, TIFF, Visio e draw.io para Melhorias. O Visio e o draw.io recebem cada página como imagem.
- A análise preserva a velocidade em operação e mostra os trunks ativos mesmo quando nenhuma ligação precisa de aumento de velocidade.
- As listas começam pelo núcleo da rede e agrupam as interfaces por equipamento, membro, slot e número de porta.
- Melhorias de Ligações preserva os trunks em operação e procura vagas no próprio switch antes de propor um remanejamento.
- O mapa físico organiza as ligações em linhas retas e separa a autoria do objetivo no cabeçalho. A ficha traz o modelo identificado pelo LLDP.
- O zoom do mapa permite afastar além de 5% e ampliar além de 400%. Use Ctrl+0 para ajustar à janela.
- O perfil Cisco IOS solicita a tabela e os detalhes do LLDP. A leitura identifica vizinhos sem porta local e orienta como completar a coleta.
- O quadro de portas mostra a situação atual, os trunks que mudam, os que permanecem e os destinos livres. É possível incluir um equipamento apenas na lista.

## v3.0.101 — 2026-12-31

- A nova aba Melhorias de Ligações reúne as ligações de hoje, as conexões recomendadas e a situação de cada porta. Use Sugerir para incluir as ligações abaixo de 1 Gb/s, ajuste os equipamentos e as portas, confira a prévia e salve o PDF. As escolhas ficam no projeto.
- O NetTopology monta um documento em PDF A3 com as ligações de hoje, as conexões recomendadas e o padrão de portas. Cada quadro tem objetivo, legenda, tabela numerada e o bloco de autoria. As conexões recomendadas ficam só no documento e não alteram a coleta. Também disponível em gerar_mapa e em draw --stdin.
- Na conexão recomendada sem porta definida, o NetTopology escolhe uma porta livre de 1 Gb/s ou mais, com preferência para as SFP. A tabela informa se a porta está livre, desativada, em uso ou se outra mudança a libera.
- O painel do documento mostra as portas em duas fileiras, ímpares em cima e pares embaixo, com as SFP separadas à direita e os trunks fora do padrão destacados.
- No documento, os equipamentos ficam em uma grade para as ligações saírem retas, com a porta nas duas pontas. Quando a porta SFP está vazia, a tabela pede o módulo e a velocidade.
- As ligações entre equipamentos frente a frente ficam retas no mapa.
- Clique com o botão direito em um cabo para escolher a cor da ligação. A cor vale na tela, na legenda, no projeto e nas exportações.
- O equipamento mostra no mapa quantas portas estão livres. A nova ferramenta listar_portas informa as portas livres, em uso e desativadas.

## v3.0.100 — 2026-12-31

- O mesmo NetTopology.exe abre a janela do aplicativo e atende um cliente MCP em segundo plano. Use o argumento mcp para consultar equipamentos e enlaces, gerar mapas ou abrir projetos.
- O comando draw recebe coletas diretamente e cria PDF, PNG, SVG, HTML, projeto e resumo em uma pasta nova.
- O pacote traz o guia AGENTS.md. O MCP permite escolher as pastas de leitura e gravação e avisa quando duas coletas têm o mesmo nome.

## v3.0.99 — 2026-12-30

- Na lista de Roteamento, cada sessão começa com o nome do equipamento e a interface local. A segunda linha mostra o protocolo, o IP do vizinho e a VRF quando informados. A ficha mantém os endereços de origem e do vizinho em colunas separadas.

## v3.0.98 — 2026-12-30

- Engenharia passa a ser o estilo inicial do mapa. O painel reúne Engenharia, Físico, Cartões, Lucidchart e Engenharia Visio. Cartões é o novo nome do antigo Padrão. Os projetos salvos mantêm o estilo original.
- As etiquetas mostram a interface e as marcas de trunk ou acesso, com espaço para o texto nas duas orientações. Os endereços IP ficam separados das portas no mapa e nas exportações.
- No inventário, cada membro da pilha tem sua própria ficha com modelo, número de série, função e componentes disponíveis na coleta.
- Em Roteamento, a lista mostra o protocolo, o vizinho e a VRF na primeira linha. O equipamento e a interface aparecem abaixo, com quebra de linha para nomes longos.

## v3.0.97 — 2026-12-30

- Arraste a barra de título até o topo para maximizar. Com o ajuste de janelas do Windows ativo, solte em uma lateral para ocupar metade da tela ou em um canto para ocupar um quarto.
- O painel físico do inventário abre com todos os membros da pilha, um abaixo do outro. Selecione um membro para ver só as portas dele e use Todos para voltar à pilha completa.
- Os rótulos das portas aproveitam a largura disponível e acompanham a escala do monitor para melhorar a nitidez.
- A lista de módulos elimina repetições idênticas da coleta. O painel distingue encaixes vazios confirmados de portas sem informação sobre o meio físico.

## v3.0.96 — 2026-12-30

- Arraste a janela pela barra de título e solte no topo do monitor para maximizar. Se afastar o ponteiro da borda antes de soltar, a janela continua no tamanho normal.
- No mapa, as etiquetas mostram a porta e a indicação de trunk. Os cartões agrupam as portas por tipo. Consulte a velocidade de cada porta no inventário.
- O desenho reserva espaço para as etiquetas, os grupos de portas e as curvas dos cabos. O contorno laranja identifica a ponta bloqueada pelo STP.
- A leitura da coleta reconhece mais equipamentos de rede e subinterfaces. O minimapa mantém a preferência de cada projeto.

## v3.0.95 — 2026-12-29

- A barra inferior do mapa ficou mais compacta. Zoom, Ajustar e Vizinhos continuam à mão. O seletor de localidades aparece quando há mais de uma localidade ou um filtro para desfazer.
- Na lateral do mapa, use Organização para reorganizar os equipamentos e Estilo do mapa para mudar o desenho. Em Exibir, a seção Editar no mapa abre a legenda dos cabos e o cabeçalho.

## v3.0.94 — 2026-12-29

- As etiquetas de portas mantêm o contorno ao afastar o mapa e ao selecionar cabos. No mapa vPC, as interfaces do peer-link e do keepalive aparecem contornadas nas duas pontas.
- Os mapas usam novos ícones de rede e respeitam a escolha manual do ícone de cada equipamento. O estilo escolhido acompanha os desenhos de VPN, WAN, roteamento e vPC.
- A organização automática mantém os pares vPC juntos e separa melhor os cabos, os grupos de portas e os port-channels. As lombadas ajudam a distinguir os cruzamentos.

## v3.0.93 — 2026-12-29

- No estilo Engenharia Visio, as etiquetas das interfaces ficam centralizadas sobre os cabos horizontais e verticais. O fundo protege o nome da porta para facilitar a leitura no mapa e nas exportações.
- Nos cabos verticais retos com espaço suficiente, o nome de cada porta fica no centro da sua metade do cabo. O espaço central fica livre para o port-channel.

## v3.0.92 — 2026-12-29

- Escolha Engenharia Visio na lateral do mapa para usar símbolos de rede em fundo claro, com as interfaces físicas junto aos cabos. O projeto guarda o estilo escolhido.
- Cada porta física recebe um contorno fino. Os equipamentos exibem os dados disponíveis de Engenharia, incluindo VLANs, trunks, vPC, STP e velocidades, conforme as opções do mapa.
- Em redes compatíveis, a organização automática posiciona os vizinhos ao redor do equipamento central ou do par vPC. As posições manuais continuam disponíveis.
- As elipses dos port-channels acompanham o grupo de cabos. O nome fica em pé nas elipses verticais e na horizontal nas demais, inclusive nas exportações.

## v3.0.91 — 2026-12-28

- As portas nos cabos mostram (T) para trunk e (A) para acesso, em letra pequena, no mapa e nas exportações do desenho. Sem o modo informado pela coleta, a porta fica sem marca.
- Os cabos do mapa ficam mais separados entre si e mais afastados dos equipamentos. As portas da mesma face mantêm a mesma distância.
- Com o mapa afastado, os nomes dos equipamentos têm um só tamanho e não partem palavras. O nome da sala procura um espaço livre de cabos.
- O Painel e o Início ficam centralizados em janelas largas, sem cortar o conteúdo à direita.
- Maximizar, restaurar e redimensionar a janela aproveitam a tela já montada. A busca nos logs reaproveita o índice da coleta aberta.
- As janelas internas recebem o teclado ao abrir e devolvem o foco ao fechar. O aplicativo avisa quando a exportação da documentação é cancelada.

## v3.0.90 — 2026-12-27

- A central de exportação reúne mapas e tabelas e indica o alcance dos filtros. As tabelas oferecem Excel, PDF, CSV e JSON.
- O mapa aguarda o tamanho da janela e destaca os nomes dos equipamentos em zoom baixo. Ajustar e Vizinhos ficam junto ao zoom, e as camadas ficam na lateral.
- A comparação de portas CDP e LLDP reconhece nomes equivalentes em telefones IP e preserva diferenças reais.
- As fichas explicam quando há somente dados de vizinhança. A guia Portas mostra a quantidade e o mapa VPN corrige o nome da localidade.

## v3.0.89 — 2026-12-27

- Os 20 perfis de coleta incluem consultas de rotas. São 31 entradas novas no catálogo por fabricante e na coleta por SSH.
- No Cisco IOS, IOS-XE e NX-OS, a leitura das tabelas por VRF mantém separadas as redes com prefixos iguais.
- A conferência da coleta distingue a tabela global da consulta de todas as VRFs.

## v3.0.88 — 2026-12-27

- A abertura de coletas grandes e a gravação de projetos usam menos memória. Projetos salvos nas versões anteriores continuam compatíveis.
- O retorno ao mapa, ao painel, às tabelas e às consultas de VPN, vPC e roteamento reaproveita os dados da coleta aberta.
- O inventário preserva a seleção e a posição da lista ao voltar da ficha e atualiza os filtros ao trocar de local ou equipamento.
- O traçado de mapas com muitos enlaces e a navegação com zoom reaproveitam cálculos do desenho.

## v3.0.87 — 2026-12-27

- O mapa de roteamento mostra os IPs de origem e dos vizinhos, as interfaces de cada sessão e as redes usadas via cada próximo salto. Os anúncios e recebimentos BGP ficam separados das rotas instaladas.
- Novos filtros permitem escolher as informações dos balões. As redes conectadas e as saídas estáticas ocupam quadros separados.
- Consultar IP identifica o prefixo mais específico por equipamento e VRF, mostra saídas alternativas e indica até onde a coleta permite acompanhar o caminho.

## v3.0.86 — 2026-12-26

- A abertura de coletas grandes e a navegação entre mapa, inventário e roteamento ficaram mais rápidas. O desenho reaproveita os trajetos durante o zoom e a navegação.
- Em Roteamento, os equipamentos com sessões confirmadas nas duas pontas compartilham uma ligação lógica. Os balões alinham as interfaces e os IPs. Cada linha abre a medição daquele equipamento.
- O EIGRP separa as observações por AS e distingue uma tabela com zero rotas de uma coleta sem prefixos por vizinho. Nas redes conectadas, o aplicativo identifica o IP da interface pelo prefixo e pela VRF quando a associação é única.
- HSRP, VRRP e GLBP passam a usar os mesmos dados de grupo, IP virtual, origem e função no desenho e no inventário do equipamento.
- No mapa vPC, cada par mostra os cabos do peer-link e do keepalive em linhas separadas. O keepalive aparece quando a coleta identifica a ligação direta nas duas pontas.
- Nos mapas de VPN, WAN e roteamento, cada ponta mostra a porta física quando a coleta permite identificá-la. Se as saídas usam o mesmo agregado, o equipamento mostra os membros conhecidos do grupo.
- O mapa indica quando falta a porta física do vizinho. As interfaces lógicas e os nomes dos túneis ficam nos balões e nas fichas.
- Os rótulos nos cabos mostram interfaces e endereços IP. Cada IP fica perto da ponta correspondente, inclusive ao inverter a origem do mapa.
- Cabos paralelos ocupam menos espaço nos mapas de rede, VPN, roteamento e vPC. O texto acompanha a direção do cabo e o desenho preserva as cores por equipamento e as lombadas nos cruzamentos.

## v3.0.85 — 2026-12-26

- VPN, WAN e Roteamento usam o mesmo desenho de equipamento do mapa L3. Ícones, cores, nomes e endereços acompanham o equipamento nos mapas, nas fichas e nas exportações.
- Os cabos paralelos de VPN e roteamento seguem caminhos separados. Cada descrição acompanha a direção do próprio cabo, inclusive na exportação.
- Em L1 e L2, as portas do mesmo port-channel ficam juntas. Os cabos ocupam caminhos separados e usam lombadas nos cruzamentos.
- A opção Cores por equipamento identifica cada vizinho e mantém a mesma cor nos cabos paralelos. No mapa físico com portas visíveis, o contorno âmbar indica o bloqueio STP. O vPC mantém as cores dos demais cabos ao destacar uma ligação.
- O mapa L3 organiza as saídas para reduzir cruzamentos e respeita os nomes das redes, as portas e os grupos de cabos na vista combinada. O app reaproveita o traçado ao exibir o mesmo desenho.
- Os balões mostram a origem de cada sessão e os dados de cada ponta. Vizinhos e membros de alta disponibilidade sem coleta própria aparecem em cinza.
- A identificação do fabricante agora desconsidera comandos que o equipamento rejeitou durante a coleta.

## v3.0.84 — 2026-12-26

- Os mapas de roteamento e IPsec seguem a organização do mapa L3. Os equipamentos ficam alinhados, com os dados de cada ponta em balões ligados aos enlaces.
- As linhas mostram o protocolo ou o nome do túnel. As lombadas indicam cruzamentos sem conexão.
- No acesso remoto, o mapa separa a origem, as redes do split tunnel, o pool configurado e os IPs atribuídos aos usuários quando disponíveis.

## v3.0.83 — 2026-12-26

- O mapa de roteamento reúne as sessões de cada equipamento e mostra em balões o IP de origem, a interface, a VRF quando identificada e os dados do vizinho.
- O mapa IPsec separa origem e destino na grade, com os endereços dos peers, os IPs do túnel e as redes de cada ponta.
- O acesso remoto mostra o endereço da WAN quando identificado, separado do pool dos usuários. O inventário de VPN também exibe o IP de origem.

## v3.0.82 — 2026-12-26

- Ao selecionar um equipamento no minimapa do Painel, o mapa abre centralizado nele desde a primeira vez. A posição leva em conta o espaço disponível depois que a tela do mapa aparece.

## v3.0.81 — 2026-12-26

- O Painel adapta os indicadores à coleta e permite abrir o mapa pela miniatura da rede.
- O inventário abre filtrado pelo tipo escolhido. A ocupação das portas físicas separa as portas em uso, livres e em outros estados.
- O Painel mostra sessões por protocolo, rotas, vPCs, port-channels e sincronismo de HA quando há dados disponíveis.
- As verificações separam falhas, divergências, dados incompletos e recomendações. O atalho de redundância abre o Diagnóstico.

## v3.0.80 — 2026-12-25

- A leitura de coletas grandes e a primeira consulta de VPN e roteamento ficaram mais rápidas. O zoom acompanha o cursor nos dois eixos.
- O Diagnóstico aponta possíveis sobreposições no mapa e permite copiar os comandos de coleta que faltam por grupo de equipamentos.
- O mapa em ângulo separa trechos de cabos sobrepostos quando há espaço e preserva os caminhos manuais.
- A tabela de enlaces, a ficha e as dicas dos cabos mostram a confiança da conexão com base nas evidências da coleta.
- Comparar coletas ganhou o filtro Cabos e uma aba no Excel para conexões novas, removidas ou alteradas.

## v3.0.79 — 2026-12-25

- O inventário mostra o IP antes do nome e reaproveita as linhas ao voltar à lista. Tabelas grandes de portas e enlaces carregam as células conforme a rolagem.
- A busca atualiza a seleção de linhas para exportação assim que o texto muda. Cada tabela preserva o próprio filtro.
- Ao arrastar ou ampliar o mapa, o aplicativo reaproveita os caminhos dos cabos. A leitura das sessões e rotas evita processar novamente tabelas físicas extensas.
- O zoom dos mapas de VPN e roteamento mantém o ponto sob o cursor quando as barras de rolagem aparecem.
- Os menus e as janelas usam medidas uniformes. O catálogo de comandos de coleta ajusta a altura ao tamanho da janela.

## v3.0.78 — 2026-12-24

- A barra de título deixa mais espaço para o nome do arquivo. Para buscar comandos ou equipamentos, use Ctrl+K ou Exibir → Buscar.
- Abrir e Salvar ficam no mesmo lugar nas abas. Os formatos de exportação aparecem na parte superior, junto às ferramentas da tela atual.
- Em Roteamento, alterne entre Tabela e Mapa para ver as sessões e rotas sem paginação. Abra uma ficha e volte à mesma seleção, com os filtros preservados.
- As telas e os mapas usam texto regular. A cor e o sublinhado identificam a aba ativa.
- A leitura de sessões e rotas ocorre em segundo plano e os resultados são reaproveitados ao trocar de aba.

## v3.0.77 — 2026-12-24

- Os menus da barra abrem para baixo, dentro da janela, com fundo sólido para facilitar a leitura.
- Em Arquivo, abra Configurações logo acima de Sair. A engrenagem e o acesso pelo menu Exibir continuam disponíveis.
- Em Abrir coletas, use Comandos CLI para consultar e copiar comandos por fabricante. Feche o catálogo para voltar aos arquivos, às localidades e às salas que você já preencheu.

## v3.0.76 — 2026-12-24

- A barra de comandos agora segue o mesmo padrão nas abas do visual moderno. Os ícones ficam agrupados por função e a aba ativa aparece sublinhada.
- No Painel, escolha a localidade e abra o mapa ou o diagnóstico pela barra. No vPC, alterne entre mapa e detalhes para salvar o desenho ou copiar a tabela.
- Em janelas estreitas, o Início fica compacto. No mapa de roteamento, os atalhos de vizinhos e da tabela de rotas ficam ao lado do zoom quando falta espaço na linha de categorias.

## v3.0.75 — 2026-12-24

- O mapa abre com os filtros de equipamento à esquerda. O filtro Switch deixa de incluir placas de rede que anunciam apenas a função de estação por LLDP.
- A visão Vizinhos distribui grupos grandes ao redor da origem e preserva o estilo do mapa. O resumo de portas agora abre pelo menu do switch.
- Equipamentos e inventário estão na mesma lista, com filtros por tipo, acesso à ficha e exportação na parte superior.
- Em Roteamento, use o zoom e alterne entre vizinhos e tabela de rotas. A coleta Cisco inclui a tabela de rotas IPv4.
- Ao salvar pela primeira vez ou usar Salvar como, o nome sugerido combina cliente, projeto ou título, local e revisão do cabeçalho.

## v3.0.74 — 2026-12-24

- Os mapas de VPN agora agrupam os equipamentos, os túneis e os usuários remotos em balões com contornos finos.
- Os dois membros do HA aparecem lado a lado. A visão IPsec mantém o estado dos seletores junto aos respectivos pares de redes.

## v3.0.73 — 2026-12-24

- A nova aba Painel resume a rede por localidade. Clique em uma conexão ou em um alerta para conferir as portas, o domínio vPC ou a ficha do túnel.
- Mapa, equipamentos, enlaces, interfaces e inventário ganharam indicadores da coleta. A faixa de comandos está mais compacta e o resumo se recolhe em janelas baixas.
- Roteamento tem acesso direto. O resumo muda ao selecionar IPsec, acesso remoto ou roteamento. As pontas IPsec da coleta ficam separadas dos túneis da página e os IPs atribuídos aos usuários ficam separados dos pools.
- Atualizamos os temas claro e escuro, o diagnóstico, a busca nos logs e as janelas de coleta, comparação, ajuda e exportação.
- Amplie ou reduza os mapas de VPN, roteamento e vPC com a roda ou os botões. Arraste para navegar e use Ajustar para voltar à página inteira.
- Em VPN & WAN, pare o mouse sobre uma conexão para ver os detalhes. No acesso remoto, consulte os IPs atribuídos, o pool e as redes do split tunnel.
- Exporte o mapa em HTML para navegar sem internet e destacar os cabos e as portas ao passar o mouse.
- Copie o catálogo geral de comandos de uma vez. A ajuda também oferece instruções com o caminho do aplicativo para criar e abrir uma topologia pela linha de comando.
- O mapa IPsec mostra quantos seletores da fase 2 estão ativos e, quando a coleta permite, o estado de cada par de redes. Consulte os comandos e as orientações por fabricante na ajuda.

## v3.0.72 — 2026-12-22

- Ao passar o mouse sobre um cabo ou selecioná-lo, o destaque preserva os nomes das portas nas duas pontas. A correção vale para etiquetas verticais e horizontais.
- Durante o ajuste do traçado, a prévia também mantém visíveis os identificadores das portas que o cabo cruza.

## v3.0.71 — 2026-12-22

- Ao fechar o aplicativo ou abrir outro projeto com alterações pendentes, escolha Salvar, Não salvar ou Cancelar. O aviso mostra o nome do arquivo.
- Salvar grava no .topologia aberto. Na primeira gravação, escolha onde guardar o projeto. Se você cancelar a escolha ou o arquivo estiver bloqueado, o mapa permanece aberto com suas alterações.
- Se você desfizer todas as mudanças ou já tiver salvado o projeto, a troca de mapa é direta. Quando o X envia o aplicativo para a bandeja, o aviso informa que o mapa continua aberto.

## v3.0.70 — 2026-12-22

- Salvar e Ctrl+S atualizam o projeto .topologia aberto. Na primeira gravação, escolha a pasta e o nome do arquivo. Para criar uma cópia, use Arquivo → Salvar como ou Ctrl+Shift+S.
- Em Mapa, a opção Por sala aproxima os equipamentos interligados e separa os ambientes em quadros. O desenho preserva as portas físicas e as pontes nos cruzamentos dos cabos.
- Cores por equipamento vem ativada e fica salva no projeto. Para voltar às cores por tipo de conexão, desmarque a opção em Formato dos cabos.
- Em Exportar, escolha Uma página por sala para gerar um PDF em A4 horizontal. Cada folha mostra apenas os equipamentos visíveis da sala e suas ligações internas, com as cores do mapa geral. Salas de mesmo nome em unidades diferentes ficam separadas.
- O desenho deixa de exibir o selo automático do aplicativo e mantém os títulos personalizados.

## v3.0.69 — 2026-12-22

- O FortiGate passa a mostrar as redes conectadas no mapa e no inventário de roteamento. A tabela agrupa os prefixos por interface e VRF e preserva os IPs dos túneis.
- A coleta por SSH consulta o modelo e a versão do FortiOS. Quando o equipamento não oferece suporte a SSL VPN, o perfil reconhecido omite as três consultas incompatíveis.
- Comandos CLI, ajuda de VPN e diagnóstico usam os dados da coleta. Sem identificação suficiente ou em seleções com suporte diferente, a lista para copiar permanece genérica.
- A conferência dos comandos preserva os espaços nos filtros grep e reconhece as consultas das fases 1 e 2 do IPsec.

## v3.0.68 — 2026-12-22

- No mapa físico, as opções ficam à esquerda. Switches, portas e cabos ficam alinhados por camada e localidade. Os cartões mostram a VLAN do IP quando identificada. As lombadas destacam os cruzamentos dos cabos vPC e das linhas pontilhadas de sub-rede no mapa físico.
- No mapa de VPN, escolha RA, IPsec ou Roteamento, ou combine as categorias. Os túneis aparecem por WAN, com peers, IPs internos e redes de origem e destino lado a lado.
- Acesso remoto mostra o pool configurado, as redes do split e os IPs atribuídos que a coleta de sessões IPsec do FortiGate identificar. O inventário mantém os detalhes dos objetos.
- Roteamento separa redes anunciadas, recebidas e presentes na tabela local. A leitura inclui as redes conectadas coletadas com show ip route connected e show ip route direct. O inventário associa caminhos, seletores e objetos à coleta.
- Comandos por fabricante e assunto com filtros para coletar perfis, grupos e endereços. O mapa vPC e a documentação aproveitam as informações disponíveis em cada equipamento.

## v3.0.67 — 2026-12-21

- Em vPC, a vista Cabos desenha cada ligação entre as portas físicas. Passe o mouse para acompanhar um cabo e clique para conferir as duas pontas. Portas físicas e Resumo continuam disponíveis.
- VPN & WAN abre o mapa diretamente. Clique no túnel, serviço ou vizinho de roteamento para ver a ficha. Voltar ao desenho mantém a página e os filtros.
- O menu Rede e a seta de VPN & WAN dão acesso ao mapa de roteamento.
- O mapa geral, a tabela Enlaces e o diagnóstico abrem a mesma ficha do enlace. Compare as portas lado a lado, confira o port-channel e abra o equipamento no mapa ou no inventário.
- Nas tabelas de rede, clique no nome destacado ou use Ver ficha. O inventário e o diagnóstico também permitem navegar até o mapa e os pares vPC.

## v3.0.66 — 2026-12-21

- A aba vPC abre um mapa dos domínios Cisco Nexus interligados. Veja as portas físicas dos peer-links e dos enlaces entre domínios. Clique na ligação para consultar cada cabo ou no domínio para comparar os estados e as VLANs. O mapa tem zoom e pode ser salvo em PNG.
- No mapa geral, veja o nome do port-channel dentro do contorno. No estilo Padrão, os enlaces agregados mostram o ID do vPC e o peer-link indica o domínio.
- O diagnóstico e a documentação incluem o papel de cada switch, a consistência do par, o keepalive e os port-channels sem membros.
- Em Comandos CLI, selecione o perfil do equipamento ou use Copiar só vPC nos dois Nexus. A coleta do NX-OS também recebeu uma correção no comando de Spanning Tree.
- A leitura de LLDP distingue vizinhos com o mesmo nome de placa. O aplicativo preserva as VLANs do Spanning Tree e evita confundir contadores de rotas com localidades.

## v3.0.65 — 2026-12-21

- Exporte a documentação do projeto completo em HTML pesquisável, PDF ou Word. Consulte conexões, redes, túneis, regras e referências entre objetos. O documento inclui endereços internos.
- Use Ctrl+Shift+F para procurar nos logs abertos. Tab completa palavras e a barra lateral marca as linhas encontradas.
- Os perfis de coleta incluem consultas de objetos, listas, vínculos ou políticas conforme a plataforma. A disponibilidade varia por modelo, versão e permissão.
- O mapa VPN agrupa destinos e organiza seletores, redes e hosts. No FortiGate, distingue perfis de acesso remoto e sessões observadas.
- Os ícones da faixa de comandos têm traços mais finos.

## v3.0.64 — 2026-12-18

- Em Explicar, o resumo abre localmente. Para solicitar uma análise externa, configure seu serviço, informe sua chave pessoal e confira o destino e o resumo antes de enviar. A chave é removida após cada envio.
- Os atalhos do topo permanecem no mesmo lugar ao trocar de tela. Rede reúne Equipamentos, Enlaces e Interfaces. VPN & WAN reúne o mapa e o inventário de VPN.

## v3.0.63 — 2026-12-18

- Na Central de Exportação, escolha Localidade + 1 por equipamento para gerar o mapa de cada unidade seguido dos desenhos dos equipamentos selecionados. Você decide se inclui vizinhos de outras localidades.
- No Inventário, filtre pela localidade e gere uma página por equipamento no PDF ou uma aba por equipamento no Excel. F6 alterna o foco entre a busca e o formato.
- A exportação do inventário acompanha a busca quando não há marcações. Com equipamentos marcados, o rodapé informa a seleção que será exportada.
- A barra de comandos, as tabelas e as janelas de coleta e configuração se adaptam melhor a espaços menores. Para ocultar o minimapa, desmarque Minimapa no grupo Desenho da aba Mapa.
- Em VPN e roteamento, escolha entre a página atual e todas as páginas filtradas. Ao voltar da ficha, o desenho preserva a página e os filtros.
- Atualizamos a leitura de arquivos para incorporar correções de segurança.

## v3.0.62 — 2026-12-17

- As nove abas têm uma faixa de comandos no topo. Use Recolher para ganhar espaço e Expandir para voltar aos botões.
- No Mapa, marque os dados que quer ver. Em VPN & WAN, mostre ou oculte os detalhes da sessão e as redes no desenho e na exportação.
- Nos vizinhos BGP, leia primeiro as redes enviadas e depois as recebidas. Ver ficha abre a lista completa e permite conferir quais rotas aparecem na tabela local. Voltar ao desenho recupera a página e os filtros.
- Os desenhos distinguem IPs de sessão, números de AS e Router IDs de cada ponta. OSPF e EIGRP mostram a interface e as rotas aprendidas quando a coleta traz esses dados.
- Equipamentos, Enlaces e Interfaces permitem copiar uma linha para a planilha. Os formatos de exportação ficam juntos na faixa.
- Explicar permite revisar um resumo sem os nomes e IPs originais antes de decidir se quer enviá-lo. A chave informada vale somente para a janela aberta.

## v3.0.61 — 2026-12-17

- As abas ficam no topo e o mapa ocupa toda a largura. Marque os detalhes que deseja ver ou use Só o essencial, Mostrar tudo e Recolher.
- O firewall com mais túneis ativos aparece primeiro também nas listas filtradas.
- O Excel alinha os textos das planilhas de VPN e distingue os IPs de origem possíveis dos confirmados. Se faltar informação, indica Não coletado.
- Em VPN & WAN, clique em Pares IPsec para ver a interface e o IP de cada filial ao lado dos endereços do HUB. Cada coluna mostra o túnel e o estado da conexão naquela WAN.
- O primeiro HUB é o firewall com mais túneis IPsec ativos. Você pode escolher outro equipamento, buscar um peer e filtrar por estado.
- Quando a coleta do HUB omite a WAN, o mapa compara os registros das filiais. Uma página separada reúne as conexões sem confirmação suficiente.
- Exporte os pares em PDF, Excel, Visio, draw.io, PNG ou SVG. O Excel inclui a origem, o destino, as portas, o túnel e o equipamento que observou a conexão.

## v3.0.60 — 2026-12-17

- O mapa VPN abre primeiro o firewall com mais túneis IPsec ativos. O desenho e a ficha mostram os equipamentos, as portas e os IPs de origem e destino disponíveis na coleta.
- No Excel, as colunas Origem e Destino ficam fixas durante a rolagem. Azul identifica a origem e verde o destino. Com vários firewalls, há também uma aba para cada um.
- A exportação completa do mapa inclui o Inventário VPN e as redes por conexão. Os endereços dos gateways, os IPs internos do túnel e os vizinhos BGP ficam em campos separados.
- O NetTopology cruza informações das duas pontas para identificar o parceiro e a interface. Quando mais de uma WAN pode atender ao túnel, o app lista as alternativas sem atribuir uma delas à conexão.
- O bloco de coleta do FortiGate pode ser copiado de uma vez. As consultas que exigem o IP de cada vizinho BGP ficam separadas no guia.

## v3.0.59 — 2026-12-17

- O Inventário VPN agora abre em Tudo junto. A tabela reúne túneis IPsec, acessos remotos, HA, SD-WAN, vizinhos de roteamento e rotas. Filtre por tipo ou amplie a lista para procurar uma conexão.
- A ficha mostra o peer local e o remoto, os IPs internos do túnel, os vizinhos BGP e os números de AS quando disponíveis. O IP de gerência fica no inventário de equipamentos.
- As redes anunciadas e recebidas aparecem separadas dos seletores IPsec, das rotas aprendidas e das estáticas. A ficha indica quando a coleta não trouxe essa informação.
- Exporte uma ficha ou todos os registros filtrados. O PDF separa as conexões e o Excel organiza os dados nas abas Inventário VPN e Redes.

## v3.0.58 — 2026-12-17

- VPN e WAN com topologia e inventário por parceiro, localidade ou firewall. Confira túneis IPsec, membros de alta disponibilidade e verificações de SD-WAN.
- Roteamento com vizinhos, AS e rotas. Anúncios e redes recebidas aparecem quando a coleta traz os dados por vizinho.
- Exportação das vistas filtradas em PDF, Excel, Visio, draw.io, PNG e SVG.
- Correções na identificação de unidades, nos comandos FortiGate e na leitura dos pares HA por número de série.
- Legenda habilitada por padrão, nome do usuário no cabeçalho e cores por equipamento nas interfaces.

## v3.0.57 — 2026-12-16

- Clique em uma linha de Interfaces, Equipamentos ou Enlaces para destacá-la. Em Todas as portas, as cores acompanham o estado e o texto continua visível.
- O Diagnóstico distribui os indicadores conforme a largura da janela e compacta a lista de avisos STP.
- A leitura de salas reconhece campos em inglês como Room, Physical Location e Site. A sala informada manualmente ou importada tem prioridade.
- Os 19 perfis de coleta incluem novas consultas de leitura conforme a plataforma. Preserve os banners ao registrar as sessões.

## v3.0.56 — 2026-12-16

- Equipamentos mantém a seleção entre filtros. Exporte a lista ou uma ficha por equipamento em abas do Excel e páginas do PDF.
- Enlaces agrupa por nome e porta, destaca a linha selecionada e mostra os MACs identificados nas duas pontas.
- O Inspetor de Rede só abre pelo botão lateral. O rodapé exibe qualquer nome preenchido, inclusive o padrão.
- O cabeçalho sugere o usuário do Windows e a revisão inicial 1.0 quando faltam esses dados. O botão Usar nome do PC permite trocar o autor.

## v3.0.55 — 2026-12-16

- Abrir coletas mostra os arquivos de cada localidade e permite adicionar ou retirar um arquivo por vez.
- O cabeçalho compacto sugere dados editáveis da coleta e do projeto. O nome personalizado aparece no rodapé dos mapas e as tabelas de documentação ficam agrupadas.
- Em Mapa → Exibir, escolha se deseja mostrar o minimapa. A análise de pontos únicos de falha continua no Diagnóstico e sai do desenho e das opções do mapa.

## v3.0.54 — 2026-12-16

- Ao mover objetos com Ctrl, guias temporárias alinham centros e bordas. Mantenha Alt junto com Ctrl para mover livremente.
- O barramento respeita a seleção de VLANs e redes e exibe uma única legenda. A identificação e a revisão também são opcionais.
- Para ocultar as contagens de equipamentos, enlaces e portas identificadas, dê dois cliques nos totais e desmarque Mostrar totais no barramento. O nome e a legenda são independentes.

## v3.0.53 — 2026-12-16

- Dê dois cliques no nome do resumo, na legenda ou no cabeçalho do mapa para editar, sem segurar Ctrl.
- Dois cliques na identificação ou nos quadros adicionais do rodapé abrem a seção correspondente no topo da janela.
- As contagens de equipamentos, enlaces e portas continuam automáticas. Para mover os elementos, mantenha Ctrl pressionado.

## v3.0.52 — 2026-12-16

- O cabeçalho ganhou prévia com régua, alinhamento e tamanhos independentes para título e informações.
- Novas coletas começam com escala automática. Para escolher o tamanho, desative o ajuste automático ou arraste a alça do cabeçalho.
- Em Cabeçalho, escolha os quadros de resumo, equipamentos, enlaces e portas, VLANs e redes e pontos únicos de falha em todos os estilos do mapa.

## v3.0.51 — 2026-12-16
- Em Mapa → Cabeçalho, edite o nome no rodapé do mapa e nos PDFs. Deixe o campo vazio para ocultar o nome e manter os totais. O projeto guarda sua escolha.
- Clique em Vizinhos e escolha um switch pelo nome ou IP. O mapa mostra o equipamento e suas conexões diretas. Aumente os saltos para ampliar a vista ou marque Todos os tipos para escolher outra origem.
- Em Camadas, os equipamentos ficam centralizados e os quadros de IP ocupam o espaço da própria faixa. As posições ajustadas manualmente são preservadas.
- As opções L1 + L2, L3 e L1 + L2 + L3 identificam o conteúdo do mapa e da exportação. Abra Detalhes das camadas para escolher quais informações exibir.
- Corrigimos o ícone da janela na barra de tarefas e um pequeno desvio nas dobras dos cabos.

## v3.0.50 — 2026-12-16
- Em Mapa, escolha Engenharia e depois Barramentos em Organização. Cada barra identifica as portas de um equipamento. Os enlaces mantêm as portas de origem e destino quando a coleta as informa.
- Confira os pares HSRP e VRRP lado a lado, com IP virtual, função e prioridade conforme a coleta. As etiquetas de rede usam o espaço disponível dentro da localidade.
- Em Abrir, o campo Hosts e salas aproveita a altura da janela. Use Conferir lista para revisar o texto colado. As salas e os ajustes manuais ficam separados por localidade.
- Ao mover um equipamento, os cabos dos demais mantêm o traçado. Os mapas em Camadas e Por tipo reservam mais espaço para os nomes e as portas.
- Em Interfaces, o PDF de Todas as portas reúne cada equipamento em uma única página e respeita o filtro aplicado. A exportação do desenho atual preserva o recorte e o SVG mantém o cabeçalho.
- O aplicativo pode buscar atualizações em dois canais de distribuição e verifica o pacote antes da instalação.

## v3.0.49 — 2026-12-15
- No Inventário, marque os equipamentos, escolha as conexões, o formato e a organização. Confira o resumo antes de exportar. Os filtros de tipo e localidade ficam em Mais opções.
- O filtro acima da tabela mostra equipamentos sem inventário próprio. As conexões na ficha permitem escolher vizinhos diretos ou mais saltos no PDF e no Excel. CSV e JSON aceitam até um salto.
- A tabela usa a mesma fonte do menu. O painel físico continua visível ao voltar de outra aba, clicar novamente ou alternar os membros da pilha.

## v3.0.48 — 2026-12-15
- No Mapa, clique em Vizinhos e escolha a origem por nome ou IP e o número de saltos na barra inferior. Volte à rede completa sem perder as posições originais.
- Na Central de Exportação, confira o desenho atual, o mapa geral ou uma página por localidade ou por equipamento. Também é possível juntar o geral aos desenhos individuais.
- Use o seletor de formato e o botão Exportar para gerar páginas, abas ou arquivos separados. O inventário aceita uma ponta como origem ao consultar os vizinhos por salto.

## v3.0.47 — 2026-12-15
- Abrir e Ctrl+O mostram primeiro a janela de localidades. Clique em Selecionar arquivos para escolher coletas ou abrir um projeto .topologia.
- A janela abre maior e pode ser redimensionada pelo canto inferior direito. A lista acompanha o tamanho disponível e mantém espaço para remover localidades.
- Os campos de nome e os botões têm a mesma altura. É possível colar os hosts e as salas antes de selecionar as coletas.

## v3.0.46 — 2026-12-15
- No Inventário, selecione uma ou mais localidades e exporte um arquivo único, arquivos por localidade ou por sala, ou o consolidado junto com os arquivos por localidade.
- No Excel, escolha abas por localidade para manter a visão geral e as fichas dos equipamentos no mesmo arquivo. Salas com o mesmo nome em unidades diferentes ficam separadas.
- As fichas do inventário em PDF identificam localidade e sala. A página do mapa no relatório Word e PDF identifica as localidades exibidas.
- O mapa aproxima as pontas dos enlaces entre localidades para reduzir curvas quando há espaço. As portas de origem e destino e as posições manuais são preservadas.

## v3.0.45 — 2026-12-15
- Em Abrir, separe as coletas por localidade. O nome é opcional. Carregue uma única lista de hosts e salas por TXT, Excel ou texto colado. Salve o projeto para preservar a organização.
- No mapa, escolha Geral, uma localidade ou Entre localidades. Mostre só as pontas ou inclua os saltos de cada lado.
- Em Vizinhos, selecione as origens e escolha L1, L2 ou L2 + L3. Exporte a rede completa, uma vista por origem ou ambas.
- PDF, Excel, Visio, draw.io e TIFF aceitam várias páginas ou abas. PNG e SVG geram arquivos separados por vista. Em Visio e draw.io, as páginas de L2 e L2 + L3 usam imagens para preservar o desenho.
- A tela Início usa a mesma fonte e altura de linha para as coletas carregadas e os arquivos recentes.

## v3.0.44 — 2026-12-15
- Em Início, cada arquivo recente tem um × para retirar apenas seu atalho. Limpar lista remove todo o histórico, sem apagar arquivos nem fechar o mapa aberto.
- Coletas abertas juntas podem ser reabertas em conjunto ou individualmente. A lista da bandeja acompanha a limpeza.

## v3.0.43 — 2026-12-15
- Abrir coletas inicia um mapa limpo, mesmo quando os arquivos têm os mesmos nomes. Para conservar salas e ajustes, salve com Ctrl+S e reabra o projeto .topologia.
- Clique na sala e arraste uma das oito alças com Ctrl para ajustar suas bordas. O tamanho respeita os equipamentos internos e pode ser desfeito com Ctrl+Z.
- Os títulos das salas evitam as etiquetas das portas. Ao colar localidades, indicações de origem como (banner) e (DTA) ficam fora do nome da sala.

## v3.0.42 — 2026-12-15
- O mapa e a lista lateral agrupam os equipamentos pelo nome da sala, sem o IP e sem observações como “nome provisório”. A correção também se aplica ao abrir projetos anteriores.
- Ao colar ou importar a lista, o IP entre parênteses pode vir com ou sem dois-pontos. As indicações “sem sala na planilha” e “fora da planilha” entram em Sem localidade.

## v3.0.41 — 2026-12-15
- Corrigida a faixa vazia que aparecia acima dos botões ao restaurar a janela no tema moderno. A barra mantém a mesma altura em janela normal, maximizada e restaurada.

## v3.0.40 — 2026-12-15
- O menu lateral recolhido ocupa 31% menos largura. Com a tela em 125%, a barra passa de 65 para 45 pixels.
- Os ícones e a altura dos botões mantêm o tamanho anterior. Ao expandir o menu, os nomes e a largura continuam iguais.

## v3.0.39 — 2026-12-15
- Em Todos juntos, a lista e o texto copiado usam ## para fabricantes e # para modelos e sistemas. Os 19 perfis individuais continuam disponíveis.
- O inventário reconhece Huawei CloudEngine com YunShan OS V600 e mostra modelo, versão e patch quando informados.
- Em pilhas Huawei com esse formato, o mapa identifica o modelo do mestre mesmo quando o reserva aparece primeiro.

## v3.0.38 — 2026-12-15
- A coleta agora oferece 19 perfis, com opções próprias para Cisco IOS XR, Cisco Business e Dell OS6, OS9 e OS10.
- O mapa e o inventário identificam portas e vizinhos nas tabelas LLDP do Dell OS6 e OS10.
- No Huawei, o mapa usa a prioridade em operação e a preempção do VRRP e identifica cobre ou fibra quando a interface informa o meio físico.
- Os perfis FortiGate e FortiSwitch incluem novos comandos de roteamento, PoE e spanning tree conforme o equipamento.

## v3.0.37 — 2026-12-15
- O mapa agora lê a preempção do VRRP na coluna Pre, mesmo quando a coluna Own indica outro valor.
- A coleta Cisco IOS e IOS-XE inclui os detalhes de HSRP, VRRP e GLBP, além dos resumos.
- O inventário combina o resumo e os detalhes do mesmo grupo sem duplicar o gateway.

## v3.0.36 — 2026-12-15
- Em L2 + L3, os pares de gateways HSRP, VRRP e GLBP aparecem lado a lado em um quadro com o IP virtual e os papéis de cada equipamento.
- O quadro reúne as VLANs do mesmo par e mostra a prioridade e a preempção quando disponíveis na coleta.

## v3.0.35 — 2026-12-15
- Ao ativar SPOF, os oito estilos do mapa mostram um ponto vermelho com contorno branco nos equipamentos identificados como pontos únicos de falha.
- O Resumo por switch ajusta a largura aos nomes dos equipamentos. Nomes longos podem ocupar mais de uma linha.
- O painel do mapa usa o mesmo tamanho de fonte do menu lateral, inclusive nos títulos, nas camadas e nas localidades.

## v3.0.34 — 2026-12-15
- Botões, abas e filtros seguem o mesmo padrão visual no mapa, nas tabelas, no inventário, na exportação e nas configurações.
- No inventário, as setas ocupam menos espaço e o seletor de vizinhos fica alinhado com as opções de exportação.
- Nas janelas de confirmação, Cancelar aparece antes da ação principal.

## v3.0.33 — 2026-12-14
- Ao abrir coletas, escolha um TXT ou Excel de localidades ou cole uma lista de equipamentos e salas. Essa etapa é opcional.
- No mapa, use Colar texto para atualizar as localidades sem criar um arquivo. A lista tem prioridade sobre a coleta e preserva os ajustes manuais.
- As abas Mapa, Locais e Exibir agrupam as opções do painel. A navegação pode ser expandida para mostrar os nomes dos atalhos.

## v3.0.32 — 2026-12-14
- O painel do mapa permite carregar localidades por TXT ou Excel. No TXT, escreva o nome do equipamento e a localidade na mesma linha. Os dados importados têm prioridade sobre a coleta e preservam os ajustes manuais.
- O painel ficou mais compacto. A lista de localidades mostra os nomes em mais de uma linha e alinha as quantidades à direita.
- Os nomes das salas e localidades ficam no canto superior esquerdo dos quadros, com espaço reservado para os títulos.

## v3.0.31 — 2026-12-14
- A janela maximizada aproveita o espaço acima dos botões da barra de título.
- A atualização mostra o progresso do download, o volume recebido quando o tamanho é desconhecido e a etapa em andamento durante a verificação e a instalação.
- Os títulos das localidades se ajustam ao espaço dentro dos quadros, com quebra de linha e preferência por áreas livres de cabos e portas.

## v3.0.30 — 2026-12-14
- O mapa por localidade organiza os equipamentos por camada e permite importar localidades, prédios, salas e racks do Excel. A posição manual tem prioridade.
- A visualização L2 e L3 separa os rótulos das sub-redes e usa conexões ortogonais.
- O inventário distingue APs identificados e prováveis. A aba Verificação de APs mostra as evidências e as portas para conferir.
- O Excel de vizinhos detalha a origem e o destino com as duas portas, o core, os enlaces únicos e os anúncios CDP para conferir.
- As páginas com exportação própria deixam de repetir o botão superior. Os nomes dos mapas incluem o estilo escolhido.
- O inventário STP inclui a prioridade de fábrica e orientações para modelos e modos compatíveis.

## v3.0.29 — 2026-12-14
- A lista Todos juntos agora inclui os comandos dos 15 perfis de coleta. São 201 comandos distintos e 37 no perfil Cisco IOS e IOS-XE.
- A coleta por fabricante e por SSH ganhou consultas de pilhas, transceptores, PoE, agregação de portas, STP, GLBP e roteamento, conforme o equipamento.
- A leitura do VTP distingue as versões suportadas da versão em uso, inclusive em saídas antigas do Cisco IOS.

## v3.0.28 — 2026-12-13
- O inventário permite escolher os tipos de equipamento e exportar fichas com vizinhos de rede, portas locais e remotas e até três saltos.
- O desenho de vizinhos começa com a origem à esquerda. Cada salto tem sua própria tabela de ligações. Os cabos em ângulo seguem dobras de 90° e os cruzamentos usam lombadas.
- A análise de interfaces e VLANs e a comparação entre coletas passam a considerar as informações disponíveis em cada equipamento.

## v3.0.27 — 2026-12-13
- O inventário preserva a seleção e as opções de exportação ao abrir fichas da mesma rede. Na exportação em lote, os arquivos existentes são preservados e os novos recebem um sufixo.
- A Engenharia distingue a capacidade informada pelo módulo da velocidade negociada no enlace. O NetBox reconhece portas multigigabit e grupos de interfaces com nomes personalizados.
- O inventário separa portas com ausência de módulo confirmada (SM) das que têm ausência apenas inferida (SM?). O resumo inclui as portas sem confirmação. Nos switches em pilha, a verificação considera a placa de uplink do próprio membro.
- A exportação para o NetBox usa o tipo coletado na interface e evita atribuir cobre ou fibra apenas pelo nome da porta.
- A busca e o inventário cruzam MAC e VLAN quando a tabela ARP identifica o segmento. Se houver mais de um IP possível, o campo fica vazio. Desmarcar a opção de IP de gerência também oculta na tabela de hosts os endereços de gerência vindos das outras coletas.
- O mapa e o inventário distinguem fibra, cobre e DAC a partir do tipo de porta e do módulo instalado. A velocidade ou a sigla SFP sozinha não confirma fibra. Se faltarem dados, o meio fica como não informado.
- A lista de inventário mostra quantos equipamentos têm dados e quantos só aparecem como vizinhos. Marque Incluir vizinhos para consultar e exportar a rede completa. O rodapé mostra quantos equipamentos vão para o arquivo.
- O Excel identifica a VLAN de voz e permite localizar endereços MAC e IP na aba Hosts por porta. O CSV e o JSON também incluem os endereços aprendidos quando disponíveis.
- O painel físico identifica as interfaces pelo nome completo, separa os membros da pilha e distingue as portas sem módulo. O resumo mostra a contagem dessas portas. A tela, o Excel e o PDF identificam os módulos SFP e QSFP e mostram a variante quando disponível.
- O PDF usa letras maiores, quebra as descrições longas em linhas e indica no resumo as páginas de cada equipamento com coleta direta.

## v3.0.26 — 2026-12-13
- Mantenha Ctrl pressionado e arraste um trecho do cabo para ajustar o caminho sem mover as portas. Um aviso no mapa explica o gesto. Solte o botão antes de soltar Ctrl ou pressione Esc para cancelar.
- Selecione equipamentos com Ctrl + clique e arraste o grupo. As dobras dos cabos ajustados entre eles acompanham o movimento. Ctrl + Z desfaz e Ctrl + Y refaz.
- Aproxime ou afaste os equipamentos selecionados, ajuste o espaçamento horizontal e vertical do mapa ou use a compactação automática.
- Engenharia e Padrão aproveitam os quatro lados do núcleo quando há espaço, priorizam ligações retas e sinalizam cruzamentos. A opção Ao redor distribui os vizinhos em torno do equipamento central.
- Quando o LLDP informa um endereço MAC como identificador da porta, o mapa usa o nome da interface disponível na descrição.
- Na Engenharia, os cabos chegam aos equipamentos nas duas pontas. O desenho não usa mais a barra preta que sobrava ao lado dos enlaces.
- No mapa, escolha Layer 2, Layer 3 ou L2 + L3 sem perder o zoom, mover equipamentos ou refazer o desenho.
- Em Detalhes das camadas, escolha quais informações de portas, VLANs, STP, EtherChannel, endereços, gateways e roteamento ficam visíveis.
- O projeto guarda a visualização e os filtros. Projetos antigos com o estilo Camada 3 abrem na visualização Layer 3 em Engenharia.
- As exportações do mapa acompanham as camadas selecionadas. O inventário e os relatórios continuam com os dados das coletas.

## v3.0.25 — 2026-12-13
- No estilo Padrão, o mapa aproxima os equipamentos ligados entre si e reduz cruzamentos no traçado automático dos cabos.
- Na Camada 3, grupos grandes de sub-redes aparecem em colunas sob o roteador correspondente. As redes de trânsito e os gateways continuam identificados.
- Ao abrir vários arquivos, o diagnóstico evita repetir o aviso de falta de vizinhos e considera as descobertas do equipamento em todo o conjunto.

## v3.0.24 — 2026-12-13
- O mapa começa em Engenharia. É possível mudar o estilo e salvar as posições de cada desenho no projeto.
- As exportações para draw.io e Visio mantêm os cabos do mapa de Engenharia e destacam os bloqueios do STP.
- O diagnóstico considera todos os trechos do equipamento antes de avisar que faltam vizinhos CDP ou LLDP.
- O leitor reconhece o proprietário VRRP com dois indicadores e o gateway do resumo GLBP.
- Os relatórios em Word, PDF e Excel incluem gateways, protocolos, vizinhos de roteamento e sub-redes da camada 3.

## v3.0.23 — 2026-12-12
- Diagnóstico: a contagem de redundância na tela (rodapé, Início, cartões do Diagnóstico, painel do equipamento e realce no mapa) não conta mais computadores, telefones e pontos de acesso, igual ao relatório.
- Topologia: o aviso de rede partida volta a aparecer quando um switch só tem servidores ligados; aparelhos com nomes como IMPRESSORA-N4020 não viram switch; Dell N-series com sufixo (N1524P, N3024F) é reconhecido como switch.
- Diagnóstico: porta desligada numa VLAN que não existe não gera mais aviso alto; portas sem cabo saem num aviso só por switch; o aviso de nome de VLAN diferente sai uma vez por par de switches e ignora o nome padrão.
- Localizar: diz "sem tabela de MAC" quando o equipamento não tem a tabela coletada.

## v3.0.22 — 2026-12-12
- Topologia: cruza o resumo e os detalhes do LLDP quando a porta local está ausente. Reconhece nomes colados à porta, estações anunciadas por LLDP e switches Dell N1524.
- Inventário: evita duplicar chassis com códigos regionais e inclui módulos ópticos identificados pela descrição e pelo serial. A revisão de hardware (VID) aparece no Excel, CSV e JSON.
- Diagnóstico: distingue a VLAN de voz da de dados, informa portas suspensas em agregados e compara a VLAN nativa com a anunciada pelo vizinho. Os relatórios incluem os avisos de VLAN, saúde das interfaces e camada 3.
- Topologia: o mesmo aparelho não aparece mais duas vezes na mesma porta quando o CDP e o LLDP mandam o nome de jeitos diferentes (ponto no fim, nome cortado em 20 letras ou sem nome no LLDP).
- Topologia: vários equipamentos no mesmo arquivo (log de terminal, ssh de um switch para outro, prompts do Huawei/H3C, Extreme e FortiGate com VDOM) agora são separados certo; nomes de porta abreviados ("Hun", "For", "Two", "Fiv") e colunas coladas nas tabelas do Huawei/H3C são lidos certo.
- Topologia: equipamento coletado sem IP pega o IP de gerência que os vizinhos anunciam; tipo do equipamento mais certo (servidores ESXi/Proxmox/Windows, switches SONiC/Cumulus, pontos de acesso).
- Inventário: número de série, peças, fontes e ventiladores de Huawei, H3C, Juniper e Aruba; pilhas com o modelo de cada membro; módulo de cada porta nos Nexus; lista de materiais sem peça repetida; agregados fora da contagem de portas; "--More--" colado não some mais com linhas.
- Spanning Tree: MST com instâncias e região, Huawei/H3C, Juniper, Aruba e ProCurve; avisa STP desligado, a mesma VLAN com raízes diferentes num cabo, portas presas por inconsistência (o cabo fica âmbar no mapa); menos avisos falsos (portfast no core, mudanças antigas, MST com RSTP, prioridade com o número da VLAN somado).
- PoE: orçamento estourado por membro da pilha ou módulo; leitura de Huawei, H3C e Aruba.
- VLANs e trunks: leitura de Huawei, H3C, Juniper, Aruba e FortiSwitch (também pela configuração); sem aviso falso por poda; avisa porta de acesso numa VLAN que não existe ou está suspensa e porta híbrida com VLAN diferente do outro lado.
- Telas: aba Spanning Tree mostra "Por instância" no MST; o modelo do Nexus aparece pelo código do produto; a coluna "Modo (* inferido)" mostra o modo lido na coleta (inclusive Híbrido).
- Visual: tabelas com linha de 22 e colunas na largura do texto (nada cortado); seleção, cores de situação e barra de título iguais ao padrão comum nos 3 visuais; lista suspensa do Windows 7 sem texto cortado.
- Leitura de coletas grandes um pouco mais rápida.

## v3.0.21 — 2026-12-12
- Mapa: com o painel da direita aberto, a barra de baixo não corta mais o último botão. Quando não cabe, os botões ficam só com o ícone (o nome aparece ao passar o mouse); com espaço, os nomes voltam.

## v3.0.20 — 2026-12-12
- Localizar: no Ctrl+K, digite um IP ou MAC e o app mostra em que switch, porta e VLAN o aparelho está, com o caminho até o core.
- Coletar por SSH: nova opção no Início e no menu Arquivo. Conecta nos equipamentos, roda só comandos de leitura, grava a coleta e abre no mapa. A senha não é gravada; a chave de cada equipamento é conferida a cada conexão. Para coletar outro grupo com outra senha, a opção "Acrescentar ao mapa aberto" já vem marcada e junta tudo no mesmo mapa.
- Mapa Camada 3: novo estilo de mapa com roteadores, sub-redes, gateway redundante (HSRP/VRRP) e vizinhos OSPF/BGP/EIGRP, com aviso quando uma vizinhança não fechou.
- Relatório para o cliente em PDF e Word: capa, resumo, mapa, problemas por gravidade com recomendação, inventário e lista de materiais. O IP de gerência só sai se você marcar a opção.
- NetBox: exporta os CSVs de importação em massa (localidades, modelos, equipamentos, interfaces, cabos e IPs) com a ordem de importação.
- Diagnóstico: novos grupos "VLANs e trunks" (VLAN nativa diferente e VLANs permitidas só de um lado do cabo), "Saúde das interfaces" (porta desativada por erro, CRC, colisões tardias, descartes), "O que faltou na coleta" (os comandos que faltaram, por equipamento) e "Camada 3".
- Cabos com VLAN bloqueada pelo Spanning Tree: a dica do cabo diz quais VLANs estão bloqueadas, e a marcação vai também para draw.io, Visio e Mermaid.
- Excel, PDF e JSON: levam a análise de Spanning Tree, VTP e PoE, e o Excel ganha a coluna de PoE.
## v3.0.19 — 2026-12-12
- Mapa: o painel da direita é refeito uma vez só por clique (antes eram duas), deixando a seleção mais leve e estável.

## v3.0.18 — 2026-12-12
- Mapa: a tela não pisca mais ao clicar; o que foi marcado continua marcado e a barra de baixo, o Resumo e o painel da direita não são refeitos a cada clique.
- Mapa: o botão direito num equipamento já marcado não desmarca mais e o menu fica aberto.
- Janela: o tema só é reaplicado ao maximizar ou restaurar (antes podia ficar se reaplicando e piscando).
- Pasta vigiada: quando a pasta não reconecta, as coletas não são recarregadas de 10 em 10 segundos.

## v3.0.17 — 2026-12-12
- Spanning Tree: port-channel bloqueado agora aparece no mapa (cabos em âmbar) e nas interfaces; porta parada por inconsistência (ROOT_Inc, LOOP_Inc e outras) entra na lista e gera aviso grave no Diagnóstico.
- Spanning Tree: acabou o falso aviso de "modos misturados" quando os switches estão no mesmo modo; raiz lida também pelo show spanning-tree root (inclusive Nexus) e no H3C; prioridade certa no Huawei/H3C com MSTP.
- VTP: o app lê o show vtp status e avisa sobre domínios diferentes, vários servidores e revisões diferentes no mesmo domínio (risco de um switch apagar as VLANs dos outros).
- PoE: o app lê o show power inline (também por porta e no formato dos Catalyst 4500/6500) e avisa sobre porta com falha, porta sem energia por falta de orçamento e orçamento acima de 90%.
- Diagnóstico: novo quadro "VTP e PoE", que aparece quando a coleta traz esses comandos.
- Comandos abreviados (sh span, sho span, sh ver, sh mac add, sh int sw, disp stp) são lidos.
- Redes grandes abrem mais rápido: o Spanning Tree é lido de uma vez e editar o mapa não relê os arquivos.
- MAC virtual de HSRP/VRRP não é mais confundido com o MAC do roteador.
- Lista de comandos de coleta com show spanning-tree root, show vtp status e show power inline.

## v3.0.16 — 2026-12-12
- Estilo Engenharia: corrigido o fechamento do app ao abrir redes grandes nesse estilo.
- Análise de Spanning Tree: o app lê o STP das coletas (Cisco IOS/NX-OS, Arista, Huawei, H3C, Aruba e Juniper) e mostra no Diagnóstico a raiz de cada VLAN, raiz com prioridade padrão, modos misturados, portas bloqueadas, mudanças de topologia demais e falta de portfast/BPDU guard.
- Mapa: o switch raiz mostra "Raiz do STP" e a prioridade; os outros switches mostram a prioridade; o cabo bloqueado pelo STP fica tracejado em âmbar (com explicação ao passar o mouse e item na legenda do Engenharia).
- Inventário: nova aba Spanning Tree (resumo, uma linha por VLAN e o papel e o estado de cada porta) e coluna Spanning Tree nas interfaces e nas exportações.
- Inventário: nova coluna "Modo" (Trunk, Acesso, Acesso* e Roteada), lida de show interfaces switchport; o * indica modo deduzido só pela VLAN. Também nas exportações e no filtro.
- Inventário e exportações: MAC do switch (MAC da pilha ou MAC base).
- Tabela de MAC: aceita "show mac-address", guarda a VLAN certa do MAC e não conta duas vezes a mesma tabela coletada de novo.
- Lista de comandos de coleta com os comandos de Spanning Tree de cada fabricante.

## v3.0.15 — 2026-12-11
- Estilo Engenharia mais bonito: cada equipamento num cartão em pé com ícone, nome, IP, modelo e portas; nome da porta em etiquetas em pé nos cabos; cada cabo sai do seu ponto do cartão; cascatas centralizadas embaixo do switch de cima.
- Cercas no mapa: firewalls em alta disponibilidade e gateways redundantes (HSRP/VRRP) aparecem dentro de uma moldura com o nome do grupo e o IP virtual, em todos os estilos.
- Todos os estilos de mapa mostram as mesmas informações (IP, modelo, resumo das portas, HSRP/VRRP e roteamento); muda só o desenho. Cartões da mesma fileira ficam do mesmo tamanho.
- Estilo Mermaid no jeito dos diagramas do GitHub: caixas azul-claras arredondadas e setas finas.
- Access points aparecem no mapa por padrão.
- Computadores com nome começando em DSK-, NTB-, NB-, PC- ou WKS- são reconhecidos como computador.
- Inventário, aba Interfaces: nova coluna "MAC da porta" com o MAC de cada porta do switch, busca pelo MAC e o MAC nas exportações (CSV, Excel e JSON). Aparece quando a coleta traz o comando novo (show interfaces / display interface), que entrou na lista de coleta por fabricante.
- Coletas repetidas do mesmo equipamento se completam, e as correções feitas no inventário ficam guardadas no projeto.
- Painel do mapa no visual Moderno: botões de escolha mais nítidos.
- Campos onde se digita IP (destacar no mapa, busca Ctrl+K e filtros do inventário) sem o botão "×", para o IP não ser apagado com um clique sem querer.
- Ajuda: comandos de coleta separados por fabricante e todos juntos.

## v3.0.14 — 2026-12-11
- Mapa: cartões, localidades, camadas, imagens, legenda, cabeçalho e cabos só saem do lugar segurando o Ctrl; sem o Ctrl, o arraste anda com o mapa (Ctrl + Alt move fora da grade).
- Mapa: legenda dos cabos pode ficar no mapa e ser arrastada para onde quiser.
- Localidades: crie uma localidade vazia ("+ Nova"), troque a cor do bloco e apague as criadas à mão (os equipamentos voltam para a localidade de origem). Com várias coletas, as localidades vêm dos nomes dos equipamentos, juntando os arquivos.
- Camadas: troque a cor de qualquer camada.
- Tipos de equipamento: crie tipos novos (ex.: Câmera, Relógio de ponto), renomeie e apague os criados; mude o tipo de um equipamento pelo botão direito.
- Equipamento: dê um nome próprio no mapa (o nome real fica embaixo) e escreva uma anotação, que aparece ao passar o mouse e sai nas exportações.
- Resumo por switch: painel no mapa (botão "Resumo") com portas, em uso, sem uso e % de uso, e a mesma tabela completa no Excel, CSV, JSON e PDF.
- Lista de materiais: quantidade por modelo, módulo óptico e fonte, com os números de série (Excel, JSON e PDF).
- PDF do inventário: uma página por equipamento, capa com números e sumário, "Página X de N", pilhas grandes divididas por membro e nova coluna "Conectado a".
- Exportações completas e iguais em CSV, Excel, JSON e PDF: port-channel, "Conectado a", localidade, camada, fibra e DAC separados, coluna "Sem uso" e IP de gerência opcional.
- Comparar coletas: veja o que entrou, saiu ou mudou (versão, portas, VLAN, vizinhos, módulos e fontes) em relação a uma coleta antiga, e exporte para Excel.
- Roteadores Cisco 1900, 800 e C1100 aparecem como roteador.
- Corrigido: o filtro "UTP" do inventário e das tabelas não mostrava as portas de cobre.
- Coleta da tabela de MAC e do ARP em todos os fabricantes (Cisco, Fortinet, Huawei, H3C, HP/Aruba, Juniper, Extreme, Palo Alto, MikroTik e Dell): os comandos entraram na lista de coleta e, quando faltam CDP/LLDP, as ligações são estimadas por essas tabelas em qualquer fabricante.
- Inventário, aba Interfaces: coluna "Ligado na porta" com o IP e o MAC do aparelho (ou quantos MACs, ou "Uplink" quando a porta leva a outro switch), busca por IP e MAC e a lista de MACs nos detalhes da porta. Aparece quando a coleta traz a tabela de MAC.
- Novo estilo de mapa "Engenharia": barramento L3 com roteadores e firewalls, o core, barramento L2 com os switches e as cascatas embaixo; cada equipamento numa caixa com ícone, nome, IP, modelo e resumo das portas; cabos coloridos pela velocidade e pelo meio, com o nome da porta nas duas pontas; legenda e VLANs do core. Exporta em PNG, PDF e SVG.
- Gateway redundante e roteamento lidos da coleta: HSRP e VRRP (interface, grupo, ativo ou reserva e IP virtual) e os protocolos em uso (OSPF, BGP, EIGRP, RIP, IS-IS, estática), mostrados embaixo do equipamento no estilo Engenharia. Os comandos entraram na lista de coleta, e há uma lista nova separada por fabricante (comandos-coleta-por-fabricante.txt).
- Trocar ícone: grade com as figuras, filtro por biblioteca e busca; importe bibliotecas de formas do Visio (.vssx, .vsdx) e do PowerPoint (.pptx) ou imagens (PNG, JPG, EMF); aplique o ícone em um equipamento, nos selecionados, no mesmo modelo, em toda a camada ou em todo o tipo.
## v3.0.13 — 2026-12-11
- Visual alinhado ao padrão comum dos aplicativos: barra de cima mais baixa no Moderno, com só Configurações e os botões da janela à direita; menus Arquivo, Exibir, Ferramentas e Ajuda nos visuais Windows 7; barra de baixo, tabelas e lista do inventário mais compactas.
- Configurações: cor de destaque escolhida em quadradinhos coloridos; janela mais alta, com rodapé mais baixo.
- Cores do mouse e do clique nos botões de destaque iguais às dos outros aplicativos; no modo escuro, o botão principal fica azul com texto branco.
- Menu do botão direito no mapa com o mesmo desenho em todos os visuais; "Excluir" e "Remover" em vermelho e "Ajustar à tela" com o atalho Ctrl+0.
- Perguntas (como renomear camada) com o botão principal primeiro.
- Menu do ícone ao lado do relógio com "Abrir o NetTopology" no topo.
- Acrescentar coletas ao mapa aberto: botão + na barra (Moderno), Arquivo > Acrescentar ao mapa (Windows 7), Ctrl+Shift+O ou arrastando os arquivos para cima do mapa. Os arquivos que já estão no mapa continuam nele.
## v3.0.12 — 2026-12-11
- Mapa: lombadinha nos cruzamentos de cabos em todos os formatos (Em ângulo, Suave, Curva e Reta).
- Mapa: mova o traçado de um cabo com o mouse, mude o tamanho dos equipamentos, arraste o cabeçalho e a legenda para onde quiser e insira imagens (logo, foto, planta) pelo botão direito, com tamanho ajustável. Tudo fica salvo e sai nas exportações.
- Mapa: cabeçalho com mais campos (cliente, projeto, local, autor, revisão, data, documento) e opção de quadro com bordas; legenda aparece só se você quiser.
- Mapa: Ctrl+Z desfaz e Ctrl+Y refaz os ajustes feitos à mão; Delete remove a imagem ou o traçado marcado.
- O painel de opções do mapa não pisca mais ao clicar em um equipamento ou localidade.
- Inventário: exporte direto da lista e escolha os equipamentos marcando as caixinhas.
- Barra superior: o nome do arquivo não fica mais por baixo da busca, e os botões minimizar, maximizar e fechar ocupam a barra inteira.
- Pacote menor e atualização mais limpa: antes de atualizar, o programa guarda uma cópia dos dados e a versão anterior num único arquivo dentro da pasta do programa, e apaga as sobras ao abrir.
## v3.0.11 — 2026-12-10
- Inventário: abrir um equipamento sem portas na coleta (por exemplo, um roteador) não congela mais o programa; no lugar do painel vazio aparece um aviso com o comando que traz as portas.
- Abrir o inventário de um equipamento ficou mais rápido.
## v3.0.10 — 2026-12-10
- O Inventário não fecha mais o programa ao abrir um equipamento sem portas (por exemplo, um roteador); se algum dado da coleta não puder ser mostrado, aparece um aviso e o programa continua aberto.
- Exportar o inventário de vários equipamentos para Excel: cada aba traz no topo a imagem do painel de portas, como no PDF.
## v3.0.9 — 2026-12-10
- Atualizar pelo programa funciona também em internet lenta: o download do pacote não é mais interrompido depois de 20 segundos.
## v3.0.8 — 2026-12-10
- O Inventário abre numa lista de todos os equipamentos (com filtro); clique em um para ver o inventário dele e use "Equipamentos" para voltar à lista.
- Exportar o inventário: deste equipamento, de todos num arquivo (no Excel uma aba por equipamento; no PDF uma página nova por equipamento), um arquivo por equipamento, um arquivo por camada ou um por localidade, em CSV, JSON, PDF ou Excel. O filtro "Só:" escolhe uma camada ou localidade.
- As tabelas (Equipamentos, Enlaces, Interfaces) ganharam o botão PDF.
- No painel do equipamento, as abas Resumo, Portas, Conexões e Caminho cabem inteiras.
- Atualizar pelo programa ficou mais seguro: mostra o andamento do download, aceita um clique só e não trava mais com o erro de arquivo em uso.
## v3.0.7 — 2026-12-10
- No painel do equipamento, Camada e Localidade aceitam um nome escrito: um nome que já existe move o equipamento para lá, e um nome novo cria e já move. Funciona também com vários equipamentos marcados com Ctrl.
- Colocar equipamentos na mesma localidade vai povoando o prédio, e o mapa passa a mostrar os prédios.
- Arraste o prédio para mover ele e tudo o que está dentro; os equipamentos dentro continuam podendo ser movidos um a um.
- Arraste a faixa da camada pelo nome, para cima ou para baixo, para trocar a ordem das camadas.
- O Inventário agora é uma página no menu da esquerda.
## v3.0.6 — 2026-12-10
- Ao arrastar um equipamento, os nomes das portas, os port-channels e a moldura dos firewalls em par acompanham o cartão.
- No formato de cabo "Reta", o nome da porta fica em cima do cabo.
- A dica ao passar o mouse aparece em cima do cabo também nas curvas e retas.
- Ctrl+clique fora do cartão ou arrastar o mapa não desmarcam mais os equipamentos marcados.
- No painel do equipamento, cancelar "+ Nova camada…" volta a lista ao normal, e um nome repetido usa a camada existente.
- Mapas grandes mais leves ao arrastar, e o nome de arquivo longo não corta mais a busca da barra de cima.
## v3.0.5 — 2026-12-10
- Ao arrastar um equipamento no mapa, os cabos dele acompanham o cartão, e os cabos dos outros equipamentos ficam onde estavam.
- Novo "Formato dos cabos": em ângulo, suave (cantos arredondados), curva ou reta; vale também na imagem e no PDF.
- Clicar no fundo vazio do mapa desmarca o equipamento e devolve as cores normais.
- No painel do equipamento, a nova seção "Organização no mapa" muda a camada e a localidade, cria uma nova e devolve o equipamento ao lugar automático.
- Janelas pequenas e telas com escala de 125% e 150%: as janelas de opções cabem inteiras e o nome do app não some atrás da busca.
## v3.0.4 — 2026-12-10
- Novos estilos de mapa: Excalidraw, tldraw, Eraser, Lucidchart e FigJam, além do Padrão e do Mermaid, no claro e no escuro; a imagem e o PDF saem no estilo escolhido.
- Central de Exportação com botão Visualizar: veja como o mapa fica em cada formato antes de exportar.
- Inventário físico: switches em pilha abrem direto nas portas, e a nova legenda explica as cores (conectada, livre, desativada) e os tipos de porta (cobre, fibra/SFP, DAC e gerência) com a quantidade e o modelo informado pelo equipamento.
## v3.0.3 — 2026-12-10
- Coletas sem CDP/LLDP agora montam o mapa: as ligações são estimadas pelas tabelas de MAC e ARP e aparecem tracejadas, com aviso claro na lista de avisos e na barra inferior.
- Corrigida a leitura de coletas com banner de linhas "=====", que aparecia no lugar do IP dos equipamentos.
- Novas exportações: Excalidraw, tldraw, Eraser, Lucidchart e Figma/FigJam.
- Inventário completo: todos os equipamentos num arquivo só (Excel, CSV ou JSON) ou um arquivo por equipamento.
- Corrigida a cor dos botões ao passar o mouse no modo claro.
## v3.0.2 — 2026-12-10
- Visual renovado em todo o aplicativo, no mesmo padrão dos outros aplicativos da suíte: textos maiores e mais legíveis, botões, campos e filtros com tamanho uniforme e cantos padronizados nos 3 visuais.
- Configurações mais compactas e organizadas, com o menu das páginas alinhado.
- Windows 7 Clássico: o item escolhido do menu lateral agora fica com ícone e texto brancos, mais fácil de ler.
- Corrigida a versão mostrada no título dos Termos de Uso.
## v3.0.1 — 2026-12-10
- Corrigida a tela Sobre, que mostrava a versão anterior na linha de autoria; agora a versão é a mesma em todo o aplicativo (Sobre, rodapé, Configurações e verificação de atualizações).
## v3.0.0 — 2026-12-09
- Novo estilo de visualização **Mermaid (Fluxograma)** integrado ao mapa interativo com troca em 1 clique (na gaveta lateral, na barra inferior e na busca rápida Ctrl+K), exibindo subgrafos pontilhados por camada/localidade, formas diferenciadas por tipo de ativo (roteador, firewall, switch e servidor) e suporte a exportação direta em `.mmd` / Markdown, além de PNG e PDF nesse estilo.
- Inventário Físico completamente reformulado: navegação direta entre equipamentos (Anterior/Próximo e seletor), abas fixas no topo, nova aba **VLANs & Trunks**, tabelas pesquisáveis e filtráveis para Interfaces e Módulos (com cópia rápida do número de série), Port-Channels agrupados por agregado, painel frontal interativo com pré-visualização ao passar o mouse e legenda SFP/Fibra, e nova exportação em **PDF** além de CSV, JSON e Excel.
- Enquadramento automático do mapa corrigido ao abrir coletas e ao alternar painéis laterais, mantendo toda a topologia centralizada e legível nos 3 visuais.
- Aba Diagnóstico aprimorada com enlaces críticos sem redundância exibidos de forma legível e clicável para centralizar no mapa.
- Configurações aprimoradas com rodapé de confirmação (Restaurar padrão, OK e Cancelar com reversão imediata), exportação de Equipamentos corrigida em JSON/Excel/CSV, novos filtros por equipamento e tipo de cabo em Interfaces e grade organizada no seletor de ícones.
## v2.0.2 — 2026-12-04
- Textos da tela Sobre e da busca rápida simplificados para linguagem direta de usuário, mantendo apenas a versão limpa no rodapé e o selo de verificação digital ativa.
## v2.0.1 — 2026-12-04
- Comandos de coleta e leitura da topologia expandidos no mesmo nível completo do Cisco para todos os fabricantes: Huawei VRP, H3C Comware, HPE Aruba (AOS-S/ProCurve e AOS-CX), Juniper Junos, Fortinet (FortiGate e FortiSwitch), Arista EOS, Dell OS10, Extreme EXOS, Palo Alto PAN-OS e MikroTik RouterOS.
- Leitura completa de inventário de transceivers (identificação automática de fibra, cobre e DAC), descrições completas de portas, tabelas de VLANs, trunks 802.1Q, agregações de enlace (Eth-Trunk, Bridge-Aggregation, LAG, Trk, ae, Port-Channel e bonding) e status de pilha ou alta disponibilidade em todos os fabricantes suportados.
- Corrigido o movimento da janela ao segurar e arrastar a barra superior com o mouse nos três visuais (Moderno, Windows 7 Normal e Windows 7 Clássico), incluindo duplo clique para maximizar/restaurar e restauração suave ao arrastar a janela maximizada.
- Canal alternativo de verificação de atualizações atualizado para o repositório público oficial no GitHub.
## v2.0.0 — 2026-12-04
- Aplicativo totalmente reformulado com inicialização nativa instantânea e execução portátil autossuficiente — não precisa instalar nenhum pacote extra no Windows.
- Três estilos visuais integrados juntos na mesma versão, com troca imediata em Configurações › Aparência: **Moderno** (modos Escuro, Claro e automático do sistema com 5 paletas de destaque), **Windows 7 Normal** (moldura opaca em 10 cores selecionáveis e ícones coloridos de 16 px) e **Windows 7 Clássico** (relevo 3D tradicional, cantos retos e fonte clássica).
- Nova análise inteligente de resiliência da topologia e cálculo de menor caminho entre equipamentos, destacando pontos críticos sem redundância no mapa e na aba Diagnóstico.
- Interface 100% bilíngue (Português e English) com alternância imediata em todas as telas, menus, tabelas e janelas.
- Busca rápida global (Ctrl+K) para acionar comandos, alternar layouts ou localizar e centralizar qualquer switch pelo nome ou IP instantaneamente.
- Todas as 6 telas principais (Início, Mapa, Equipamentos, Enlaces, Interfaces e Diagnóstico) e todas as janelas auxiliares (Inventário físico com painel frontal interativo de portas, Trocar Ícone, Editar Legenda, Cabeçalho/Logo, Ajuda e Configurações em 6 categorias) redesenhadas com nitidez e sem cortes.
- Central completa de exportação com 9 formatos integrados: PDF vetorial nativo, PNG em alta resolução (1x/2x/3x), SVG vetorial, Microsoft Visio (.vsdx), diagrams.net (.drawio), Excel multi-aba (.xlsx), CSV, JSON e projeto .topologia.
- Opções completas de integração com o sistema: monitoramento automático de pasta para abrir novas coletas, ícone e menu na bandeja do sistema, inicialização minimizada com o Windows, prevenção de suspensão e retorno seguro para versões anteriores.
## v0.14.7 — 2026-12-02
- Correções na escala da interface e na moldura das janelas.
## v0.14.6 — 2026-12-02
- Aparência Fedora GNOME Adwaita com layouts Normal e Clássico e fontes incluídas no aplicativo.
## v0.14.5 — 2026-12-02
- Aparência WLK Normal e WLK Clássico com escolha em Configurações.
- Mapa com busca, zoom e Enquadrar mapa na barra compacta. O painel de detalhes pode ser recolhido.
- O menu do equipamento ou da conexão abre junto ao ponto selecionado.
## v0.14.4 — 2026-12-01
- Os comandos da faixa, dos menus e dos painéis usam ícones vetoriais de traço fino nos temas Claro, Escuro e Clássico.
- Em Aparência, escolha o traço fino na cor de destaque ou o traço colorido por ação.
## v0.14.3 — 2026-12-01
- Novo visual com faixa de opções, busca no título e comandos de topologia.
- Em Exibir, escolha Faixa de opções, Menus ou Vidro. Ctrl+1, Ctrl+2 e Ctrl+3 alternam os modos.
## v0.14.2 — 2026-12-01
- Ajustados os botões, o filtro das tabelas e os títulos das novidades ao tamanho do tema.
- Configurações: a página Atualizações usa a largura do painel e mostra a versão de retorno e o motivo de bloqueio no idioma escolhido.
- No tema Clássico, o ícone da categoria selecionada aparece em branco.
- A busca de versões e o download usam o canal direto do GitLab.
## v0.14.1 — 2026-11-28
- Antes de instalar: o retorno à 0.14.0 ficará bloqueado porque ela descarta campos novos ao salvar projetos e preferências. Before installing: returning to 0.14.0 will be blocked because it drops new fields when saving projects and settings.
- Visual revisto em todas as janelas: painel lateral, abas, lista de coletas, painel do equipamento e barra de situação com a versão. Refined look in every window: side panel, tabs, captures list, device panel and status bar with the version.
- Configurações: Tamanho da interface com Pequeno, Médio e Grande, que vale na hora em todas as janelas. Settings: Interface size with Small, Medium and Large, applied right away to every window.
- Menu do ícone na barra de tarefas com Configurações e ícones. Taskbar icon menu with Settings and icons.
## v0.14.0 — 2026-11-27
- Juntar várias coletas num mapa só ficou mais rápido, com o mesmo resultado de antes. Merging several captures into one map is faster, with the same results as before.
## v0.13.0 — 2026-11-27
- A junção de várias coletas num mapa só também passou para o componente novo (nettopology_motor.dll). O resultado é o mesmo de antes. Merging several captures into one map also moved to the new component, with the same results as before.

## v0.12.0 — 2026-11-27
- A leitura das coletas passou para um componente novo, mais rápido (nettopology_motor.dll, que fica junto do programa). O resultado é o mesmo de antes: mesmos equipamentos, enlaces e portas. Reading of captures moved to a new, faster component (nettopology_motor.dll, next to the program), with the same results as before.
- O programa sai com os nomes reais dos seus componentes, sem embaralhar. The program now ships with the real names of its components.

## v0.11.0 — 2026-11-27
- Visual novo em todas as janelas, com dois temas: Padrão e Clássico. A escolha fica em Configurações › Aparência e vale na hora para todas as janelas abertas. New look in every window, with two themes, Standard and Classic, chosen in Settings › Appearance.
- Dez cores para a moldura das janelas no tema Padrão. Ten window-frame colors in the Standard theme.
- Ícones coloridos nos menus, na faixa de comandos e nas Configurações; quem preferir pode voltar aos ícones de linha. Colored icons in menus, ribbon and Settings, with the option to keep line icons.
- Configurações com a lista de páginas à esquerda e uma página por vez. A página Aparência reúne o tema, a cor da janela, claro ou escuro, o tamanho da interface e os ícones. Settings show the page list on the left and one page at a time; Appearance gathers theme, window color, light or dark, interface size and icons.
- Mensagens e o aviso de versão nova no formato de mensagem, com o texto principal em destaque e os botões embaixo. Messages and the new-version notice use a message layout with the main text highlighted and buttons at the bottom.
- Tabelas mais compactas e o filtro por tipo numa caixa "Mostrar". Compact tables and a "Show" box for the type filter.
- Exportar inventário: a última opção não fica mais cortada no tema Clássico. Export inventory: the last option is no longer cut off in the Classic theme.
## v0.10.0 — 2026-11-20
- Antes de atualizar ou reiniciar o NetTopology, instale o Microsoft .NET 11 Desktop Runtime (x64). Before updating or restarting NetTopology, install Microsoft .NET 11 Desktop Runtime (x64).
- A nova tela inicial reúne o painel, a busca e as ações de topologia na faixa de comandos.
- As configurações estão organizadas por assunto, com pesquisa e ajuda da página. Os atalhos de teclado e o guia podem ser abertos pela aba Ajuda.
- O cálculo de mapas com muitos equipamentos ficou mais rápido.

## v0.9.61 — 2026-11-17
- Escala padrão em 80% para novas configurações e Restaurar; escolhas salvas são preservadas.

NetTopology — Histórico completo de mudanças e correções
© 2024-2026 Fabio Fernando Giacomelli. Todos os direitos reservados. Uso conforme TERMOS-DE-USO.txt

Todas as versões, da mais nova para a mais antiga. Nada é apagado: cada versão nova entra no topo.

## v0.9.60 — 2026-11-11
- Tudo o que o NetTopology grava (preferências, aparência, registros, diagnósticos e os arquivos da atualização) agora fica na pasta "dados", dentro da pasta do programa. Vale para o portátil e para o instalado. Nada mais fica espalhado pelo Windows.
- Na primeira abertura desta versão, o NetTopology traz para a pasta "dados" o que estava nos lugares antigos. Ele copia, confere cada arquivo e só então apaga o antigo, para nenhuma preferência se perder.
- O instalador cria a pasta "dados" já com permissão de escrita. Desinstalar continua apagando tudo, inclusive essa pasta.
- A "Escala da interface" vem em 90%, e todas as janelas do NetTopology ficam em 90%. Quem usava o padrão antigo, 100%, passa para 90%. Quem tinha escolhido outro valor continua com ele. "Restaurar configurações" também volta para 90%.

## v0.9.59 — 2026-11-09
- Atualização pelo instalador: se a versão nova não puder ser instalada, o NetTopology avisa e diz onde está o registro da instalação. Antes a versão antiga voltava sem dizer nada.
- Atualização com o NetTopology escondido na área de notificação: depois de atualizar ele volta escondido, como estava.
- "Iniciar com o Windows": o aviso de que deu certo só aparece depois de conferido. Se o Windows não aceitar, a opção volta ao que era e o aviso explica.
- Duas cópias do NetTopology no mesmo computador (a portátil e a instalada) não disputam mais o início com o Windows: vale a última em que você ligou a opção, e desligar numa não tira o início da outra.
- Pasta vigiada: se a pasta ficar inacessível (pendrive tirado, rede fora do ar), o NetTopology avisa, volta a vigiar sozinho quando ela reaparece e lê as coletas que chegaram nesse meio tempo. Antes parava de vigiar sem avisar.
- Abrir uma coleta com o NetTopology já aberto não cria mais um segundo ícone na área de notificação.
- Se as configurações não puderem ser lidas, o arquivo antigo fica guardado e o NetTopology avisa onde, antes de voltar ao padrão.
- Coletas salvas em ANSI ou UTF-16 abrem com os acentos certos.
- Versão nova com o NetTopology escondido: o aviso aparece também ao lado da hora; clicar nele abre a janela.

## v0.9.58 — 2026-11-08
- Configurações reorganizadas, na mesma ordem e com os mesmos nomes dos outros apps: Aparência e Pasta vigiada à esquerda; Atualizações, Energia, Windows, Logs e diagnóstico, Privacidade e Backup à direita.
- O novo cartão "Windows" junta "Iniciar com o Windows", "Ao fechar, continuar na área de notificação" e o ícone ao lado da hora. Nenhuma escolha se perdeu: só mudaram de lugar.

## v0.9.57 — 2026-11-08
- Nova opção "Iniciar com o Windows", em Configurações: ao entrar no Windows, o NetTopology abre sozinho e fica escondido na área de notificação, ao lado da hora. Dois cliques no ícone mostram a janela.
- O instalador tem a caixa "Iniciar o NetTopology com o Windows".
- Abrir o NetTopology de novo quando ele já está aberto mostra a janela que já existe, em vez de abrir outra.
- Desinstalar também tira o NetTopology da inicialização do Windows.

## v0.9.56 — 2026-11-07
- O X da janela agora só esconde o NetTopology, que continua na área de notificação, ao lado da hora. Isso já vem ligado, inclusive para quem atualizar.
- Para fechar de vez, use "Fechar o NetTopology" no menu do botão direito do ícone. Na primeira vez que a janela se esconder, aparece um aviso explicando.
- A opção continua nas Configurações para quem preferir que o X feche de verdade.

## v0.9.55 — 2026-11-06
- Ícone da área de notificação: dois cliques abrem o NetTopology, o botão direito abre o menu e um clique sozinho não faz nada.

## v0.9.54 — 2026-11-06
- Ícone da área de notificação igual ao dos outros apps: ocupa o quadrado inteiro, fica cinza quando nenhuma coleta está aberta, e qualquer clique abre o menu, com "Abrir o NetTopology" e "Fechar o NetTopology" no fim.
- Os atalhos do NetTopology (Área de Trabalho, Menu Iniciar e barra de tarefas) agora mudam de cor junto com o tema escolhido.
- O ícone da área de notificação é o mesmo desenho do canto da janela, só maior.

## v0.9.53 — 2026-11-06
- Ícone da área de notificação mais nítido, com uma pequena folga em volta como os ícones vizinhos, e bolinha com contorno branco.
- O menu do ícone mostra na primeira linha quantas coletas estão no mapa.

## v0.9.52 — 2026-11-06
- Ícone na área de notificação, ao lado da hora: grande e fácil de ver, nas cores do tema. Clique para abrir a janela; o botão direito abre o último projeto, os recentes e a pasta vigiada.
- Bolinha no ícone: verde quando as coletas foram lidas, amarela quando alguma ficou de fora.
- Pasta vigiada: escolha uma pasta e cada coleta nova que cair nela entra sozinha no mapa, com um aviso saindo do ícone.
- Nova opção nas Configurações para o NetTopology continuar aberto na área de notificação ao fechar a janela (desligada no padrão).

## v0.9.51 — 2026-11-05
- Textos das telas no padrão dos outros apps: títulos do inventário sem letras maiúsculas, "Exportar backup…" e "Importar backup…" nas Configurações, e as mesmas palavras dos outros apps (Configurações, logs, Excluir).

## v0.9.50 — 2026-11-04
- Botões, campos, listas e menu lateral mais compactos, com os mesmos tamanhos dos outros apps.
- Janelas de Novidades e Termos de Uso com menos espaço em volta do texto.

## v0.9.49 — 2026-11-04
- Inventário do equipamento mais limpo: colunas sem nenhum dado no equipamento não aparecem (a exportação continua com todas) e os textos ficaram no tamanho padrão dos outros apps.

## v0.9.48 — 2026-11-03
- A rodinha do mouse agora rola a janela também com o mouse em cima das tabelas e listas, mesmo as curtas, que já cabem inteiras. Antes a janela parava de rolar nesses lugares.

## v0.9.47 — 2026-11-03
- Tabelas mais compactas e iguais às dos outros apps: linhas e cabeçalho mais baixos, e os nomes das colunas sempre inteiros. O "Espaço entre as linhas" nas Configurações continua deixando as linhas mais juntas ou mais folgadas.

## v0.9.46 — 2026-11-03
- As opções de marcar agora ficam gravadas também quando são trocadas pelo leitor de tela ou por outra ferramenta de acessibilidade do Windows. Antes só ficavam gravadas com o clique do mouse ou a tecla de espaço.

## v0.9.45 — 2026-11-02
- Desinstalar com o NetTopology aberto agora fecha o app antes e apaga tudo, sem deixar programa, atalho ou dados para trás.
## v0.9.44 — 2026-11-02
- Abrir um arquivo que não é coleta (vazio, imagem ou outro texto) agora avisa: o arquivo não entra no mapa e o aviso lembra que os comandos de coleta estão na Ajuda (?). Antes a tela ficava em branco sem explicação. As coletas boas abertas junto continuam entrando.
- Exportar por cima de um arquivo que está aberto no Excel ou no Visio agora diz para fechar o arquivo lá e tentar de novo. Salvar numa pasta sem permissão diz para escolher outra pasta.
## v0.9.43 — 2026-11-01
- Avisos de erro mais claros: quando algo não dá certo (salvar, exportar, abrir uma coleta ou projeto, backup, logs ou diagnóstico), o aviso diz o que não deu e o que fazer, sem a mensagem técnica do Windows. O detalhe técnico fica guardado no pacote de diagnóstico.
- Configurações › Aparência › Restaurar configurações: a confirmação agora tem os botões "Restaurar configurações" e "Cancelar", no lugar de "Sim" e "Não".
- Atualizar fica ainda mais seguro: a atualização só troca os arquivos do programa e nunca mexe nas suas preferências nem nos seus dados.
## v0.9.42 — 2026-11-01
- Desinstalar o NetTopology instalado agora apaga tudo: o programa, os atalhos e também as preferências e registros que ele guardou em %LOCALAPPDATA%\NetTopology. Nenhuma pasta ou arquivo fica para trás.
- Atualizar continua sem perder nada: as preferências e os dados ficam como estavam.
## v0.9.41 — 2026-11-01
- Novo instalador (.msi), além do portátil (zip). Ele instala só para você, sem pedir administrador, e cria atalho na Área de Trabalho e no Menu Iniciar (pasta NetTopology, com "Desinstalar NetTopology"). O app aparece em Configurações › Aplicativos e desinstala por lá.
- Instalado, o NetTopology guarda as preferências em %LOCALAPPDATA%\NetTopology e se atualiza sozinho pelo instalador novo. O portátil continua como sempre: tudo na pasta dele, atualizado pelo zip.

## v0.9.40 — 2026-10-31
- Janela esticada depois de mudar a resolução da tela (Área de Trabalho Remota ou outro monitor): a janela principal ocupa a altura toda, sem faixa preta embaixo. As janelas internas (inventário, detalhes, legenda e outras) também podem crescer até a altura nova da tela.

## v0.9.39 — 2026-10-31
- Configurações › Aparência: o botão principal da prévia também aparece sem negrito, igual aos botões do app.

## v0.9.38 — 2026-10-31
- As planilhas do Excel exportadas também saem sem negrito no cabeçalho e no título.

## v0.9.37 — 2026-10-31
- Tabelas: quando falta espaço, as colunas extras saem primeiro e o nome só encurta depois. A tabela inteira usa um tamanho só de letra.
- Interfaces: com a janela estreita, as listas de filtro descem para a linha de baixo em vez de ficarem cortadas.
- Letras sem negrito em todo o app, inclusive no desenho e nos arquivos exportados (SVG, draw.io, Visio). Só os títulos das janelas e dos cartões ficam um pouco mais fortes. Os tamanhos de letra seguem um padrão só.

## v0.9.36 — 2026-10-31
- O backup tem extensão própria: o Exportar grava NetTopology-Backup-AAAAMMDD-HHMMSS.ntbak. O Importar abre o .ntbak e também os backups antigos (.json).
- Configurações: Logs e Diagnóstico viraram um cartão só, "Logs e diagnóstico".

## v0.9.35 — 2026-10-31
- O menu lateral e a área do desenho viraram dois painéis iguais, com contorno fino na cor do tema, cantos arredondados e o mesmo espaço entre eles — com o menu fixo, recolhido ou aberto por cima, e também nas tabelas.

## v0.9.34 — 2026-10-31
- Cantos arredondados em tudo o que abre por cima da tela: menu lateral por cima, listas das caixas de escolha, menus (Exportar e botão direito), dicas ao passar o mouse, avisos e cartões — com a borda e a sombra acompanhando o canto, no claro e no escuro.

## v0.9.33 — 2026-10-31
- O arquivo exportado para o draw.io leva o nome NetTopology.

## v0.9.32 — 2026-10-31
- Ao mudar o tamanho da janela (por exemplo, sair do tela cheia), o desenho se ajusta de novo à tela — a não ser que você tenha mexido no zoom ou arrastado o desenho.
- Configurações: a barra de rolagem não encosta mais nos cartões da direita.

## v0.9.31 — 2026-10-29
- Configurações › Aparência com mais opções, como nos outros apps: Escala da interface e Escala das janelas, Ferramentas (texto ou ícones), Tamanho dos ícones da barra retraída, Texto nítido (ClearType), Avisos flutuantes na barra com o tempo, Espaço entre as linhas e Tamanho da fonte das tabelas.
- O cartão "Privacidade" ficou com esse nome.
- Novidades mostra todas as versões e abre sozinha depois de atualizar (dá para desligar na própria janela).
- Busca e filtro das tabelas aceitam vários termos separados por vírgula.

## v0.9.30 — 2026-10-29
- O programa é o NetTopology.exe e o pacote é NetTopology_v<versão>_executavel_sem-runtime.zip.
- As preferências e os projetos salvos continuam valendo.
- Versões novas em gitlab.com/fabioffg/NetTopology.

## v0.9.29 — 2026-10-29
- Configurações completas como nos outros apps: novos cartões Energia (impedir o repouso do computador com o app aberto), Logs (Pasta de logs e Compactar logs) e Privacidade e Hello (permitir captura e compartilhamento).
- Aparência: botão "Restaurar configurações", que volta as preferências ao padrão sem mexer nos projetos.
- A Ajuda abre como nos outros apps: cada clique abre uma janela nova, uma ao lado da outra.

## v0.9.28 — 2026-10-29
- A dica que aparece ao passar o mouse ficou igual à dos outros apps.

## v0.9.27 — 2026-10-29
- Menu lateral igual ao dos outros apps: Diagrama, Equipamentos, Enlaces e Interfaces ficam à esquerda, com ícone e a contagem; as opções continuam embaixo.
- A coluna da esquerda pode ser alargada ou estreitada arrastando a borda, e a largura fica guardada.
- O botão ☰ recolhe a coluna em ícones; recolhida, ele mostra a lista por cima do desenho, e o alfinete fixa a coluna aberta de novo.
- O número de portas agora aparece ao lado de "Interfaces".
- Legenda: o port-channel aparece só com o anel, sem os três riscos.

## v0.9.26 — 2026-10-29
- Configurações › Backup: "Exportar…" salva as suas escolhas (camadas, cabeçalhos, ícones, localidades, legenda e aparência) num arquivo; "Importar…" junta ao que já existe, sem apagar nem trocar nada, e "Desfazer importação" volta tudo como estava.
- Configurações › Backup mostra a pasta onde ficam os dados, com o botão "Abrir pasta".
- Configurações › Diagnóstico: "Gerar pacote de diagnóstico…" salva um arquivo com a versão, o sistema e os registros de erro (sem as coletas) para mandar quando der problema.

## v0.9.25 — 2026-10-27
- Todas as janelas com o mesmo visual dos outros apps: barra com a marca do app, área com cantos arredondados e o nome "NetTopology · janela".
- Mensagens do app numa caixa própria, que acompanha o claro e o escuro, com Sim/Não em português e Esc para cancelar.
- Ajuda nova: não trava o app, mostra a versão, tem os botões "Termos de Uso" e "Novidades" e o "Sobre" no fim. O botão "Sobre" saiu do topo.
- Novidades: mostra o que mudou na versão instalada.
- Configurações: abrem sem travar o app, uma só por vez, com o "Fechar" embaixo e o aviso "Salvo." ao mudar algo.
- Aparência no formato dos outros apps: modo em cartões, paletas em 5 colunas e uma prévia.
- Listas, campos, caixas de marcar, menus e tabelas com o mesmo desenho dos outros apps, inclusive no escuro.
- Termos de Uso com o botão "Tenho autorização e aceito".
- Ao salvar uma exportação, um aviso rápido embaixo mostra o nome do arquivo salvo.
- Aviso de versão nova mostra as primeiras melhorias e "Ver todas"; o "Depois" avisa que vai lembrar na próxima abertura.
- O pacote sai só "sem-runtime" (precisa do .NET 10 Desktop Runtime x64).

## v0.9.24 — 2026-10-27
- A partir da próxima versão, o app sai só no pacote "sem-runtime", que precisa do .NET 10 Desktop Runtime (x64) instalado.
- Quem usa o pacote "com-runtime" e já tem o .NET 10 instalado passa sozinho para o "sem-runtime" na atualização; sem o .NET 10, o app avisa onde baixar.

## v0.9.23 — 2026-10-27
- Configurações com o mesmo visual dos outros apps: título, cartões "Aparência" e "Atualizações" lado a lado e o botão "Fechar" embaixo.
- Na barra de cima, o botão de claro/escuro virou o botão de Aparência, que abre a escolha do modo e das cores (antes do ⚙ e do ?).

## v0.9.22 — 2026-10-27
- Abrir um projeto junto com outros arquivos agora avisa que só o projeto foi aberto (antes os outros eram ignorados sem dizer nada).
- O painel de portas do equipamento abre mais rápido em switches com muitas portas.
- Desenhos com muitos cabos ficam mais leves ao mexer.

## v0.9.21 — 2026-10-27
- Vizinho sem nome (telefone, AP, servidor) que aparece pelo endereço MAC não é mais cortado: antes dois aparelhos diferentes podiam virar um só.
- FortiGate e FortiSwitch: as portas "port1", "port2"… voltam a aparecer na aba Interfaces e no resumo de portas, com o nome certo no desenho.
- O modo do Organizar "por tipo" e os modos sem nomes das camadas continuam escolhidos depois de fechar e abrir o app.
- Ao fechar uma das coletas abertas, as camadas, o cabeçalho, os ícones e as localidades voltam a ser os guardados para as que ficaram.
- Se o arquivo de configuração estiver estragado, o app começa do zero e volta a guardar as escolhas (antes pedia o aceite dos Termos toda vez).
- Excel: versões como "16.10" e números de série longos ficam como texto (antes o Excel mostrava 16.1 ou 1,2E+11); texto muito longo não estraga mais a planilha.
- CSV: descrição de porta que começa com "=", "+", "-" ou "@" não vira fórmula no Excel.
- SVG e draw.io: nomes com caracteres estranhos colados do terminal não estragam mais o arquivo.
- Exportar com nada visível no desenho não dá mais erro.
- Exportar: o arquivo só é gerado depois de escolher onde salvar; erro ao gravar (arquivo aberto no Excel, pasta sem permissão) mostra um aviso em vez de fechar o app, também no inventário.
- Logo e ícones com "#" ou "%" no nome do arquivo agora abrem.
- Arrastar uma pasta para a janela abre as coletas que estão nela.
- Arrastar um equipamento e trocar de janela no meio (Alt+Tab) não deixa mais o cartão grudado no mouse.
- Atualização: o pacote só é instalado se conferir com a lista assinada pelo autor; o aviso de versão nova acompanha a troca de tema.
- Desenhos grandes ficam mais rápidos para montar e redesenhar.

## v0.9.20 — 2026-10-27
- Barra de cima igual à dos outros apps: a versão aparece como "v0.9.20", e Configurações e Ajuda viraram botões só com ícone (o nome aparece ao passar o mouse).
- O pacote agora traz só o programa (com ou sem o runtime).

## v0.9.19 — 2026-10-26
- Atualização: com o disco cheio, o app avisa na hora "Sem espaço no disco. Libere espaço e tente de novo." (antes esperava 1 minuto e dizia que o arquivo estava em uso).
- Atualização: quando o site responde com erro (ex.: arquivo não encontrado), o app diz "Não deu certo. Tente de novo." em vez de "Sem conexão".
- Projeto (.topologia): o "espaço entre portas" abre igual no HTML e no programa.

## v0.9.18 — 2026-10-26
- Atualização: quando o site das versões está com muito acesso, o app agora avisa "O site está ocupado. Tente daqui a alguns minutos." em vez de "Sem conexão".
- Atualização: se o antivírus segura o arquivo baixado por alguns segundos, o app espera e instala; só avisa "O arquivo baixado está em uso" se continuar preso.
- "Sem conexão" aparece só quando falta internet de verdade; os outros problemas mostram "Não deu certo. Tente de novo."

## v0.9.17 — 2026-10-26
- Barra de cima mais fina, igual à dos outros apps: o nome do app com a versão à esquerda e os botões à direita.
- As abas Diagrama, Equipamentos, Enlaces e Interfaces ficam numa faixa logo abaixo da barra, com a aba aberta destacada.

## v0.9.16 — 2026-10-26
- As 15 paletas de cores dos outros apps: Homem de Ferro, Capitão América (padrão), Homem-Aranha, Hulk, Thor, Pantera Negra, Viúva Negra, Doutor Estranho, Feiticeira Escarlate, Thanos, Loki, Venom, Jaqueta Amarela, Valinhos e Campinas, todas com claro e escuro. A Campinas mostra uma faixa arco-íris embaixo da barra de cima.
- Quem usava uma das paletas da versão anterior passa para a Capitão América.
- A janela "Atualizar o NetTopology" ficou no tamanho do resto do app (letras e botões iguais aos das Configurações).
- Ícones dos botões (tema, Configurações, Ajuda, Sobre, zoom, editar a legenda) no mesmo traço fino dos outros apps.
- Cantos e tamanhos iguais aos dos outros apps: cartões, linhas da tabela e letra das janelas.
- A janela Aparência abre sem travar o programa.
- Janela maximizada fica dentro da área de trabalho, sem cobrir a barra de tarefas.
- Na versão para navegador, com a escala grande num notebook, o menu Exportar passava da tela; agora ele rola por dentro.

## v0.9.15 — 2026-10-24
- Salvar projeto: em Exportar › Salvar projeto (.topologia), um arquivo com as coletas e tudo o que você ajustou (posições, camadas, localidades, cabeçalho e logo, ícones). Abre igual no navegador e no programa, em qualquer computador, por Abrir coletas… ou arrastando o arquivo.
- Firewalls em alta disponibilidade: o par aparece dentro de uma moldura "FIREWALL CLUSTER · HA", no desenho e nas exportações.
- Inventário do equipamento com as VLANs (número, nome, status e portas) e os trunks (VLAN nativa, VLANs permitidas e ativas), também no CSV, JSON e Excel do inventário.

## v0.9.14 — 2026-10-24
- Visual novo, igual ao dos outros apps: letra, botões, campos, tabelas e barras de rolagem no mesmo padrão.
- Nova janela Aparência (em Configurações › Aparência…): modo Claro, Escuro ou Seguir o Windows e 9 paletas de cores (Original, Suavizada, Azul acinzentado, Azul suave, Coral suave, Petróleo e turquesa, Índigo, Âmbar e Jaqueta Amarela), com prévia na hora, "Restaurar padrão" e "Salvar aparência".
- As paletas antigas foram trocadas pelas novas: quem usava uma delas passa a usar a Original.
- As janelas (Configurações, Inventário, Sobre e as outras) ganharam a barra de título fina, com o nome da janela.

## v0.9.13 — 2026-10-23
- Trocar o ícone do equipamento: no painel do equipamento, "Trocar ícone" abre a escolha entre os ícones do app, ícones no estilo Visio (roteador, switch, switch L3, firewall, access point, servidor, computador, telefone IP, impressora, câmera, nuvem) ou uma imagem sua (PNG ou JPG).
- O ícone vale só para aquele equipamento ou para todos do mesmo tipo, e fica guardado.
- O ícone escolhido aparece no desenho e em todas as exportações; no Visio cada ícone é uma forma separada, que dá para trocar lá também.
- O logo, o cabeçalho, os nomes das localidades e das camadas e a legenda dos cabos agora ficam guardados de uma abertura para outra.

## v0.9.12 — 2026-10-23
- Inventário do equipamento em janela completa: ocupa a tela toda, com os botões Exportar (Excel / CSV) e Exportar (JSON) no topo.
- A janela do inventário só rola para cima e para baixo: as tabelas usam a largura toda e a descrição quebra a linha, sem barra para o lado.
- Painel de portas: em janela estreita o módulo SFP desce para a linha de baixo em vez de rolar para o lado.
- Visio: cada cabo agora é uma linha de verdade; ao clicar aparecem as duas pontas do cabo, e não mais um quadrado em volta.

## v0.9.11 — 2026-10-22
- Atualizar ficou mais simples: "Baixar e instalar" abre a janela "Atualizar o NetTopology" com tudo o que mudou desde a sua versão; em "Instalar" o app baixa, instala sozinho e reabre, sem precisar ir a nenhum site.
- Depois de atualizar, o app avisa "NetTopology atualizado" e mostra as melhorias da versão nova.
- Em Configurações › Atualizações: "Verificar atualização", e quando tem versão nova aparecem "Baixar e instalar" e "Ver o que mudou".
- Na versão para navegador, "Ver o que mudou" mostra as novidades de todas as versões novas.
- Nomes dos arquivos mais curtos: NetTopology_vX_executavel_sem-runtime.zip e _com-runtime.zip.

## v0.9.10 — 2026-10-22
- Versão de manutenção, igual à v0.9.9: confirma a atualização automática pelo GitLab (quem tem a v0.9.9 recebe o aviso e atualiza pelo botão Atualizar).

## v0.9.9 — 2026-10-22
- As versões novas passam a ser publicadas no GitLab (gitlab.com/fabioffg/NetTopology); o aviso de versão nova e o botão Atualizar procuram lá.

## v0.9.8 — 2026-10-21
- Aviso de versão nova sem o botão "Pular esta versão": versão nova sempre aparece; "Depois" fecha e o aviso volta na próxima abertura.
- Tabelas cabem na tela com a escala grande ou em notebook: o texto quebra a linha e as colunas ficam mais juntas; quando não cabe mesmo, o nome do equipamento fica parado ao rolar para o lado.
- Exportar inventário com escala grande: os botões Exportar e Cancelar ficavam abaixo da tela; agora ficam sempre à vista.
- A opção "Ambos (.zip com Excel e JSON)" saía para fora da janela de exportar.
- O número de linhas da aba Equipamentos ficava cortado entre os filtros.
- Termos de Uso no navegador com escala grande: o botão Fechar ficava abaixo da tela.

## v0.9.7 — 2026-10-20
- Escala da tela de 80% a 150% (Configurações › Aparência): o app inteiro fica menor ou maior, inclusive as outras janelas; 100% é o tamanho normal.
- Com a escala grande, a barra do topo encolhe sozinha para não cortar os botões.

## v0.9.6 — 2026-10-20
- Aviso de versão nova: toda vez que o app abre, ele confere se há versão mais nova e mostra um aviso no canto com o que mudou.
- Botão Atualizar no aviso: baixa a versão nova, confere o arquivo, troca sozinho e reabre o app já atualizado (suas preferências continuam).
- Configurações › Atualizações: versão atual, opção para avisar ou não sobre versão nova e o botão "Procurar agora".
- No app aberto pelo navegador, o aviso de versão nova traz o botão para baixar a versão nova.
- Termos de Uso numa janela própria na primeira abertura, antes de o app aparecer, com Aceito / Não aceito.

## v0.9.5 — 2026-10-19
- Licença: o app passa a ser de uso gratuito, com todos os direitos reservados ao autor (veja Termos de Uso).
- Na primeira abertura aparecem os Termos de Uso para aceitar; sem aceitar, o app não abre. Os Termos também ficam no botão "Termos de Uso" da tela Sobre.
- Tela Sobre com o resumo da licença: pode usar de graça, inclusive no trabalho; não pode modificar, copiar para outras pessoas nem vender.
- Painel do equipamento (clique no desenho) sem rolagem para o lado: as portas aparecem em lista, cada uma com status, cabo, VLAN e velocidade na mesma linha e, embaixo, o vizinho e a descrição.
- Equipamento sem o status das portas: a lista mostra porta, vizinho e se o enlace foi visto pelos 2 lados ou por 1.
- Aba Hardware do painel em lista: nome, descrição, modelo e nº de série de cada peça.
- Pacote com runtime traz a pasta Licencas com as licenças dos componentes de terceiros.
- Botão "Inventário completo" do painel do equipamento aparecia sem formato de botão.
- Textos das portas não quebram mais no meio da palavra no painel do equipamento.

## v0.9.4 — 2026-10-13
- Inventário do equipamento sem a caixa de aviso de "não coletado" (o subtítulo já mostra se o equipamento foi coletado).
- O pacote com runtime levava um arquivo de preferências que não devia ir junto.

## v0.9.3 — 2026-10-10
- O arquivo de novidades que vem no pacote agora é o histórico completo: todas as mudanças e correções de todas as versões.

## v0.9.2 — 2026-10-10
- Tela Sobre mostra também o cargo do autor (Senior Lead, Network Support); em inglês aparece como "Position".

## v0.9.1 — 2026-10-10
- Prova de autoria: cada versão sai assinada digitalmente pelo autor, e os arquivos exportados (PNG, SVG, Excel, Visio, draw.io, JSON) levam a identificação do programa e do autor nas propriedades do arquivo. As planilhas CSV ficam sem marca, para não aparecer nada a mais no Excel.
- O oval do port-channel saía preto nas imagens exportadas pela versão para navegador (PNG, SVG e Excel).
- Contagem de portas: o total de portas, a aba Interfaces, o resumo do equipamento e o painel agora contam só as portas físicas (sem port-channel, VLAN e portas internas).

## v0.9.0 — 2026-10-10
- Port-channel no desenho: os cabos do mesmo agregado ficam juntos no lado do cartão e ganham um oval fino atravessando os cabos, com uma plaquinha com o nome verdadeiro (Po1, Port-channel10…). Quando o agregado vai reto de um equipamento ao outro, fica um oval só, no meio; se o nome for diferente em cada ponta, a plaquinha mostra os dois ("Po1 ⇄ Po10"). Lido do show etherchannel summary (Cisco IOS/IOS-XE) e do show port-channel summary (Nexus). A legenda ganha o item "port-channel (agregação)" quando há agregado, e passar o mouse no cabo mostra o port-channel. Aparece no desenho, no PNG, no SVG e no Excel; no Visio e no draw.io ainda não.
- Painel de portas como a frente do switch: cada membro da pilha é uma caixa escura com o número do membro, as portas de cobre (ímpares em cima, pares embaixo, com a trava do RJ45) e o módulo SFP à direita (gaiola metálica); porta de gerência no mesmo chassi; legenda das cores e dos formatos. Passar o mouse mostra status, cabo, velocidade, VLAN e descrição; clicar leva à linha da porta.
- Inventário de cada equipamento só com o que é dele: modelo, versão, nº de série, pilha, portas e hardware, sem vizinhos (também na planilha e no JSON do equipamento).
- Inventário: clicar no título da coluna ordena (de novo inverte); status na ordem conectada → livre → desativada → sem SFP → erro; porta e VLAN pelos números (Gi1/0/2 antes de Gi1/0/10).
- Aba Interfaces virou o inventário de portas: totais no topo (portas, conectadas, livres, desativadas, fibra, UTP e % em uso), visão "Por equipamento" (portas, conectadas, livres, desativadas, problema, UTP, fibra e barra de % em uso, ordenável) e "Todas as portas" com filtros em listas (equipamento, status e cabo). Só portas físicas e sem vizinhos.
- Aba Equipamentos: clicar no nome abre o inventário do equipamento (antes levava ao desenho).
- Exportar inventário: escolha os tipos de equipamento (com quantos tem de cada, coletados / total), só os coletados, com portas e hardware, e o formato: Excel (.xlsx), CSV, JSON ou os dois juntos num .zip. Opção "um arquivo por equipamento": um .zip com uma pasta por tipo; nomes repetidos viram "(2)". O app lembra as últimas escolhas.
- Excel de verdade (.xlsx): cabeçalho colorido, filtro nas colunas, primeira linha congelada, largura pelo conteúdo, números como número (nº de série com zero na frente continua texto) e a imagem do desenho numa aba própria. Novo "Relatório completo (Excel)" no menu Exportar: desenho, equipamentos, interfaces, hardware e enlaces (com o port-channel de cada ponta).
- Cada aba (Equipamentos, Enlaces, Interfaces) tem o seu Exportar, com o que está na tela (filtros e ordem da tabela), em Excel, CSV, JSON ou os dois; no JSON os números saem como número.
- Alinhar equipamentos: com 2 ou mais marcados, o botão direito alinha em cima, no meio, embaixo, à esquerda, no centro ou à direita, ou distribui com o mesmo espaço (3 ou mais). Quem ficaria em cima de outro é afastado; as posições ficam guardadas como se tivessem sido arrastadas.
- Espaço entre portas no painel Desenho: automático (espalha no lado inteiro) ou fixo de 16 a 60 px, com as portas juntas no meio do lado; o cartão cresce se precisar.
- Localidades: clicar no nome da localidade no desenho renomeia; dar o mesmo nome a duas localidades junta as duas num bloco só; nome em branco volta ao original.
- Visual novo: painel lateral em cartões com a barrinha da cor do tema no título, opções do desenho como chaves liga/desliga, campos e listas arredondados, menus mais arredondados e com sombra.
- Versão também dos equipamentos não coletados quando o vizinho anuncia (APs, telefones Cisco, switches HP), com a mesma regra na tabela, no inventário e nas exportações; "Sistema" não repete quando é só a versão.
- "Peças" agora se chama "Hardware" em toda a tela, nas planilhas e no JSON.
- Ajuda atualizada: 9 passos com tudo o que é novo, tabela com todos os comandos de coleta de cada fabricante (um por linha) e a explicação do port-channel. Tela Sobre conferida.

## v0.8.0 — 2026-10-09
- Nova aba Interfaces: todas as portas de todos os equipamentos, com status, cabo, tipo, velocidade, duplex, VLAN, descrição e vizinho, e filtros por status, por cabo e por texto.
- Cabo de cada porta: Cobre (UTP), Fibra, DAC ou Sem módulo — pelo tipo da porta (Cisco IOS, Nexus, Aruba) ou, se não diz, pelo módulo instalado naquela porta. FortiGate, FortiSwitch, Huawei, H3C e Juniper não informam (fica "não informado").
- Inventário mais enxuto: aba Equipamentos só com nome, tipo, modelo, versão e número de série, com filtro por tipo e por texto. Sem o IP dos equipamentos (tela e planilha).
- Planilhas para o Excel: inventário (sem IP, com portas de fibra e de cobre) e interfaces (com o cabo de cada porta; o arquivo agora se chama "-interfaces.csv"). Menu Exportar diz "Excel / CSV".
- Painel do equipamento: linha "Portas: N conectadas de M · Fibra · Cobre" no resumo e coluna Cabo na aba Portas; painel mais largo.
- Aba Avisos removida; aba Enlaces sem VLAN nativa e observação. As tabelas têm filtro próprio (não dependem mais do MOSTRAR).
- Arrastar equipamentos ficou bem mais leve, inclusive em desenhos grandes (só os cartões arrastados se movem), e soltar ficou cerca de 3 vezes mais rápido, com o mesmo resultado.
- Camadas: renomear (botão direito na faixa), criar camada nova logo abaixo de outra, apagar as criadas; "Nova camada…" também no menu do equipamento. Fica guardado por projeto.
- Cabeçalho do desenho com título, texto livre e o logo da empresa (reduzido para caber), em cima do desenho e nas exportações (PNG, SVG, Visio e draw.io). Fundo branco atrás do logo, para logo escuro não sumir no tema escuro. Botão "Cabeçalho e logo…" no painel Desenho.
- Organizar por localidade: um bloco por localidade, com cor e nome grande, e as camadas dentro. Com várias coletas, cada coleta vira uma localidade; com uma coleta só, os lugares saem pelo código no nome dos equipamentos; quem não tem vai com a maioria dos vizinhos. O automático escolhe por localidade quando há 2 ou mais lugares. Dá para renomear, esconder e mover equipamentos entre localidades; fica guardado por projeto.
- Ordenar a tabela por uma coluna com link (na versão para navegador) não funcionava.
- A janela de digitar nome (na versão para navegador) podia não responder com a aba em segundo plano; agora responde aos botões, ao Enter e ao Esc.

## v0.7.2 — 2026-10-07
- Firewall Cisco ASA: modelo, versão, número de série e tempo ligado não apareciam; agora aparecem no painel e nas planilhas.
- FortiWeb: versão e modelo agora aparecem.
- Nexus: portas com status "unknown" mostravam VLAN, duplex e velocidade nas colunas erradas.
- FortiGate e FortiSwitch 7.x: o tempo ligado volta a aparecer. Novo comando na lista de coleta: get system performance status.
- Ajuda: aviso mais claro quando a lista de comandos não está disponível.
- Nomes dos pacotes padronizados: um "sem-runtime" e um "com-runtime".

## v0.7.1 — 2026-10-05
- Novo botão ⚙ Configurações: aparência (modo Claro, Escuro ou Seguir o Windows e as 13 paletas de cores, 5 por linha) e idioma ficam numa janela própria. O painel lateral ficou só com as opções do desenho.
- O ícone na barra de tarefas segue a cor da paleta também quando o app é aberto por um atalho (área de trabalho, menu Iniciar); nenhum atalho é alterado.
- Botão principal com efeito suave ao passar o mouse.
- Cores de estado padronizadas: verde para porta conectada e enlace visto dos dois lados, âmbar para porta sem SFP e enlace visto de um lado só, vermelho para erro.

## v0.7.0 — 2026-10-05
- Paletas de cores Marvel: Homem de Ferro, Capitão América (padrão), Homem-Aranha, Hulk, Thor, Pantera Negra, Viúva Negra, Doutor Estranho, Feiticeira Escarlate, Thanos, Loki, Venom e Jaqueta Amarela. Todas com modo claro e escuro ("Inspiradas em heróis e vilões da Marvel, todas com claro e escuro").
- As paletas antigas saíram (Original, Suavizada, Azul acinzentado, Azul suave, Coral suave, Petróleo e turquesa, Índigo, Âmbar). Quem usava uma delas passa para o Capitão América; quem usava a Jaqueta Amarela continua nela.
- Contraste de textos e botões revisado em todas as paletas, no claro e no escuro (130 verificações, todas no mínimo 4,5:1).

## v0.6.3 — 2026-10-05
- Em desenhos muito grandes (várias coletas abertas juntas), alguns cabos passavam por cima de equipamentos; agora nenhum passa, no mesmo tempo. Coletas abertas sozinhas não mudam nada.

## v0.6.2 — 2026-10-04
- O ícone do app muda com o modo claro/escuro, além da paleta (usa a cor de destaque do modo atual), na barra de tarefas, na barra de título, no Alt+Tab e na aba do navegador, na hora — inclusive quando o Windows troca de tema com o app aberto ("Seguir o Windows").

## v0.6.1 — 2026-10-04
- Menus (Exportar e botão direito) usam as cores da paleta, em vez do cinza padrão do Windows.
- Ajuda: selos "sim" com os tons certos no tema escuro e sem esticar nas linhas de duas linhas.
- Removida a opção "sempre escura", que tinha sobrado (toda paleta tem claro e escuro).
- Janela maximizada sem corte nos botões e no topo; janelas Sobre e Ajuda com cantos arredondados, contorno e ✕ redondo.

## v0.6.0 — 2026-10-04
- Paletas de cores (as mesmas em todos os apps do autor): Original, Suavizada, Azul acinzentado, Azul suave, Coral suave, Petróleo e turquesa, Índigo, Âmbar e Jaqueta Amarela (preto e amarelo). Todas com modo claro e escuro, com amostras para escolher; a escolha fica guardada.
- Modo Claro, Escuro ou Seguir o Windows (acompanha a troca do Windows com o app aberto).
- O ícone do app muda com a paleta, na hora (barra de título, barra de tarefas, Alt+Tab e aba do navegador). Atalhos da área de trabalho e do menu Iniciar não são alterados (o app é 100% portátil).
- Caixas de marcar, seleção e botão principal seguem a cor da paleta; o texto em cima do destaque fica preto ou branco conforme a claridade da cor.
- Janela nova com barra de título própria: cantos arredondados com contorno (janela principal, Ajuda e Sobre) e botões minimizar/maximizar/fechar com fundo redondo ao passar o mouse (✕ vermelho). Em janela estreita o topo encolhe ("Abrir", "?", "ⓘ").
- Cantos da janela com um triângulo cinza em acesso remoto (o app agora pinta o próprio fundo).

## v0.5.0 — 2026-10-03
- Idioma Português / English: tela, painel do equipamento, tabelas, avisos, legenda, dicas, menus, Ajuda, Sobre, nomes das camadas e blocos no desenho, cabeçalhos das planilhas e nomes das formas no Visio e no draw.io. Padrão: idioma do Windows; a escolha fica guardada (no navegador, ou num arquivo ao lado do programa).
- Cabeçalho "SPEED" da aba Portas quebrava linha.
- Tipos de equipamento ficavam em português com o app em inglês.

## v0.4.0 — 2026-10-03
- Programa Windows nativo, com a mesma organização da versão para navegador e exatamente o mesmo resultado.
- Portátil: não instala nada e não grava nada fora da pasta do programa (nem em pastas temporárias ou de usuário); as preferências ficam ao lado do programa.
- Sempre dois pacotes: sem o runtime (menor, precisa do .NET 10) e com o runtime (roda sem instalar nada).
- Pacotes sem subpastas: tudo junto do programa.
- Largura das etiquetas de porta no desenho.
- Arredondamento de números igual ao da versão para navegador.

## v0.3.0 — 2026-10-03
- Primeira versão como programa Windows (.exe).
- Inventário por equipamento: abas Resumo (modelo, versão, nº de série, uptime, pilha, HA), Portas (status, VLAN, velocidade, descrição, vizinho, com filtros) e Peças (show inventory); planilhas de inventário e de portas.
- Exportar para Visio (.vsdx), além de PNG, SVG, draw.io e CSV, num botão único Exportar ▾.
- Seleção múltipla (Ctrl+clique, Ctrl+A), arrastar vários, mover para a camada pelo botão direito.
- Tela Sobre e licença GNU GPL v3.
- Barra do topo encolhe em janela estreita (sem rolagem para o lado).
- O mesmo vizinho visto por CDP e LLDP com nome de porta diferente virava 2 cabos (numa coleta: de 344 para 240 enlaces, o número certo).
- Escolha manual de camada empurrava outros switches de camada.
- Prompt "HOST $" do FortiWeb não era reconhecido; firewalls com "FW" sem hífen no nome saíam como "não identificado"; modelo de FortiWeb e FortiMail.
- Linhas 2 e 3 do cartão no Visio saíam com as letras empilhadas.
- Legenda vazia aparecendo na tela inicial.

## v0.2 — 2026-10-01
- Leitura de Huawei/H3C, HPE/Aruba (ArubaOS-Switch e CX) e Juniper.
- Botão ? Ajuda com a lista única de comandos de coleta e o botão Copiar comandos.
- FortiOS 7.4 ou mais novo (diagnose lldprx neighbor) não era lido (numa coleta: de 0 para 5 enlaces).
- Mesmo cabo com nome de porta diferente em cada lado virava 2 cabos.
- FortiAP classificado como roteador (agora é AP).

## v0.1 — 2026-09-26
- Primeira versão: lê CDP/LLDP (Cisco IOS/IOS-XE/NX-OS, FortiGate, FortiSwitch), junta os dois lados num enlace, desenha por camada ou por site, cabos em ângulo reto que não passam por cima dos equipamentos, cor pela velocidade, tabelas, busca, filtros, tema claro/escuro, exporta SVG/PNG/draw.io/CSV.
