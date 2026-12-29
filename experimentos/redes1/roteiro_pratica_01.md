## Roteiro da Prática 01 (Aula3) — Diagnóstico de Conectividade, Latência e Vazão

### **Objetivo**

Utilizar ferramentas de linha de comando para verificar conectividade, medir latência (RTT) e perda de pacotes, mapear saltos até destinos externos, testar comunicação direta entre hosts e aferir a vazão real da rede local.

**Importante:** Anote todos os resultados na **Tabela de Coleta** ao final deste roteiro durante a execução. Ao final, você responderá individualmente ao questionário avaliativo no Moodle utilizando essas medições.

#### Etapa 1 — Identificação da Bancada e do Gateway

1. Abra o terminal do sistema operacional:
   - **Linux:** ip route show default (ou ip a)
   - **Windows (CMD/PowerShell):** ipconfig
2. Identifique e anote na tabela:
   - O **endereço IPv4 local** da sua estação;
   - O **endereço IPv4 do Gateway Padrão** (a "porta de saída" da rede do laboratório);
   - O **endereço IPv4 da máquina da dupla** (ou da bancada vizinha).

#### Etapa 2 — Conectividade, Latência (RTT) e Perda de Pacotes com ping

1. Execute 10 disparos de ping para cada um dos quatro destinos abaixo:
   - **Linux:** `ping -c 10 <destino>`
   - **Windows:** `ping -n 10 <destino>`
2. Destinos a testar:

1. **Colega de bancada** (IP local anotado na Etapa 1);
2. **Gateway padrão** do laboratório;
3. **Servidor DNS público com presença no Brasil:** 1.1.1.1;
4. **Servidor internacional:** www.ripe.net (Europa).

1. Registre na tabela o **RTT médio** (em milissegundos) e o **percentual de perda de pacotes** de cada teste.

#### Etapa 3 — Mapeamento de Caminho (Saltos) com traceroute 

1. Rastreie o caminho percorrido pelos pacotes até os destinos externos:
   - **Linux:** `traceroute -n 1.1.1.1` e `traceroute -n www.ripe.net`
   - **Windows:** `tracert -d 1.1.1.1` e `tracert -d www.ripe.net`
   - No Linux (que por padrão usa UDP) caso não obtenha resultados satisfatórios tente o `traceroute` com ICMP opção `-I`:
     - **Linux:** `traceroute -I -n 1.1.1.1` e `traceroute -I -n www.ripe.net`
2. Observe as linhas numeradas (saltos / *hops*) e identifique:
   - Em qual número de salto aparece o **IP do Gateway padrão** do laboratório;
   - Quantos saltos totais foram necessários até alcançar cada destino;
   - Se algum salto intermediário exibiu `* * *` mesmo com o destino final sendo alcançado.

#### Etapa 4 — Comunicação Direta entre Hosts com nc / Netcat

Em dupla (Máquina A e Máquina B na mesma rede local):

1. **Na Máquina A (Modo Escuta / Servidor):**
   - **Linux:** `nc -l -p 5000` *(ou* *nc -l 5000**)*
   - **Windows (Ncat/WSL):** `ncat -l -p 5000`
2. **Na Máquina B (Modo Cliente):**
   - Conecte-se ao IP da Máquina `A` na porta 5000: `nc <IP_MAQUINA_A> 5000`
3. Digite mensagens curtas em um terminal e pressione Enter, observando o recebimento imediato no outro terminal. Encerre a sessão com `Ctrl + C` e inverta os papéis.

#### Etapa 5 — Medição de Vazão (Throughput) com iperf3

Ainda em dupla na rede local:

1. **Na Máquina A (Servidor de teste):**

```bash
iperf3 -s
```



1. **Na Máquina B (Cliente de teste):**

```bash 
iperf3 -c <IP_MAQUINA_A> -t 10
```



1. Anote a taxa média de transferência (Bitrate em Mbits/sec) exibida no resumo (sender e receiver) e compare-a com a velocidade nominal da interface de rede da bancada (100 Mbps ou 1000 Mbps).

#### Tabela de Coleta de Bancada (Anotar antes de abrir o Moodle)

| **Medição / Parâmetro**                    | **Valor Obtido na Bancada**  |
| ------------------------------------------ | ---------------------------- |
| IPv4 da estação local                      |                              |
| IPv4 do Gateway Padrão                     |                              |
| RTT médio — Colega de bancada (ping)       | _________ ms (Perda: ____ %) |
| RTT médio — Gateway Padrão (ping)          | _________ ms (Perda: ____ %) |
| RTT médio — 1.1.1.1 (ping)                 | _________ ms (Perda: ____ %) |
| RTT médio — www.ripe.net (ping)            | _________ ms (Perda: ____ %) |
| Salto onde aparece o Gateway (traceroute)  | Salto nº _________           |
| Total de saltos até 1.1.1.1 / www.ripe.net | _____ saltos / _____ saltos  |
| Vazão medida no iperf3 (cliente  servidor) | _________ Mbits/sec          |
