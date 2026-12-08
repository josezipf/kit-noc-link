# Produção · Zabbix + Grafana prontos para usar (Kit NOC e Kit Provedor)

O laboratório (`./lab.sh`) é para aprender. Esta pasta sobe o **monitoramento de verdade**, no servidor do
provedor ou do cliente: Zabbix 7.0 LTS + PostgreSQL + Grafana, em containers, numa **instalação zerada e pronta
para usar**. O Grafana já vem com o plugin Zabbix e ligado ao Zabbix.

Templates, dashboards e equipamentos você importa e cadastra pela tela, como nas aulas. Nada do laboratório entra aqui.

## 1. O servidor

* Ubuntu Server 24.04 **zerado** (VM ou VPS só com o sistema: nada de outro Zabbix, Grafana, banco ou servidor web),
  com acesso à rede de gerência dos equipamentos.
* Até ~500 equipamentos: 4 vCPU, 8 GB de RAM e 100 GB de disco SSD. Mais que isso: aumente RAM e disco.
* Docker Engine e Docker Compose: o `./lab.sh instalar` instala e confere tudo (veja o passo 2).

## 2. Instalar

```bash
git clone https://github.com/josezipf/kit-noc-link.git
cd kit-noc-link
./lab.sh instalar          # Docker + Compose via Ansible (saia e entre de novo se ele pedir)
./producao/producao.sh up
```

No fim, o comando mostra os endereços e as senhas (geradas na hora, só desta instalação):

```
Zabbix : http://IP-DO-SERVIDOR:8080   usuário Admin
Grafana: http://IP-DO-SERVIDOR:3000   usuário admin
```

As senhas ficam em `producao/.env`. **Guarde esse arquivo**: sem ele, você não entra no sistema.
Pode rodar o `up` de novo quando quiser: ele não apaga nem desfaz nada.

## 3. Importar templates e dashboards

**Templates (Zabbix):** *Dados coletados → Templates → Importar*. Deixe marcadas as opções **Criar novo**,
**Atualizar existente** e **Excluir ausentes**.
* **Kit Provedor:** `Templates/TODOS - Kit Provedor.yaml` (todos de uma vez).
* **Kit NOC:** `msp/templates/template_internet_vpn.yaml` (NOTO - LINK INTERNET e NOTO - VPN).

**Community SNMP:** os templates usam a macro `{$SNMP_COMMUNITY}`. Ajuste o valor em *Administração → Macros*
(ou no host, se um equipamento usar outra community).

**Dashboards (Grafana):** *Dashboards → New → Import*. Envie o `.json` da pasta do dashboard e escolha o
datasource **Zabbix**. Organize em pastas como preferir.

**Saúde do próprio Zabbix (Kit Provedor, opcional):** no host *Zabbix server*, troque o template
"Zabbix server health" pelo `NOTO TI - Saude do Zabbix server`. Use **Desvincular e limpar** no oficial: os dois
têm as mesmas chaves e não podem ficar juntos.

> **Atalho (opcional):** descompacte os pacotes na pasta `kit-noc-link` (as pastas `Templates/` e `Dashboards/`
> ficam ao lado do `lab.sh`) e rode
> `./producao/producao.sh importar --provedor --msp --community SUA_COMMUNITY`.
> Ele faz tudo acima de uma vez: templates, grupos de hosts (`Provedor/...`, `MSP/...`), community, saúde do Zabbix
> e dashboards. Os dashboards que já existem não são substituídos, então as suas alterações ficam.

## 4. Cadastrar os equipamentos reais

No Zabbix: *Dados coletados → Hosts → Criar host*. Preencha:

* **Nome**: o nome do equipamento (aparece nos alertas e dashboards).
* **Grupo**: crie os seus (ex.: `Provedor/Rede`, `Provedor/OLTs`, `MSP/Links de internet`).
* **Interface**: SNMP com o IP de gerência (agente, no caso de servidor Linux).
* **Templates**:
  * Kit Provedor: a tabela *O que vincular em cada host* do `Templates/LEIA-ME.md`.
    Exemplo: roteador de borda = `NOTO TI - SNMP` + `NOTO TI - Interfaces SNMP` + `NOTO TI - BGP`.
  * Kit NOC: `NOTO - LINK INTERNET` ou `NOTO - VPN`, com as macros do link (velocidade contratada, operadora,
    cidade), como no laboratório.

Nos equipamentos, use as **mesmas convenções do laboratório**. É isso que faz os dashboards se montarem sozinhos:

* **Descrição da interface** de trânsito/IX: `TRANSITO A AS64601 | 1G` (nome, AS e banda contratada).
* **Descrição da ONU**: nome do cliente.
* **OLT de fabricante sem template pronto**: clone o `NOTO TI - OLT Lab` e troque só os OIDs
  (`Templates/05 - OLTs (padrão NOTO TI)/PADRAO-OLT.md`).

**Para treinar ou demonstrar sem equipamento real:** `./lab.sh equipamentos --msp` (ou `--provedor`) sobe só
os equipamentos do laboratório e liga a produção a eles. Ele mostra o IP, a community e as macros de cada um.
Cadastre-os como se fossem reais (veja "Demonstrar na produção" no `README.md`).

**Primeiro equipamento de cada modelo:** confira em *Monitoramento → Dados recentes* se os itens têm valor.
Os OIDs de fabricante vêm dos templates originais. Se algum item ficar "sem suporte", ajuste o OID no template.

## 5. Dia a dia

| Comando | O que faz |
|---|---|
| `./producao/producao.sh importar --provedor --msp` | atalho opcional: importa templates e dashboards dos pacotes |
| `./producao/producao.sh status` | containers, hosts, alertas, Grafana e último backup (sem mostrar senhas) |
| `./producao/producao.sh creds` | endereços e senhas |
| `./producao/producao.sh backup` | backup do Zabbix e do Grafana em `producao/backups/` (`--cifrar`: com senha, AES-256) |
| `./producao/producao.sh update` | faz backup e sobe as versões fixas testadas (Zabbix 7.0 LTS e Grafana 12.4) |
| `./producao/producao.sh logs zabbix-server` | logs de um serviço (`db`, `zabbix-server`, `zabbix-web`, `grafana`) |
| `./producao/producao.sh down` | para tudo (os dados ficam; `up` volta) |
| `./producao/producao.sh restore <arquivo>` | volta um backup. **Substitui tudo: pede confirmação** |
| `./producao/producao.sh destroy` | apaga a instalação inteira. **Pede confirmação** |

**Backup:**
* Faça pelo menos 1 por semana. Pode agendar no cron:
  `0 3 * * 0 cd /caminho/kit-noc-link && ./producao/producao.sh backup`.
* Copie o arquivo para **fora do servidor**. Ele contém as senhas e as communities: para guardar fora, use
  `./producao/producao.sh backup --cifrar` (pede uma senha; sem ela não há como restaurar). O `restore` reconhece o `.enc`.

**Restore e destroy** apagam dados que não têm volta. Os dois avisam e só continuam se você digitar `APAGAR`.

## 6. Bom saber

* **Portas:** 8080 (Zabbix), 3000 (Grafana) e 10051 (agentes ativos e proxies). Se a 8080 ou a 3000 estiver ocupada na
  primeira instalação, o `up` usa a próxima livre e mostra qual.
* **Firewall:** libere essas portas só para a rede do NOC. Para acessar de fora, use VPN.
* **Rede interna dos containers:** `198.18.250.0/24`. Se colidir com alguma rede sua, apague a instalação ainda
  vazia e rode `PROD_REDE=10.99.99.0/24 ./producao/producao.sh up` (escolha uma faixa livre).
* **O Grafana lê o Zabbix com o usuário `grafana`.** Ele só pode consultar (nada de alterar) e enxerga todos os
  grupos, inclusive os que você criar depois. Ele não entra na tela do Zabbix e só usa os métodos de telemetria
  (hosts, itens, histórico, problemas): não lê tipos de mídia, usuários, scripts nem configurações.
* **Papel Editor no Grafana:** os dashboards do kit usam HTML/JavaScript (painel Business Text), por isso a
  sanitização de HTML fica desligada. Dê Editor só a quem você confia; operador de NOC e TV de parede ficam como Viewer.
* **Banco isolado:** o PostgreSQL fica numa rede interna, sem saída para a internet; só o Zabbix chega nele.
* **Versões fixas:** Zabbix 7.0.32, Grafana 12.4.17 e PostgreSQL 16.16, testados com os dashboards. O `update` troca
  para as versões fixas do kit (não segue "latest").
* **Community SNMP:** sem `--community`, a macro global é criada com um valor aleatório (nunca `public`); ponha a
  community real com `importar --community X`. A macro fica secreta no Zabbix.
* **Senhas do Zabbix:** a política exige 12 caracteres ou mais, com maiúscula, minúscula, número e símbolo.
* **Host "Zabbix server":**
  * Sai o template "Linux by Zabbix agent": o container não tem agente, e ele só daria alerta falso.
  * Alguns itens ficam "sem suporte" por padrão (VMware, Java, IPMI, relatórios). É normal: esses processos vêm desligados.
* **Novos dashboards:** crie no Grafana normalmente. Os do kit são um ponto de partida.
