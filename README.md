# NetTopology

**Mapeie sua rede a partir de coletas CDP e LLDP.** Confira as portas nas duas pontas de cada enlace, identifique o gateway ativo e gere o inventário por equipamento.

**[Baixar v3.0.115 para Windows x64 · ZIP portátil](https://github.com/Dorflex-DD/NetTopology/releases/download/v3.0.115/NetTopology_v3.0.115_executavel_sem-runtime.zip)** · [Verificar SHA-256](https://github.com/Dorflex-DD/NetTopology/releases/download/v3.0.115/SHA256.txt) · [Notas da versão](https://github.com/Dorflex-DD/NetTopology/releases/tag/v3.0.115)

[Baixar pelo GitLab](https://gitlab.com/fabioffg/NetTopology/-/releases/v3.0.115/downloads/NetTopology_v3.0.115_executavel_sem-runtime.zip) · [Coleta de demonstração](docs/pares.txt) · [Comandos por fabricante](comandos-coleta-por-fabricante.txt) · [Comandos reunidos](comandos-coleta.txt) · [Histórico de versões](CHANGELOG-PUBLICO.md)

## Novidades da v3.0.115

- Na redundância, o Antes e o Depois saem em folhas separadas, cada um na largura inteira e com os equipamentos no mesmo lugar.
- As portas ficam afastadas umas das outras, os membros do stack aparecem lado a lado e nenhum fio passa colado em outro nem atrás de etiqueta ou quadro. O cabo do acesso direto ao core contorna a distribuição.
- A folha é A3 sempre que o desenho cabe. Com muitas portas, ela passa para A2, A1 ou A0, e a letra continua do mesmo tamanho.
- Em Melhorias de Ligações, a porta Gigabit em cobre que já está em uso fica no lugar. Só o lado FastEthernet muda para uma porta Gigabit livre do próprio switch.
- Se a porta livre só aceita SFP, o documento pede um módulo SFP de cobre (RJ45) para essa porta. Antes da compra, confira no modelo do switch se ele aceita o módulo.
- O MCP informa esse módulo no campo modulo e recusa a troca da porta Gigabit em cobre por uma porta SFP do mesmo switch.

## Recursos da v3.0.114

- No desenho de redundância, o cabo entre dois equipamentos que ficam um abaixo do outro desce reto. A porta de cima e a de baixo ficam na mesma linha, inclusive quando um dos equipamentos tem mais cabos.
- O desenho de redundância pode destacar as portas de 100 Mb/s. O botão Mostrar 100 Mb liga e desliga o destaque e inclui a lista desses cabos.
- Em Melhorias de Ligações, o botão Gigabit passa a se chamar FastEthernet, porque mostra as ligações a 100 Mb/s que precisam de melhoria. O aviso que cobria o desenho foi retirado.

## Recursos da v3.0.113

- Na redundância, um core em stack vale como dois cores. Cada distribuição recebe um cabo em dois chassis diferentes do stack.
- O desenho de redundância mostra o Antes e o Depois, com as portas de cada cabo, os cabos novos e o que ainda falta.
- Em Melhorias, duas portas Gigabit a 100 Mb/s ficam nas mesmas portas, com o pedido de conferir o cabo. Só a ponta limitada a 100 Mb/s muda para uma porta Gigabit livre do próprio switch.
- As portas indicadas em um mesmo switch ficam próximas umas das outras, para facilitar a passagem dos cabos. Os cruzamentos entre cabos têm a lombada em todos os desenhos.
- O MCP traz instruções mais curtas para montar cada desenho. Ele recusa uma troca de porta inválida e explica o que corrigir.
- A aba Diagnóstico foi retirada.

## Como ler os desenhos de melhorias

### Quando trocar de porta para chegar a 1 Gb/s

Em **Melhorias de Ligações → FastEthernet**, o contorno de cada porta mostra o que a coleta permite concluir. Nos dois cabos do laboratório, as duas pontas registraram 100 Mb/s. Só um deles precisa mudar de porta.

| [Ligações de hoje](docs/gigabit-hoje.png) | [Conexões recomendadas](docs/gigabit-proposta.png) |
| --- | --- |
| [![Duas portas Gigabit em âmbar no primeiro cabo. No segundo, uma Gigabit verde e uma FastEthernet vermelha.](docs/gigabit-hoje.png)](docs/gigabit-hoje.png) | [![O cabo 1 mantém as portas. No cabo 2, a conexão do ACESSO-2 passa de Fa0/24 para Gi0/1.](docs/gigabit-proposta.png)](docs/gigabit-proposta.png) |

- **Cabo 1, duas portas em âmbar.** DIST-1 e ACESSO-1 já têm portas Gigabit. Mantenha as duas portas e confira o cabo, os erros de interface e a negociação.
- **Cabo 2, uma porta verde e outra vermelha.** Mantenha Gi1/0/2 em DIST-2. Em ACESSO-2, a Fa0/24 é limitada a 100 Mb/s. O relatório sugere Gi0/1, livre na coleta. Confirme a disponibilidade e a configuração antes da troca.

O estudo de Gigabit mantém os mesmos vizinhos. Se faltar uma porta compatível, o relatório mostra a capacidade necessária. Ao reabrir um estudo sem trocas, você pode consultar o painel de trunks.

### Stack e redundância

No desenho do laboratório, **LAB-CORE-01** é um core em stack com dois chassis. Cada chassi vale como um core e recebe um cabo de cada distribuição. Para isso, a coleta do core precisa ter o `show switch` ou o comando equivalente do fabricante. Em um par vPC, cada switch continua sendo um destino distinto.

[Ampliar o antes e o depois](docs/redundancia-em-x.png) · [Guia do MCP](AGENTS.md)

- **Cabos em paralelo.** Em um par vPC, confira o domínio na caixa de cada switch. Cada cabo do agregado aparece em uma linha, com as portas nas duas pontas e o nome do Port-Channel (Po) no centro.
- **Controle.** O keepalive dedicado aparece em marrom pontilhado. Ele fica fora do cálculo dos caminhos de dados.
- **Simulação de falha.** Em **Editar → Simular uma falha**, escolha um switch ou cabo. Confira quais acessos ainda chegam ao core. A seleção muda a prévia e o relatório exportado avalia todas as falhas individuais.

![NetTopology 3.0.115 com o antes e o depois da redundância e o core em stack do laboratório](docs/redundancia-em-x.png)

### Como ler o desenho em X

Cada switch de acesso do exemplo tem um cabo verde até uma distribuição. A proposta acrescenta um cabo azul tracejado até a outra distribuição. O mesmo princípio liga as distribuições aos dois cores. O cruzamento no centro do X não representa uma conexão.

1. Na **folha 1**, compare a rede atual com a proposta e confira os papéis e destinos dos switches. Uma pilha conta como um único destino, com exceção do core em stack, em que cada chassi vale como um core.
2. Na **folha 2**, siga o cabo azul de **LAB-ACC-02 · Gi0/2** até **LAB-DIST-02 · Gi1/0/4**. Antes de instalar, confirme se as duas portas estão disponíveis e se os módulos, as VLANs e a configuração são compatíveis.
3. Quando faltam informações para indicar as duas portas, a ligação pendente aparece em laranja e fica fora da simulação.

### Como exportar o estudo

- Em **FastEthernet**, quando falta capacidade, confira quantas portas são necessárias. Você pode escolher **Cascata** ou **Estrela** e definir quais dados aparecem nas caixas. A seleção inicial inclui nome, modelo e número de série.
- Exporte Melhorias em PDF, Excel, Word, CSV, JSON, HTML, PNG, SVG, TIFF, Visio ou draw.io. No Visio e no draw.io, cada página é uma imagem.

## MCP e linha de comando

**Um único NetTopology para a tela e para o MCP.** Abra `NetTopology.exe` normalmente para trabalhar no mapa. Um cliente MCP pode iniciar esse mesmo arquivo em segundo plano para consultar coletas e gerar mapas. A janela aparece quando você solicita a abertura de um projeto.

### Usar como ferramenta MCP

O guia de uso acompanha o ZIP e também está disponível no recurso `nettopology://guia/uso`. Se a sessão estava aberta antes da atualização, reconecte o servidor e atualize a lista de ferramentas.

- Para localizar candidatas a melhoria, use `listar_enlaces` com `somenteLentas` igual a `true`. Confira a taxa coletada e a capacidade de cada ponta. O campo `evidenciaVelocidade` indica se as duas leituras coincidem, se veio só uma, se divergem ou se faltam dados.
- Para gerar só o relatório desejado, use `gerar_mapa` com `somenteDocumento` igual a `true`. Em `documento.sugerir`, escolha `gigabit` para avaliar as portas ou `redundancia` para simular outro caminho. Faça um pedido por estudo.

1. Extraia o ZIP completo em uma pasta de confiança.
2. No cliente, crie um servidor local chamado `nettopology`, selecione o transporte `stdio` e indique o caminho completo de `NetTopology.exe`. Use `mcp` como único argumento.
3. Salve a [coleta de demonstração](docs/pares.txt) na Área de Trabalho. Peça ao agente para ler o arquivo e listar os equipamentos e as portas de cada enlace.

| Ferramenta | Resultado |
| --- | --- |
| `ler_coleta` | Equipamentos, IPs e totais de uma coleta ou projeto |
| `listar_enlaces` | Portas, velocidades, capacidades, protocolos e evidência de cada ligação |
| `listar_portas` | Portas por chassi, livres, em uso e desativadas |
| `gerar_mapa` | PDF, PNG, SVG, HTML, projeto editável, resumo e documento de recomendação |
| `abrir_projeto` | Projeto aberto na janela do NetTopology |

O cliente troca mensagens com o programa pela entrada e pela saída padrão. O MCP começa com acesso à Área de Trabalho e permite configurar as pastas de leitura e gravação. Consulte o [guia para agentes](AGENTS.md) incluído no ZIP. O projeto gerado contém o texto das coletas. Verifique quais dados podem ser enviados ao cliente MCP.

### Gerar o mapa pela linha de comando

Na pasta do aplicativo, execute no PowerShell o exemplo abaixo. O arquivo `pares.txt` deve estar na Área de Trabalho e a pasta `Mapa-lab` precisa ser nova.

```powershell
$desktop = [Environment]::GetFolderPath('DesktopDirectory')
.\NetTopology.exe draw "$desktop\pares.txt" --output "$desktop\Mapa-lab"
```

Em **Abrir coletas**, use **Comandos CLI** para escolher o fabricante e copiar os comandos. Feche a janela com **Esc** para voltar às localidades, aos arquivos e às salas que você já preencheu.

Os menus abrem abaixo da barra, com fundo sólido. Você também pode abrir **Configurações** pelo menu **Arquivo**, acima de **Sair**.

Ao fechar o aplicativo ou abrir outro mapa, escolha **Salvar**, **Não salvar** ou **Cancelar** se houver alterações pendentes. Se você cancelar a escolha do arquivo ou a gravação falhar, o projeto continua aberto com as edições.

Em **Mapa → Organização → Por sala**, os equipamentos ficam agrupados por ambiente. Em **Formato dos cabos**, a opção **Cores por equipamento** ajuda a seguir as conexões. Desmarque a opção para ver as cores por tipo de conexão.

Use **Salvar** ou **Ctrl+S** para atualizar o arquivo aberto. Para gravar uma cópia, escolha **Arquivo → Salvar como** ou **Ctrl+Shift+S**.

Para imprimir apenas os equipamentos e cabos de cada sala, use **Exportar → Uma página por sala → PDF**. Cada sala ocupa uma folha A4 horizontal. Para ver as ligações entre salas, escolha **Mapa geral**.

A coleta por SSH usa o modelo e a versão do FortiOS para omitir consultas SSL VPN incompatíveis. Para copiar a lista adaptada, abra o log com o retorno de `get system status`, selecione o equipamento e escolha **Comandos CLI → FortiGate**. Se o perfil for desconhecido ou a seleção misturar níveis de suporte, a lista permanece genérica.

Em **Roteamento**, a saída de `get router info routing-table connected` mostra os prefixos conectados por interface e VRF. A conferência da coleta preserva os espaços dos filtros `grep` das fases 1 e 2 do IPsec.

No mapa físico e em **vPC → Cabos**, as lombadas indicam onde duas linhas se cruzam sem conexão. No vPC, clique no arco para selecionar o cabo de cima ou no centro para selecionar o de baixo.

Em **VPN & WAN**, filtre por **RA**, **IPsec** ou **Roteamento**. O acesso remoto separa o pool configurado, os IPs atribuídos às sessões identificadas e as redes do split. Para o FortiGate, consulte os [comandos de coleta](docs/Coleta-FortiGate.txt) e colete com sessões ativas. A tabela de rotas reconhece também as redes conectadas de IOS e NX-OS.

## Roteamento e inventário

Em **Roteamento → Mapa**, o tracejado representa uma relação lógica. Quando os dois equipamentos observam as mesmas adjacências, compare os IPs nas linhas correspondentes dos balões L3. Clique em uma linha para abrir a ficha daquela ponta. A tabela e a planilha preservam cada observação.

Para EIGRP, colete `show ip eigrp neighbors`, as interfaces com endereço IP e `show ip route` em cada equipamento compatível. A coluna **Na tabela** distingue zero rotas confirmado pelo resumo do AS de uma coleta sem detalhe por vizinho. Em **Inventário**, a ficha de um equipamento com HSRP, VRRP ou GLBP inclui a seção **Gateways**.

Abra **vPC → Cabos** para seguir uma ligação de porta a porta. Clique no cabo para ver a ficha e no centro de um domínio para conferir as portas do peer-link e do keepalive. A ficha indica quando a identificação do keepalive vem das descrições das portas. Use **Portas físicas** para comparar listas e **Resumo** para ver os pares. Em **VPN & WAN**, clique na ligação para abrir os detalhes do túnel ou serviço. Em **Roteamento**, alterne entre **Tabela** e **Mapa** para consultar as sessões e as rotas. No mapa geral, clique em um cabo para destacá-lo ou dê dois cliques para comparar as pontas. Nas tabelas de rede, clique no nome destacado ou use **Ver ficha**.

Em **Exportar**, escolha **Documentação da rede** para gerar HTML pesquisável, PDF ou Word do projeto completo. Use **Ctrl+Shift+F** para procurar nos logs e **Tab** para completar palavras. Confira os [objetos e comandos por plataforma](docs/Objetos-por-plataforma.md).

## Faixa de comandos

- Em **VPN & WAN**, escolha o mapa ou o inventário VPN.

- Em **Início**, use **Abrir** para importar a coleta. Para consultar os comandos de cada fabricante, escolha **Comandos CLI**.
- No menu **Rede**, acesse **Equipamentos**, **Enlaces** e **Interfaces**, selecione uma linha e clique em **Copiar linha** para colá-la em uma planilha. Em Equipamentos, **Marcar visíveis** seleciona o resultado da busca. **Limpar filtros** mantém os equipamentos marcados.
- Use **Recolher** para ampliar a área do desenho ou da tabela. Clique em **Expandir** ou na aba ativa para recuperar os botões. **Ctrl+K** abre a busca de comandos.
- Em **VPN & WAN**, marque **Sessão** e **Redes** para escolher o que aparece no desenho de roteamento e na exportação. Quando a página for mais alta que a janela, use **Ajustar** para vê-la inteira e **Ampliar** para retornar.

**Explicar** abre o resumo local. A consulta externa fica desligada por padrão. Para usar uma conta própria, marque **Usar minha API para analisar o resumo** e preencha o endereço HTTPS completo fornecido pelo serviço (terminado em `/chat/completions`), o identificador do modelo e a chave pessoal. O serviço precisa aceitar o formato Chat Completions com autenticação Bearer.

Verifique o servidor e leia a prévia antes de clicar em **Enviar resumo**. O servidor escolhido recebe a chave no cabeçalho e o resumo com as orientações de análise. A consulta pode gerar cobrança na sua conta. O aplicativo limpa a chave ao enviar, trocar o endereço, desmarcar a opção ou fechar a janela. Os dados de acesso não são gravados no projeto.

## VPN & WAN

Abra a [coleta fictícia](docs/vpn-wan.txt) e entre em **VPN & WAN**. O desenho mostra gateways, IPs internos do túnel, vizinho BGP, AS e estados disponíveis. Para consultar o IP de gerência e o hardware, use o inventário de equipamentos.

Para reproduzir o desenho abaixo, abra a [coleta de demonstração do Inventário VPN](docs/inventario-vpn.txt). Em **VPN & WAN**, abra **Filtros**, escolha **IPsec** e selecione **Por equipamento** em **Organização**. No primeiro desenho, o firewall FG-01 tem dois túneis ativos e um de backup inativo. Compare **Origem** e **Destino** nas duas pontas de cada conexão.

[Exemplo de versão anterior · Exemplo fictício de três túneis do FG-01 com portas, IPs de origem e destino, BGP e AS](docs/vpn-ipsec-pontas.png)

### Mapa e navegação

Na aba **Mapa**, marque o que deve aparecer no desenho. No grupo **Desenho**, desmarque **Minimapa** para ocultá-lo. Há 12 controles para equipamentos, enlaces e elementos como salas, legenda e minimapa. Use **Só o essencial** para simplificar a leitura ou **Mostrar tudo** para revisar os detalhes.

**Opções** abre os ajustes avançados à direita. Em janelas estreitas, **Mais** reúne as abas que ficaram sem espaço.

![Mapa com as opções de exibição na faixa superior](docs/mapa-topo.png)

### Pares IPsec

Abra a [coleta de demonstração](docs/inventario-vpn.txt) e clique em **VPN & WAN → Mais → Pares IPsec**. O seletor começa pelo equipamento com mais túneis IPsec ativos. Escolha outro HUB para mudar o ponto de vista.

Leia uma linha por vez. À esquerda ficam o equipamento, a interface e o IP da filial. No topo de cada coluna ficam a WAN e o IP do HUB. O cruzamento mostra o nome do túnel e o estado observado na coleta.

[Exemplo de versão anterior · Exemplo de pares com duas WANs no HUB e três conexões](docs/pares-ipsec.png)

Um traço indica que a coleta não confirmou aquele par. Se houver dúvida sobre a WAN, a conexão aparece em uma página separada. Use as setas para ver as próximas páginas. Na faixa de comandos, escolha **Esta página** ou **Todas as páginas** para exportar o resultado filtrado. Em Excel, a coluna **Observado em** indica qual equipamento forneceu o nome e o estado do túnel.

### Inventário VPN

Abra o [exemplo com 15 tipos de registro](docs/inventario-vpn.txt) e selecione **Inventário VPN** na barra superior. A tabela abre em **Tudo junto**, com VPNs, acessos remotos, HA, SD-WAN, vizinhos de roteamento e rotas. O total conta registros de todos esses tipos. Em **Filtros → Tipo**, escolha **IPsec** para contar só os túneis IPsec. O botão à direita de **Estado** amplia a tabela. Clique nele de novo ou dê dois cliques em uma linha para voltar à ficha.

[Exemplo de versão anterior · Inventário VPN com lista de conexões, as duas pontas de Lisboa-A e redes por origem](docs/inventario-vpn.png)

O exemplo tem **27 registros**. São seis túneis IPsec, três serviços de acesso remoto, IKE, ADVPN, DMVPN, HA, SD-WAN e seu membro, cinco sessões ou vizinhos de roteamento e sete registros de rotas. Escolha **Por tipo** para conferir cada grupo.

Selecione **Lisboa-A** para comparar os dois peers, os IPs internos do túnel, os vizinhos e os AS. As redes locais e remotas da VPN vêm dos seletores IPsec. Um seletor que cobre qualquer IPv4 não identifica os prefixos em uso. A ficha distingue anúncios e recebimentos BGP de rotas instaladas, aprendidas e estáticas. **Porto** mostra o caso sem BGP. Para consultar as sessões BGP, filtre por **BGP**. Para ver as rotas desse protocolo na tabela, escolha **Rota · BGP**.

Escolha **Só esta ficha** para exportar a conexão selecionada ou **Todos os filtrados** para incluir o resultado da busca. O PDF apresenta uma ficha por registro, com continuação quando necessário. Uma VPN coletada nas duas pontas pode gerar dois registros, um por firewall.

**Como ler a planilha**

- Em **Inventário VPN**, as duas primeiras colunas ficam fixas. O azul identifica a origem e o verde identifica o destino. Compare os nomes, depois os IPs e as portas de cada ponta.
- Em **Redes**, cada prefixo mantém a origem, o destino e a categoria da rede. Com vários firewalls na seleção, há também uma aba para cada equipamento.
- Para reunir o mapa físico e as conexões VPN na mesma pasta de trabalho, escolha o formato Excel na **Central de Exportação** do mapa.

No mapa **VPN & WAN**, a visão geral começa pelo equipamento com mais túneis IPsec ativos. Ao receber coletas das duas pontas, o app cruza os endereços para identificar o parceiro e sua interface. Quando há mais de uma WAN possível para a sessão, confira **WANs observadas na origem**. O traço indica um dado ausente ou sem confirmação.

- **UP, DOWN, Parcial e Divergente** refletem a coleta. Sem estado indica ausência de evidência suficiente. Zero usuários conectados não indica indisponibilidade.
- [Como coletar](docs/Comandos-VPN-WAN.txt) lista os comandos por plataforma. A cobertura varia conforme a saída e versão. FortiGate inclui seletores, HA, SSL VPN e SD-WAN. Palo Alto inclui VPN, HA e GlobalProtect. Para redes locais e remotas, importe [show vpn flow seguido de show vpn flow tunnel-id por ID](https://knowledgebase.paloaltonetworks.com/articles/en_US/Knowledge/CLI-Commands-to-Status-44-Clea-55917). No Cisco, a consulta [show crypto ipsec sa](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-troubleshooting-commands.pdf#page=86) permite distinguir as redes por peer. Há leitura parcial para Cisco, Juniper, Huawei, Comware e MikroTik. Para Check Point Gaia, selecione o perfil Clish para roteamento. A consulta de VPN do Check Point e as saídas do Sophos são manuais. Preserve o nome do equipamento antes de cada comando e separe equipamentos com linhas como `===== 192.0.2.11 =====`.
- Para identificar um parceiro, inclua uma linha por túnel no TXT da coleta. Use o nome completo, incluindo o contexto se houver. Após a função, os campos são opcionais. Mantenha os separadores dos campos vazios.

```text
VPN;Firewall;Túnel;Parceiro;Função;Local remoto;Local de origem;Sala;Peer público;Vizinho BGP;IP interno local;IP interno remoto;Interface do túnel
VPN;FW-01;VPN-A;Parceiro A;Primário;Lisboa;Matriz;Sala TI;203.0.113.1;10.0.0.2
```

**Peer local** e **Peer remoto** são os endereços dos gateways IPsec. A linha **Túnel** mostra os endereços internos das interfaces. **BGP local** e **BGP remoto** identificam a sessão de roteamento. O endereço de gerência, o Router ID e o IP do túnel não substituem o endereço BGP ausente. No FortiGate e Cisco IOS, inclua a consulta de detalhes por vizinho com a linha `Local host`.

**Redes do túnel** são os seletores local e remoto. Para copiar o bloco genérico, selecione **Início → Comandos CLI → FortiGate**. As três consultas complementares abaixo são manuais. Substitua `<IP>` pelo endereço de cada vizinho listado em `get router info bgp summary` no equipamento correspondente. Consulte [a referência Fortinet](https://community.fortinet.com/fortigate-3/technical-tip-how-to-check-bgp-advertised-and-received-routes-on-a-fortigate-98156). No Cisco IOS, use o prefixo `show ip bgp neighbors` no lugar de `get router info bgp neighbors`.

```text
get router info bgp neighbors <IP>
get router info bgp neighbors <IP> advertised-routes
get router info bgp neighbors <IP> received-routes
```

Recebidas podem sofrer filtros. Anunciadas não comprovam aceitação pelo parceiro. O app não distribui a tabela geral pelos túneis. Um vizinho vinculado a mais de um túnel no mesmo contexto fica sem atribuição. Os três campos finais permitem complementar a coleta. O endereço interno da outra ponta só aparece se informado ou identificado pela coleta. O IP do vizinho BGP pode ser diferente. Confira as redes no Inventário VPN. Visio e draw.io recebem uma imagem por página. Remova segredos antes de importar, pois o projeto preserva os textos originais.

### Roteamento

Abra a [coleta fictícia com duas sessões BGP](docs/bgp-id.txt) em **VPN & WAN**. O app mostra o roteamento diretamente quando há somente dados de roteamento. Em coletas mistas, selecione **Roteamento** em **Organização** ou **Tudo junto** para incluir os túneis.

[Exemplo de versão anterior · Duas sessões BGP com IP, AS e Router ID. A primeira está ativa e mostra 12 redes enviadas e 12 recebidas.](docs/roteamento-bgp.png)

Neste exemplo, o FG-01 enviou 12 redes e recebeu 12 do primeiro vizinho. A tabela local confirma duas redes com esse próximo salto. Para conferir quais são, abra **Ver ficha** e depois **Ver tabela local**. Na segunda sessão, o estado é **DOWN** e a coleta não trouxe as listas de redes.

Experimente também os exemplos de [roteamento IPv4](docs/roteamento.txt) e de [parceiros BGP](docs/parceiros-bgp.txt).

**Como ler uma sessão BGP**

1. Confira a origem à esquerda e o vizinho à direita. Cada ponta reúne o IP da sessão, o AS e o Router ID, quando disponíveis. O centro mostra o estado observado na coleta.
2. Leia **Enviadas** da origem para o vizinho e **Recebidas** do vizinho para a origem. Se a coleta só trouxer a quantidade do resumo BGP, o desenho indica que a lista de redes falta. Uma lista ausente é diferente de uma consulta com zero redes.
3. Use **Ver ficha** para consultar todas as redes e exportar **Só esta ficha**. Quando houver vários vizinhos, escolha o par de IPs ou equipamentos e confira a VRF. **Ver tabela local** mostra as rotas encontradas na origem com aquele próximo salto. Um prefixo recebido pode ser filtrado antes de entrar nessa tabela.
4. Use **Voltar ao desenho** para retomar a página e os filtros. Em **Mais**, você pode copiar os dados da página, localizar uma origem no mapa e consultar os comandos de coleta.

O desenho mostra até 30 redes por sentido. Quando há mais redes, a última posição indica quantas ficaram para consulta no inventário. A cópia inclui a lista completa. O estado BGP independe do túnel. A associação de rotas exige evidência única por equipamento, contexto e próximo salto. O inventário mantém rotas estáticas e seletores separados dos anúncios.

- FortiGate inclui o resumo BGP, zonas de interfaces, membros de SD-WAN e caminhos selecionados de ADVPN quando presentes. A seleção de um caminho por si só não comprova disponibilidade.
- Cisco IOS e IOS-XE incluem DMVPN e, em plataformas compatíveis, pares OMP do Catalyst SD-WAN. O app aproveita as adjacências OSPF e EIGRP identificadas na camada 3.
- Tabelas IPv4 completas são opcionais e manuais pelo volume potencial de dados. Para as linhas reconhecidas de IOS, FortiGate, PAN-OS e Junos, o app agrupa prefixos por protocolo, VRF, próximo salto e interface. A presença na tabela não indica anúncio a um parceiro.

### Vizinhos de roteamento

Abra a [coleta de laboratório](docs/vizinhos-wan.txt) em VPN & WAN → Roteamento. O exemplo reúne uma matriz FortiGate e quatro vizinhos, com observações de cada ponta. As páginas mantêm a origem inteira quando ela cabe no limite de seis registros.

| Plataforma | Vizinhos ou sessões reconhecidos em formatos IPv4 específicos |
|---|---|
| FortiGate | BGP, OSPF, caminhos de ADVPN e membros de SD-WAN |
| Cisco IOS e IOS-XE | BGP, OSPF, EIGRP, DMVPN e OMP conforme o equipamento |
| Cisco ASA e CLI compatível | BGP e OSPF |
| Palo Alto PAN-OS | BGP por virtual router e vizinhos OSPF |
| Juniper Junos e SRX | BGP em resumo e detalhe, OSPF |
| Check Point Gaia | BGP por Clish. OSPF depende do formato da tabela |
| Huawei e Comware | Tabela de peers BGP compatível |
| MikroTik RouterOS | Sessões BGP IPv4 |
| Sophos | Importação manual de resumos BGP e OSPF em formato compatível com IOS |

Um resumo de vizinhos não fornece a lista dos anúncios. A importação dos prefixos por vizinho aceita as consultas indicadas de FortiGate e Cisco IOS. A correlação de um peer com o nome de um equipamento depende de um endereço único. A indicação de duas pontas BGP requer pares recíprocos e AS compatíveis. O mapa físico continua a usar as evidências próprias de CDP e LLDP.

## Portas e leitura da coleta

Clique na linha para destacá-la. Em **Todas as portas**, verde indica conexão ativa, azul indica porta livre, vermelho indica porta desativada e âmbar indica alerta. Em **Equipamentos**, use as caixas de seleção para escolher o que exportar.

Na importação, preserve o banner de cada aparelho. O app reconhece campos como `Site: London` e `Room: IDF 2`. A sala tem preferência sobre o site. A lista de salas importada continua prevalecendo sobre a coleta.

Os 19 perfis de coleta ganharam consultas complementares conforme a plataforma. Confira a disponibilidade no modelo e na versão do sistema antes de coletar.

## Equipamentos e enlaces

Em **Equipamentos**, marque as linhas desejadas ou use **Marcar visíveis**. A seleção continua ativa ao trocar de filtro. Sem marcações, a exportação usa as linhas visíveis.

- **Lista única** reúne as linhas em uma tabela. CSV e JSON sempre usam esse formato.
- **Excel e PDF · Por equipamento** gera uma aba ou uma página para cada equipamento escolhido.

Em **Enlaces**, clique na linha para destacá-la. A tabela segue a hierarquia da rede e ordena as interfaces de cada equipamento. Quando só uma ponta foi coletada, ela aparece à esquerda. As colunas **MAC A** e **MAC B** ficam vazias quando a coleta não identifica o endereço da interface.

O botão no canto superior direito do mapa abre o **Inspetor de Rede**. Selecionar um equipamento mantém o painel como você deixou.

## Cabeçalho e rodapé

O rodapé mostra o nome preenchido, inclusive o padrão. Apague o texto para ocultá-lo. No primeiro preenchimento, confira o autor sugerido e a versão inicial **1.0**. O botão **Usar nome do usuário** preenche o autor com o nome de exibição do Windows ou, quando indisponível, o login da conta. A legenda começa ligada em novos mapas. Projetos salvos mantêm a escolha de exibição.

Em **Abrir coletas**, confira os nomes sob cada localidade. Use **Adicionar arquivos** para manter os anteriores. O × de cada arquivo retira apenas aquele item da seleção.

Em **Mapa → Exibir**, ligue ou desligue **Mostrar minimapa**. Para ver o que para se um switch ou cabo falhar, use **Melhorias de Ligações → Redundância**.

Em **Cabeçalho**, revise as sugestões da coleta e do projeto antes de aplicar. O nome personalizado aparece no rodapé em todos os estilos. Em **Rodapé do mapa → Tabelas de documentação**, escolha os quadros adicionais.

Arraste com **Ctrl** para alinhar centros e bordas pelas guias temporárias. Use **Ctrl + Alt** para mover livremente. As guias desaparecem ao soltar e ficam fora da exportação.

Para ocultar as contagens, abra **Mapa → Cabeçalho**, desmarque **Mostrar totais no barramento** e clique em **Aplicar no mapa**. Em **Rodapé do mapa**, escolha a legenda, a identificação e os demais quadros.

Dê dois cliques no nome do resumo para renomeá-lo ou na legenda para mudar nomes e cores dos cabos. No cabeçalho, na identificação e nos quadros do rodapé, o duplo clique abre a seção correspondente. Use **Ctrl + arrastar** para mover o cabeçalho ou a legenda. As contagens são calculadas pelo aplicativo.

Em **Mapa → Cabeçalho**, preencha o título e os dados de identificação. A prévia mostra as medidas em pixels antes de aplicar.

- Em **Aparência e posição**, escolha o tamanho do título, o das informações e o alinhamento. Nas novas coletas, a escala acompanha o mapa. Para ajustar à mão, desmarque **Ajustar ao tamanho do mapa** ou arraste a alça do cabeçalho.
- Em **Rodapé do mapa**, marque os quadros desejados. Para conferir as conexões, selecione **Enlaces e portas** e mantenha os nomes das portas visíveis no mapa.
- O quadro de pontos únicos de falha lista os equipamentos visíveis que a análise da rede completa identificou como críticos.

## Primeiro mapa

1. Confira se o **.NET Runtime 11 x64** está instalado. Extraia o ZIP inteiro em uma pasta nova e execute `NetTopology.exe`.
2. Salve a [coleta de demonstração em TXT](https://raw.githubusercontent.com/Dorflex-DD/NetTopology/main/docs/pares.txt). Clique em **Abrir**, depois em **Selecionar arquivos**. Escolha o TXT e clique em **Montar topologia**.
3. Em **Mapa**, selecione **Engenharia**, **Automático** e **L1 + L2 + L3**. O exemplo usa quatro switches fictícios e funciona sem acessar equipamentos de rede.

[Ver o mapa dos dois pares de switches da demonstração](docs/pares.png)

Clique no mapa para ampliar. Neste exemplo, as linhas contínuas representam os enlaces físicos. As tracejadas ligam cada par ao seu IP virtual. A tabela mostra o papel e a prioridade de cada switch no momento da coleta.

| Grupo | IP virtual | Principal | Reserva |
| --- | --- | --- | --- |
| HSRP 10 · VLAN 10 | `192.0.2.254` | SW-HSRP-1 · 110 | SW-HSRP-2 · 100 |
| VRRP 20 · VLAN 20 | `198.51.100.254` | SW-VRRP-1 · 110 | SW-VRRP-2 · 100 |

## Camadas e identificação do mapa

Em **Mapa → Camadas da rede**, escolha a vista e abra **Detalhes das camadas**.

| Vista | Informações exibidas, conforme a coleta |
| --- | --- |
| **L1 + L2** | Cabos, portas, VLANs, trunks, STP e EtherChannel. |
| **L3** | Endereços IP, sub-redes, gateways e vizinhos de roteamento. |
| **L1 + L2 + L3** | A rede física com as informações lógicas na mesma vista. |

[Exemplo de versão anterior · Seleção das três camadas em uma rede de demonstração com HSRP e VRRP](docs/camadas.png)

Em **Mapa → Cabeçalho**, altere **Nome no rodapé do mapa e nos PDFs** e clique em **Aplicar no mapa**. Se apagar o nome, as contagens permanecem. Use **Restaurar padrão** para voltar a exibir NetTopology. Salve o projeto com **Ctrl+S** para manter a escolha.

## Mapa de Engenharia com barramentos

1. Abra as coletas e entre em **Mapa**. Escolha **Engenharia** em **Estilo do mapa**.
2. Em **Organização**, selecione **Barramentos**. A barra reúne as portas de um mesmo equipamento. Leia o nome na extremidade da barra e siga o cabo até a porta do vizinho.
3. Para identificar o circuito, clique com o botão direito no roteador WAN e escolha **Anotação…**. Uma linha como `WAN: Operadora A | LAB-A-01 | 200 Mbps` identifica a operadora, o circuito e a velocidade.

[Exemplo de versão anterior · Mapa fictício com duas operadoras, CORE-01, firewalls e switches de acesso](docs/barramentos.png)

No exemplo, siga o cabo de **Gi1/1/1** na barra de acesso do **CORE-01** até **Gi1/0/25** no **SW-05**. As 16 ligações têm as duas portas identificadas. Em uma coleta real, o mapa exibe as portas que os equipamentos informaram.

## Abrir coletas ou continuar um projeto

| O que você quer fazer | Como fazer |
| --- | --- |
| Começar um mapa limpo | Em **Abrir**, clique em **Selecionar arquivos**, escolha os TXT e clique em **Montar topologia**. O app usa os dados das coletas sem reaplicar salas coladas ou ajustes anteriores. |
| Reabrir dois arquivos juntos | Em **Início**, clique em **Abrir as 2 coletas**. Para abrir só uma delas, clique no nome do arquivo. |
| Preservar salas e posições | Pressione **Ctrl+S** e salve o projeto. Na próxima vez, use **Abrir → Selecionar arquivos** e escolha apenas o arquivo `.topologia`. |
| Atualizar o aplicativo | Salve o projeto e acesse **Configurações → Atualizações e Retorno → Procurar atualizações agora**. Se preferir, extraia a versão nova em outra pasta e abra o projeto salvo. |

## Uma ou várias localidades

1. Clique em **Abrir** ou pressione **Ctrl+O**. Em **Localidade 1**, clique em **Selecionar arquivos** e escolha as coletas. Para uma única unidade, pode deixar o nome em branco.
2. Para juntar outras unidades, clique em **+ Adicionar localidade** e selecione os arquivos de cada uma. Um mesmo equipamento coletado em dois grupos precisa ser conferido antes de montar a rede.
3. Em **Hosts e salas**, carregue um TXT ou Excel ou cole uma lista única com os nomes dos equipamentos de todas as unidades. Para revisar o texto colado, use **Conferir lista**. Clique em **Montar topologia**.
4. Na barra do mapa, escolha **Geral** para comparar as unidades ou selecione uma delas para ver as salas. Em **Entre localidades**, escolha **Somente as pontas** ou inclua os vizinhos de cada lado. O filtro usa os enlaces identificados nas coletas e exclui ligações estimadas.

Use **Ctrl+S** para guardar as unidades e salas em um projeto `.topologia`. Reabrir apenas os TXT começa uma nova sessão.

## Mapas por equipamento

### Um mapa da localidade e uma página por equipamento

1. Abra **Mapa → Exportar** e escolha **Localidade + uma página por equipamento**. Na janela compacta, a opção aparece como **Localidade + 1 por equipamento**.
2. Escolha uma ou todas as unidades. Em **Selecionar equipamentos**, marque as origens que devem ter uma página própria.
3. Ajuste os saltos e as camadas. Marque **Incluir vizinhos de outras localidades** se quiser acompanhar os enlaces que saem da unidade.
4. Confira a prévia. Uma unidade com três origens gera quatro páginas. Duas unidades com três origens cada geram oito, com o mapa de cada unidade antes de suas três origens.

[![Central de Exportação com duas unidades e seis equipamentos de demonstração](docs/exportar-localidade.png)](docs/exportar-localidade.png)

Para gerar só as fichas, abra **Inventário**, filtre a localidade e escolha **Página por equipamento** no PDF ou **Aba por equipamento** no Excel. **F6** alterna entre a busca e o formato de saída. Com equipamentos marcados, a seleção tem prioridade sobre a pesquisa. Para exportar apenas o resultado da busca, limpe as marcações e confira o total no rodapé.

### Vizinhos de uma origem

Clique em **Vizinhos** na barra inferior. Escolha um switch na lista ou use a busca por nome ou IP. O mapa exibe a origem e seus vizinhos diretos. Selecione **2 saltos** para incluir os vizinhos dos vizinhos. Para escolher uma origem de outra categoria, marque **Todos os tipos**. O percurso continua por switches, roteadores e firewalls.

[![Lista de switches de demonstração com nomes e endereços IP](docs/vizinhos.png)](docs/vizinhos.png)

Clique no nome da origem para trocar de equipamento. Use **Voltar ao mapa geral** para encerrar a consulta.

Em **Exportar**, escolha **Somente o desenho atual**, **Mapa geral**, **Uma página por localidade**, **Uma página por equipamento**, **Geral + uma página por equipamento** ou **Localidade + uma página por equipamento**. Confira a prévia com as setas antes de salvar.

| Formato | Resultado |
| --- | --- |
| Excel | Uma aba por vista, com mapa e tabela de portas de origem e destino. |
| PDF ou TIFF | Uma página por vista. Use TIFF para reunir várias imagens em um arquivo. |
| Visio ou draw.io | Uma página por vista. Em lotes, L1 + L2 usa formas editáveis. L3 e L1 + L2 + L3 usam imagens para preservar o desenho. |
| PNG ou SVG | Um arquivo por vista. |

**Exemplo com duas origens.** Ao combinar o mapa geral com SW-02 e SW-03 em um arquivo, o Excel cria três abas e o Visio cria três páginas. A primeira mostra o mapa geral e as demais mostram os vizinhos de cada switch. Para agrupar os desenhos por unidade, escolha a saída por localidade.

## Escolha os comandos de coleta

- **[19 perfis separados](comandos-coleta-por-fabricante.txt)** · Selecione o sistema do equipamento. Para o Dell N1524, use **Dell OS6**. Para o CloudEngine S6730-H48X6C-V2 com YunShan OS V600, use **Huawei**.
- **[Catálogo geral](comandos-coleta.txt)** · Localize o fabricante por `##` e o modelo ou sistema por `#`. Copie apenas os comandos compatíveis com o equipamento, sem os títulos.

Guarde o log da sessão com o nome do equipamento e o comando antes de cada resposta. Um exemplo de linha é `<LAB-CORE>display version`. Abra os logs dos dois lados do enlace para conferir as portas. Os campos disponíveis dependem do modelo e das saídas coletadas.

## Da coleta ao relatório

| Objetivo | Onde começar |
| --- | --- |
| Organizar por prédio ou sala | Em **Mapa**, carregue um TXT ou Excel ou cole o texto das localidades. Em seguida, escolha **Localidades**. |
| Conferir as conexões | Em **Enlaces**, consulte origem, destino e portas. No mapa, abra **Detalhes das camadas** para escolher o que exibir. |
| Revisar a redundância | Em **L1 + L2 + L3**, confira o grupo, a VLAN, o IP virtual e a prioridade. Simule a perda de um switch ou cabo em **Melhorias de Ligações → Redundância**. |
| Entregar o inventário | Em **Inventário**, selecione os equipamentos, os tipos e os saltos de vizinhança. Exporte em Excel ou PDF. |
| Compartilhar o desenho | Exporte o mapa em PDF, PNG ou SVG. Para editar em outra ferramenta, use Visio ou draw.io. |

## Inventário e portas

1. Marque os equipamentos na tabela. **Mostrar também os sem inventário** acrescenta à lista os dispositivos identificados pelos vizinhos. Eles podem ter dados incompletos.
2. Em **Equipamentos**, confira se está selecionado **Só os marcados**. Em **Conexões na ficha**, escolha **Sem conexões**, **Vizinhos diretos (1 salto)** ou mais saltos. Para ver os cabos do switch selecionado, basta escolher um salto e manter o filtro acima da tabela desmarcado.
3. Escolha **PDF** ou **Excel** para acompanhar mais de um salto. **CSV** e **JSON** aceitam até um salto.
4. Em **Organização**, escolha como dividir a entrega. Em **Mais opções**, ajuste localidades, tipos, portas, hardware, IP de gerência, capa e análise. Confira o resumo e clique em **Exportar**.

Em **Interfaces → Todas as portas**, aplique o filtro desejado e clique em **PDF**. Cada equipamento ocupa uma página com as portas que passaram pelo filtro.

Para conferir uma pilha, abra o equipamento e selecione **Painel físico**. Alterne entre **Membro / Slot 1** e **Membro / Slot 2** para ver as portas e a legenda de cada membro.

### Inventário por localidade e sala

| Saída | O que você recebe |
| --- | --- |
| Arquivo único | Um inventário da seleção inteira. Em CSV, vários equipamentos geram também um resumo separado. |
| Por localidade | Um arquivo para cada unidade selecionada. |
| Por sala | Cada sala em seu próprio arquivo, com o nome da unidade. Dois CPDs de unidades diferentes ficam separados. |
| Geral + por localidade | O consolidado e um arquivo por unidade na mesma pasta. |
| Excel · abas por localidade | Uma pasta de trabalho com resumo, abas das unidades e fichas dos equipamentos. |

A ficha em PDF identifica a localidade e a sala. Para incluir o desenho e as portas, escolha a quantidade de saltos em **Conexões na ficha**. No relatório Word ou PDF, a página do mapa indica as localidades exibidas.

## Organizar equipamentos por sala

Em **Mapa → Localidades dos equipamentos**, escolha **Colar texto** ou **TXT ou Excel**. Depois selecione **Localidades** em **Organização**.

Use uma linha por equipamento. A localidade informada tem prioridade sobre a inferida pela coleta.

```text
SW-HSRP-1 (192.0.2.1) Prédio Central
SW-HSRP-2  Prédio Central
SW-VRRP-1  Sala Técnica
SW-VRRP-2  Sala Técnica
```

Para ajustar o tamanho de uma sala, clique nela, segure **Ctrl** e arraste uma das oito alças. Para desfazer, use **Ctrl+Z**.

## Acesso e uso

**Uso gratuito, somente com autorização por escrito do autor.** Empresas precisam de autorização própria.

Consulte os [Termos de Uso do NetTopology](TERMOS-DE-USO.txt). Para solicitar autorização, escreva para [fabio.s91@icloud.com](mailto:fabio.s91@icloud.com?subject=NetTopology) com o assunto **NetTopology**. O pacote inclui as licenças dos componentes de terceiros.

## Autor

**Fabio Fernando Giacomelli** © 2024-2026 — [LinkedIn](https://www.linkedin.com/in/fabio-g-23a590168/)
