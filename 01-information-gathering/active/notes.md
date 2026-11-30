# Active Information Gathering

## 1. DNS Reconnaissance, Tools & Enumeration

### DNS Records
- **A:** Resolve um nome de host ou domínio para um endereço IPv4.
- **AAAA:** Resolve um nome de host ou domínio para um endereço IPv6.
- **NS:** Referência para o servidor de nomes (*nameserver*) do domínio.
- **MX:** Resolve um domínio para um servidor de correio (*mail server*).
- **CNAME:** Utilizado para pseudónimos (*aliases*) de domínios.
- **TXT:** Registo de texto.
- **HINFO:** Informação sobre o host.
- **SOA:** Autoridade do domínio (*Start of Authority*).
- **SRV:** Registos de serviço.
- **PTR:** Resolve um endereço IP de volta para um nome de host (resolução inversa).

### Interrogação de DNS (DNS Interrogation)
- A interrogação de DNS é o processo de enumerar registos DNS para um domínio específico.
- O objetivo é sondar um servidor DNS para que este forneça os registos DNS de um determinado domínio.
- Pode fornecer informações cruciais como o endereço IP de um domínio, subdomínios e endereços de servidores de correio.

### Transferência de Zona DNS (DNS Zone Transfer)
- **Conceito:** Processo em que os administradores copiam ou transferem ficheiros de zona de um servidor DNS para outro.
- **Vulnerabilidade:** Se mal configurada e sem segurança, pode ser explorada para copiar o ficheiro de zona do servidor primário.
- **Utilidade no Pentest:** Oferece uma visão holística da estrutura de rede da organização e pode expor endereços de redes internas.

### Ferramentas de Linha de Comandos
1. **`dnsenum`**
   - Não é utilizada estritamente no reconhecimento puramente passivo, pois executa ações de reconhecimento ativo.
   - Permite efetuar uma transferência de zona (*DNS zone transfer*), obtendo informações que métodos passivos (como o DNSDumpster) por vezes não alcançam.
   - Realiza também ataques de força bruta em DNS (*DNS brute forcing*).
2. **`dig`**
   - Alternativa ao `dnsenum` para consultas e transferências de zona.
   - É uma ferramenta mais controlada: faz o mesmo tipo de consultas, mas não executa ações fora do nosso controlo direto (ao contrário do `dnsenum`, o `dig` não faz *bruteforce* automático por defeito).
3. **`fierce`**
   - Ferramenta utilizada para efetuar ataques de força bruta em subdomínios e infraestruturas DNS.
   - Comando base: `fierce --dns example.com`

### Ficheiro de Configuração Local
- **`/etc/hosts`:** Ficheiro do sistema utilizado para mapear endereços IP a nomes de host localmente.
- **Comando para editar:** `sudo vim /etc/hosts`

### Resumo
O ponto mais importante desta parte foi aprender a mapear a infraestrutura de uma organização através do DNS:
- **Registos DNS & Interrogação:** Compreender o papel de registos críticos (como `A`, `MX`, `TXT`) para descobrir endereços IP e servidores de correio.
- **Transferência de Zona (*Zone Transfer*):** Perceber que uma falha de configuração num servidor DNS pode expor toda a estrutura de rede interna de uma empresa de uma só vez.
- **Ferramentas de Enumeração:** Conhecer e distinguir o uso de ferramentas como o `dig`, `dnsenum` e `fierce` para avançar do reconhecimento puramente passivo para o ativo através de *bruteforce* de subdomínios.

---

## 2. Host Discovery with Nmap

Quando queremos descobrir *live hosts* numa rede sem fazer *scan* às portas, usamos o Nmap com `-sn` (conhecido como *ping scan*).

Exemplo na rede local (`10.0.2.0/24`):

```bash
sudo nmap -sn 10.0.2.0/24
Starting Nmap 7.991 ( [https://nmap.org](https://nmap.org) ) at 2026-11-03 09:36 -0500
Nmap scan report for 10.0.2.2
Host is up (0.00040s latency).
MAC Address: 52:54:00:12:35:00 (QEMU virtual NIC)
Nmap scan report for 10.0.2.3
Host is up (0.00063s latency).
MAC Address: 52:54:00:12:35:00 (QEMU virtual NIC)
Nmap scan report for 10.0.2.15
Host is up.
Nmap done: 256 IP addresses (3 hosts up) scanned in 3.03 seconds


# Port Scanning with Nmap

## 1. Identificar portas abertas

Por defeito, o Nmap analisa as portas TCP mais comuns.

- **`-Pn`:** Trata os hosts como ativos sem depender de *ping requests* (evita falhas quando o ICMP/ping é bloqueado pela firewall).

  ```bash
  nmap -Pn <IP>
  ```

- **`-Pn -p-`:** Analisa todas as 65 535 portas TCP (1-65535).

  ```bash
  nmap -Pn -p- <IP>
  ```

- **`-Pn -p <portas>`:** Analisa apenas as portas ou intervalos indicados (ex.: portas 80 e 445).

  ```bash
  nmap -Pn -p 80,445 <IP>
  ```

- **`-Pn -F`:** Executa um *fast scan* (analisa menos portas do que o scan padrão).

  ```bash
  nmap -Pn -F <IP>
  ```

- **`-Pn -sU`:** Analisa portas UDP (já que o comportamento padrão do Nmap é TCP).

  ```bash
  sudo nmap -Pn -sU <IP>
  ```

- **`-Pn -v`:** Ativa o modo *verbose* para mostrar mais detalhes durante a execução.

  ```bash
  nmap -Pn -v <IP>
  ```

## 2. Serviços, versões, sistema operativo e scripts

Depois de identificar as portas abertas, podemos aprofundar o que está a correr em cada uma:

- **`-sV`:** Deteta a versão dos serviços nas portas abertas.

  ```bash
  nmap -Pn -F -sV <IP>
  ```

- **`-O`:** Tenta identificar o sistema operativo do alvo.

  ```bash
  sudo nmap -Pn -F -sV -O <IP>
  ```

- **`-sC`:** Executa os scripts padrão do NSE (*Nmap Scripting Engine*).

  ```bash
  nmap -Pn -F -sC <IP>
  ```

- **`-A`:** *Aggressive scan*. Combina deteção de versões (`-sV`), sistema operativo (`-O`), scripts padrão (`-sC`) e *traceroute*.

  ```bash
  sudo nmap -Pn -F -A <IP>
  ```

## 3. Velocidade e exportação de resultados

- **`-T0` a `-T5`:** Ajusta o *timing* (velocidade) do scan. Por exemplo, `-T4` acelera o varrimento em redes estáveis.
- **Guardar o output em ficheiro:**
  - `-oN <ficheiro>`: guarda em formato normal (texto legível).
  - `-oX <ficheiro>`: guarda em formato XML.

Exemplo combinando opções:

```bash
sudo nmap -Pn -p- -sV -sC -T4 -oN scan-resultados.txt <IP>
```
