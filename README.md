# NetTopology

**Mapeie sua rede a partir de coletas CDP e LLDP.** Confira as portas nas duas pontas de cada enlace, identifique o gateway ativo e gere o inventário por equipamento.

**[Baixar v3.0.44 para Windows x64 · ZIP portátil de 47,7 MB](https://github.com/Dorflex-DD/NetTopology/releases/download/v3.0.44/NetTopology_v3.0.44_executavel_sem-runtime.zip)** · [Verificar SHA-256](https://github.com/Dorflex-DD/NetTopology/releases/download/v3.0.44/SHA256.txt) · [Notas da versão](https://github.com/Dorflex-DD/NetTopology/releases/tag/v3.0.44)

[Coleta de demonstração](docs/pares.txt) · [Comandos por fabricante](comandos-coleta-por-fabricante.txt) · [Comandos reunidos](comandos-coleta.txt) · [Histórico de versões](CHANGELOG-PUBLICO.md)

> **Novidade na v3.0.44** · Em **Início → Projetos e coletas recentes**, use **×** para retirar um arquivo da lista ou **Limpar lista** para remover todos os atalhos. Os arquivos permanecem no disco e o mapa aberto continua na tela.

## Primeiro mapa

1. Confira se o **.NET Runtime 11 x64** está instalado. Extraia o ZIP inteiro em uma pasta nova e execute `NetTopology.exe`.
2. Salve a [coleta de demonstração em TXT](https://raw.githubusercontent.com/Dorflex-DD/NetTopology/main/docs/pares.txt). Clique em **Abrir** e selecione o arquivo.
3. Em **Mapa**, selecione **Engenharia**, **Automático** e **L2 + L3**. O exemplo usa quatro switches fictícios e funciona sem acessar equipamentos de rede.

[![Mapa de Engenharia com dois pares de switches, um grupo HSRP e um grupo VRRP](docs/pares.png)](docs/pares.png)

Clique no mapa para ampliar. Neste exemplo, as linhas contínuas representam os enlaces físicos. As tracejadas ligam cada par ao seu IP virtual. A tabela mostra o papel e a prioridade de cada switch no momento da coleta.

| Grupo | IP virtual | Principal | Reserva |
| --- | --- | --- | --- |
| HSRP 10 · VLAN 10 | `192.0.2.254` | SW-HSRP-1 · 110 | SW-HSRP-2 · 100 |
| VRRP 20 · VLAN 20 | `198.51.100.254` | SW-VRRP-1 · 110 | SW-VRRP-2 · 100 |

## Abrir coletas ou continuar um projeto

| O que você quer fazer | Como fazer |
| --- | --- |
| Começar um mapa limpo | Em **Abrir**, selecione os TXT. O app usa os dados das coletas sem reaplicar salas coladas ou ajustes anteriores. |
| Reabrir dois arquivos juntos | Em **Início**, clique em **Abrir as 2 coletas**. Para abrir só uma delas, clique no nome do arquivo. |
| Preservar salas e posições | Pressione **Ctrl+S** e salve o projeto. Na próxima vez, abra o arquivo `.topologia`. |
| Atualizar o aplicativo | Salve o projeto e extraia a versão nova em outra pasta. Abra o executável novo e carregue o projeto salvo. |

## Escolha os comandos de coleta

- **[19 perfis separados](comandos-coleta-por-fabricante.txt)** · Selecione o sistema do equipamento. Para o Dell N1524, use **Dell OS6**. Para o CloudEngine S6730-H48X6C-V2 com YunShan OS V600, use **Huawei**.
- **[Todos juntos](comandos-coleta.txt)** · Localize o fabricante por `##` e o modelo ou sistema por `#`. Copie apenas os comandos compatíveis com o equipamento, sem os títulos.

Guarde o log da sessão com o nome do equipamento e o comando antes de cada resposta. Um exemplo de linha é `<LAB-CORE>display version`. Abra os logs dos dois lados do enlace para conferir as portas. Os campos disponíveis dependem do modelo e das saídas coletadas.

## Da coleta ao relatório

| Objetivo | Onde começar |
| --- | --- |
| Organizar por prédio ou sala | Em **Mapa**, carregue um TXT ou Excel ou cole o texto das localidades. Em seguida, escolha **Localidades**. |
| Conferir as conexões | Em **Enlaces**, consulte origem, destino e portas. No mapa, abra **Detalhes das camadas** para escolher o que exibir. |
| Revisar a redundância | Em **L2 + L3**, confira o grupo, a VLAN, o IP virtual e a prioridade. Use **SPOF** para destacar pontos únicos de falha. |
| Entregar o inventário | Em **Inventário**, selecione os equipamentos, os tipos e os saltos de vizinhança. Exporte em Excel ou PDF. |
| Compartilhar o desenho | Exporte o mapa em PDF, PNG ou SVG. Para editar em outra ferramenta, use Visio ou draw.io. |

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
