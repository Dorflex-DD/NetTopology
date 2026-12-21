# Documentação da rede e comandos de coleta

Em **Comandos CLI**, escolha o sistema do equipamento. Os [perfis por fabricante](../comandos-coleta-por-fabricante.txt) incluem as consultas a seguir. Colete apenas recursos disponíveis no seu modelo e na sua versão. Preserve o prompt antes de cada comando, separe os equipamentos e mantenha o contexto de cada VDOM. Em FortiGate, copie a linha inteira com o filtro. Se o filtro falhar, pule a consulta.

| Perfil | Consultas de referência | O que procurar |
|---|---|---|
| Cisco IOS e IOS-XE | `show route-map`, `show ip prefix-list`, `show access-lists` | Filtros, comunidades, caminhos AS e regras |
| Cisco NX-OS | `show route-map`, `show ip prefix-list`, `show ip access-lists` | Políticas de roteamento e ACLs |
| Cisco ASA e FTD com CLI compatível | `show object`, `show object-group`, `show access-list`, `show nat detail` | Objetos, grupos, referências e traduções |
| Cisco IOS XR | `show rpl active route-policy detail`, `show rpl active prefix-set` | Políticas e conjuntos ativos |
| Cisco Business | `show access-lists` | Listas e regras disponíveis |
| Arista EOS | `show ip bgp neighbors`, `show route-map`, `show ip prefix-list`, `show ip access-lists` | Vizinhos e filtros |
| Dell OS10 e OS9 | `show route-map`, `show ip prefix-list`, `show ip access-lists` | Regras e listas |
| Dell OS6 | `show ip access-lists` | ACLs e portas |
| FortiGate | [Consultas filtradas](Coleta-FortiGate.txt) | Objetos, políticas, NAT, BGP, OSPF, SD-WAN e VPN |
| FortiSwitch | `diagnose switch trunk list` | Portas de cada agregado |
| Huawei e H3C Comware | `display route-policy`, `display ip ip-prefix`, `display acl all` | Nós das políticas, prefixos e ACLs |
| Aruba AOS-CX | `show route-map`, `show ip prefix-list`, `show access-list` | Filtros e listas |
| Aruba AOS-S | `show access-list ports all`, `show access-list` | Aplicação por porta |
| Juniper Junos | `show policy`, `show route instance`, `show bgp neighbor` | Políticas, instâncias e importação ou exportação |
| Extreme EXOS | `show access-list` | ACLs e vínculos disponíveis |
| Palo Alto PAN-OS | `show running security-policy`, `show running nat-policy` | Políticas efetivas, zonas, origens, destinos e traduções |
| MikroTik RouterOS | Bloco MikroTik do [catálogo](../comandos-coleta-por-fabricante.txt) | Listas de endereços e interfaces, regras de firewall, NAT e filtros de rotas |
| Check Point Gaia Clish | `show bgp routemap`, `show ospf routemap` | Vínculos de roteamento fornecidos pelo Gaia. As regras do gerenciador de segurança ficam fora dessas consultas. |
| Sophos, manual | `ipsec statusall` no ambiente compatível. Consulte o [roteiro manual](Comandos-VPN-WAN.txt) para o console de roteamento. | Seletores e políticas reconhecidos na saída fornecida |

Use **Ctrl+Shift+F** para pesquisar os logs. As setas escolhem sugestões, Tab completa o texto e Enter ou F3 avança. Shift inverte a direção. Clique na faixa colorida para ir à ocorrência próxima da marca.

Em **Exportar**, selecione **Documentação da rede**. O HTML permite pesquisar sem conexão. PDF e Word incluem o mesmo conteúdo técnico. Os três formatos cobrem o projeto completo, inclusive IPs internos. Restrinja o acesso aos documentos e remova segredos dos logs antes de importar.

A leitura depende do formato da saída. Uma política referenciada pode aparecer sem definição quando o equipamento retorna apenas nomes ou endereços resolvidos. Confira a regra original e o estado operacional antes de concluir que um caminho está em uso.
