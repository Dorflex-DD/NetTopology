# NetTopology

**Mapeie sua rede a partir de coletas CDP e LLDP.** Confira as portas nas duas pontas de cada enlace, identifique o gateway ativo e gere o inventário por equipamento.

**[Baixar v3.0.57 para Windows x64 · ZIP portátil de 47,8 MB](https://github.com/Dorflex-DD/NetTopology/releases/download/v3.0.57/NetTopology_v3.0.57_executavel_sem-runtime.zip)** · [Verificar SHA-256](https://github.com/Dorflex-DD/NetTopology/releases/download/v3.0.57/SHA256.txt) · [Notas da versão](https://github.com/Dorflex-DD/NetTopology/releases/tag/v3.0.57)

[Coleta de demonstração](docs/pares.txt) · [Comandos por fabricante](comandos-coleta-por-fabricante.txt) · [Comandos reunidos](comandos-coleta.txt) · [Histórico de versões](CHANGELOG-PUBLICO.md)

> **Na v3.0.57** · [Confira as portas, o diagnóstico e as salas](#portas-e-diagnóstico).

## Portas e diagnóstico

Clique na linha para destacá-la. Em **Todas as portas**, verde indica conexão ativa, azul indica porta livre, vermelho indica porta desativada e âmbar indica alerta. Em **Equipamentos**, use as caixas de seleção para escolher o que exportar.

O **Diagnóstico** reorganiza os indicadores ao redimensionar a janela. Na importação, preserve o banner de cada aparelho. O app reconhece campos como `Site: London` e `Room: IDF 2`. A sala tem preferência sobre o site. A lista de salas importada continua prevalecendo sobre a coleta.

Os 19 perfis de coleta ganharam consultas complementares conforme a plataforma. Confira a disponibilidade no modelo e na versão do sistema antes de coletar.

## Equipamentos e enlaces

Em **Equipamentos**, marque as linhas desejadas ou use **Marcar visíveis**. A seleção continua ativa ao trocar de filtro. Sem marcações, a exportação usa as linhas visíveis.

- **Lista única** reúne as linhas em uma tabela. CSV e JSON sempre usam esse formato.
- **Excel e PDF · Por equipamento** gera uma aba ou uma página para cada equipamento escolhido.

Em **Enlaces**, clique na linha para destacá-la. A tabela agrupa por nome e ordena as portas. Quando só uma ponta foi coletada, ela aparece à esquerda. As colunas **MAC A** e **MAC B** ficam vazias quando a coleta não identifica o endereço da interface.

O botão no canto superior direito do mapa abre o **Inspetor de Rede**. Selecionar um equipamento mantém o painel como você deixou.

## Cabeçalho e rodapé

O rodapé mostra o nome preenchido, inclusive o padrão. Apague o texto para ocultá-lo. No primeiro preenchimento, confira o autor sugerido e a revisão inicial **1.0**. Use **Usar nome do PC** para substituir o autor pelo nome do computador.

Em **Abrir coletas**, confira os nomes sob cada localidade. Use **Adicionar arquivos** para manter os anteriores. O × de cada arquivo retira apenas aquele item da seleção.

Em **Mapa → Exibir**, ligue ou desligue **Mostrar minimapa**. Os pontos únicos de falha podem ser consultados em **Diagnóstico** e ficaram fora dos desenhos.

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

[![Mapa de Engenharia com dois pares de switches, um grupo HSRP e um grupo VRRP](docs/pares.png)](docs/pares.png)

Clique no mapa para ampliar. Neste exemplo, as linhas contínuas representam os enlaces físicos. As tracejadas ligam cada par ao seu IP virtual. A tabela mostra o papel e a prioridade de cada switch no momento da coleta.

| Grupo | IP virtual | Principal | Reserva |
| --- | --- | --- | --- |
| HSRP 10 · VLAN 10 | `192.0.2.254` | SW-HSRP-1 · 110 | SW-HSRP-2 · 100 |
| VRRP 20 · VLAN 20 | `198.51.100.254` | SW-VRRP-1 · 110 | SW-VRRP-2 · 100 |

## Camadas e identificação do mapa

Em **Mapa → Camadas da rede**, escolha a vista e abra **Detalhes das camadas**.

| Vista | Informações exibidas, conforme a coleta |
| --- | --- |
| **L1 + L2** | Cabos, portas e velocidades, VLANs, trunks, STP e EtherChannel. |
| **L3** | Endereços IP, sub-redes, gateways e vizinhos de roteamento. |
| **L1 + L2 + L3** | A rede física com as informações lógicas na mesma vista. |

[![Seleção das três camadas em uma rede de demonstração com HSRP e VRRP](docs/camadas.png)](docs/camadas.png)

Em **Mapa → Cabeçalho**, altere **Nome no rodapé do mapa e nos PDFs** e clique em **Aplicar no mapa**. Se apagar o nome, as contagens permanecem. Use **Restaurar padrão** para voltar a exibir NetTopology. Salve o projeto com **Ctrl+S** para manter a escolha.

## Mapa de Engenharia com barramentos

1. Abra as coletas e entre em **Mapa**. Escolha **Engenharia** em **Estilo do mapa**.
2. Em **Organização**, selecione **Barramentos**. A barra reúne as portas de um mesmo equipamento. Leia o nome na extremidade da barra e siga o cabo até a porta do vizinho.
3. Para identificar o circuito, clique com o botão direito no roteador WAN e escolha **Anotação…**. Uma linha como `WAN: Operadora A | LAB-A-01 | 200 Mbps` identifica a operadora, o circuito e a velocidade.

[![Mapa fictício com duas operadoras, CORE-01, firewalls e switches de acesso](docs/barramentos.png)](docs/barramentos.png)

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

Clique em **Vizinhos** na barra inferior. Escolha um switch na lista ou use a busca por nome ou IP. O mapa exibe a origem e seus vizinhos diretos. Selecione **2 saltos** para incluir os vizinhos dos vizinhos. Para escolher uma origem de outra categoria, marque **Todos os tipos**. O percurso continua por switches, roteadores e firewalls.

[![Lista de switches de demonstração com nomes e endereços IP](docs/vizinhos.png)](docs/vizinhos.png)

Clique no nome da origem para trocar de equipamento. Use **Voltar ao mapa geral** para encerrar a consulta.

Em **Exportar**, escolha **Somente o desenho atual**, **Mapa geral**, **Uma página por localidade**, **Uma página por equipamento** ou **Geral + uma página por equipamento**. Confira a prévia com as setas antes de salvar.

| Formato | Resultado |
| --- | --- |
| Excel | Uma aba por vista, com mapa e tabela de portas de origem e destino. |
| PDF ou TIFF | Uma página por vista. Use TIFF para reunir várias imagens em um arquivo. |
| Visio ou draw.io | Uma página por vista. Em lotes, L1 + L2 usa formas editáveis. L3 e L1 + L2 + L3 usam imagens para preservar o desenho. |
| PNG ou SVG | Um arquivo por vista. |

**Exemplo com duas origens.** Ao combinar o mapa geral com SW-02 e SW-03 em um arquivo, o Excel cria três abas e o Visio cria três páginas. A primeira mostra o mapa geral e as demais mostram os vizinhos de cada switch. Para agrupar os desenhos por unidade, escolha a saída por localidade.

## Escolha os comandos de coleta

- **[19 perfis separados](comandos-coleta-por-fabricante.txt)** · Selecione o sistema do equipamento. Para o Dell N1524, use **Dell OS6**. Para o CloudEngine S6730-H48X6C-V2 com YunShan OS V600, use **Huawei**.
- **[Todos juntos](comandos-coleta.txt)** · Localize o fabricante por `##` e o modelo ou sistema por `#`. Copie apenas os comandos compatíveis com o equipamento, sem os títulos.

Guarde o log da sessão com o nome do equipamento e o comando antes de cada resposta. Um exemplo de linha é `<LAB-CORE>display version`. Abra os logs dos dois lados do enlace para conferir as portas. Os campos disponíveis dependem do modelo e das saídas coletadas.

## Da coleta ao relatório

| Objetivo | Onde começar |
| --- | --- |
| Organizar por prédio ou sala | Em **Mapa**, carregue um TXT ou Excel ou cole o texto das localidades. Em seguida, escolha **Localidades**. |
| Conferir as conexões | Em **Enlaces**, consulte origem, destino e portas. No mapa, abra **Detalhes das camadas** para escolher o que exibir. |
| Revisar a redundância | Em **L1 + L2 + L3**, confira o grupo, a VLAN, o IP virtual e a prioridade. Consulte os pontos únicos de falha em **Diagnóstico**. |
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
