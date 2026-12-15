# NetTopology

Transforme coletas CDP e LLDP em um mapa da rede. Siga um cabo de uma porta à outra, confira qual switch responde pelo IP virtual e exporte o inventário por equipamento.

**[Baixar v3.0.44 para Windows x64 · ZIP de 47,7 MB](https://github.com/Dorflex-DD/NetTopology/releases/download/v3.0.44/NetTopology_v3.0.44_executavel_sem-runtime.zip)** · [Notas da versão e SHA-256](https://github.com/Dorflex-DD/NetTopology/releases/latest)

[Exemplo de rede](docs/pares.txt) · [Comandos por fabricante](comandos-coleta-por-fabricante.txt) · [Todos os comandos](comandos-coleta.txt) · [Histórico](CHANGELOG-PUBLICO.md)

> **Novidade na v3.0.44** · Em **Início**, use o **×** para retirar um atalho ou **Limpar lista** para esvaziar os recentes. Os arquivos permanecem no disco.

![Mapa de Engenharia com quatro switches de demonstração agrupados por HSRP e VRRP](docs/pares.png)

## Experimente sem conectar à rede

1. Baixe o ZIP pelo link acima. O download dispensa login no GitHub.
2. Confira se o Windows tem o .NET Runtime 11 x64 instalado. Extraia o ZIP inteiro em uma pasta nova e execute `NetTopology.exe`. Para atualizar, siga os mesmos passos.
3. Salve a [coleta de demonstração](https://raw.githubusercontent.com/Dorflex-DD/NetTopology/main/docs/pares.txt) como TXT e use **Abrir**. No **Mapa**, escolha **Engenharia**, **Automático** e **L2 + L3**.

No exemplo, as linhas contínuas mostram as ligações físicas. As tracejadas ligam os switches ao IP virtual de cada grupo. Os estados correspondem ao momento da coleta.

| Grupo | IP virtual | Principal | Reserva |
| --- | --- | --- | --- |
| HSRP 10 · VLAN 10 | `192.0.2.254` | SW-HSRP-1 · 110 | SW-HSRP-2 · 100 |
| VRRP 20 · VLAN 20 | `198.51.100.254` | SW-VRRP-1 · 110 | SW-VRRP-2 · 100 |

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

### Localidades por texto

Clique na sala, mantenha **Ctrl** pressionado e arraste uma das oito alças. Para desfazer, use **Ctrl+Z**.

Use uma linha por equipamento. A localidade informada tem prioridade sobre a inferida pela coleta.

```text
SW-HSRP-1 (192.0.2.1) Prédio Central
SW-HSRP-2  Prédio Central
SW-VRRP-1  Sala Técnica
SW-VRRP-2  Sala Técnica
```

## Acesso e uso

**Uso gratuito, somente com autorização por escrito do autor.** Empresas precisam de autorização própria.

Consulte os [Termos de Uso do NetTopology](TERMOS-DE-USO.txt). Para solicitar autorização, escreva para [fabio.s91@icloud.com](mailto:fabio.s91@icloud.com?subject=NetTopology) com o assunto **NetTopology**. O pacote inclui as licenças dos componentes de terceiros.

## Autor

**Fabio Fernando Giacomelli** © 2024-2026 — [LinkedIn](https://www.linkedin.com/in/fabio-g-23a590168/)
