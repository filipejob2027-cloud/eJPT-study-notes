# Passive Information Gathering

## O que é Reconhecimento Passivo?
**Information Gathering** é o primeiro passo de qualquer teste de intrusão e consiste em recolher o máximo de informação útil sobre o alvo (indivíduo, empresa, website ou sistema) antes de avançar para fases seguintes, respeitando sempre o **Target Scope** (o que está efetivamente autorizado a testar).

Dentro desta fase, o **Reconhecimento Passivo (Passive Information Gathering)** consiste em recolher informação sobre o alvo **sem interagir diretamente com os seus sistemas**:
- **Sem ligação direta:** não envia tráfego direto para os servidores do alvo.
- **Baixo risco de deteção:** evita gerar alertas ou registos comprometedores nos sistemas de defesa.
- **Sempre em primeiro lugar:** deve ser executado antes do reconhecimento ativo para construir um mapa inicial da superfície de ataque.

**O que procuramos nesta fase:**
- Endereços IP e registos DNS.
- Nomes de domínio, subdomínios e dados de registo/propriedade (WHOIS).
- Endereços de e-mail e perfis públicos associados à organização.
- Tecnologias web utilizadas nos sites do alvo e conteúdo público exposto.

---

## 1. Resolução de Domínio e Deteção de Firewall / Proxy
Primeiro passo: conseguir o endereço de IP através do nome do site ou do URL (por exemplo, `https://hackersploit.org`).
- O website pode estar atrás de firewall ou proxy.
- 1.º passo: resolver o nome de domínio para um IP — o DNS faz este processo (por exemplo, usando `host hackersploit.org`).
- Quando o comando devolve vários endereços IP (como acontece com a Cloudflare), é sinal de que o site está por trás de uma firewall ou proxy — o que ajuda a perceber logo com o que vamos lidar.
- **Tip:** se quiseres saber mais sobre um comando do Linux, podes sempre escrever `whatis` e o comando à frente, como: `whatis host`, e vai-te falar sobre o comando `host`.

---

## 2. `robots.txt` e `sitemap.xml`

### O que é o `robots.txt`
Quando queremos encontrar informação sobre um site, o melhor lugar para começar essa pesquisa seria `robots.txt`.
A sua função principal é indicar aos motores de busca (como o Google ou Bing) quais as páginas ou diretórios que não devem ser indexados ou mostrados nos resultados de pesquisa.

**Por que razão é importante no Reconhecimento Passivo?**
- Revela diretórios "escondidos": embora o objetivo do ficheiro seja proteger ou ocultar certas partes do site, ele acaba por criar um mapa de caminhos sensíveis ou privados que o administrador do site não quer que o público encontre facilmente.
- Identifica painéis administrativos e backups: é comum encontrar referências a pastas como `/admin/`, `/backup/`, `/private/`, `/uploads/` ou `/login/` no `robots.txt`.
- É 100% passivo e seguro: aceder ao `robots.txt` no navegador é uma requisição HTTP totalmente normal. Não ativa alarmes nem faz nenhum tipo de scan agressivo no servidor do alvo.

**Como ler as diretivas do `robots.txt`:**
Quando abres o ficheiro no navegador, encontras geralmente duas instruções principais:
1. `User-agent: *` — indica a quem se aplicam as regras (`*` significa que se aplica a todos os motores de busca/crawlers).
2. `Disallow: /caminho/` — esta é a instrução mais importante para ti! Indica quais as pastas ou páginas que o site pede para não indexar.

### O que é o `sitemap.xml`?
O `sitemap.xml` é um ficheiro de mapa do site.
Enquanto o `robots.txt` serve para dizer o que não deve ser mostrado, o `sitemap.xml` é exatamente o oposto: é uma lista que o dono do site cria para dizer aos motores de busca (como o Google) todas as páginas que quer que sejam encontradas e indexadas.

**Por que razão é importante para ti?**
- Dá-te um mapa completo do site: mostra a estrutura do site e links para todas as páginas principais, artigos, categorias e secções.
- Ajuda a descobrir páginas antigas ou esquecidas: às vezes o site tem páginas que já não aparecem nos menus principais, mas que continuam listadas no mapa do site.
- É 100% passivo: tal como o `robots.txt`, ver o `sitemap.xml` é apenas abrir um endereço normal no navegador (ex.: `https://site.com/sitemap.xml`).

**Resumo simples para apontares:**
O `sitemap.xml` é o mapa oficial do site. Serve para ver rapidamente todas as páginas que o dono do site pretende que sejam visíveis no Google.

---

## 3. Tecnologias Web e Cópia Local

### O que fazem a BuiltWith e a Wappalyzer?
São extensões para o navegador que identificam automaticamente as tecnologias de qualquer site que estejas a visitar.
Com apenas um clique no teu navegador, elas detetam:
- **CMS:** se o site usa WordPress, Drupal, Joomla, etc.
- **Linguagens de programação:** PHP, Python, Java, Node.js, etc.
- **Servidor Web:** Apache, Nginx, IIS.
- **Ferramentas de análise e plugins:** Google Analytics, bibliotecas JavaScript (como React ou jQuery), etc.

Também temos um comando que faz o mesmo que estas extensões para caso não as consigamos usar, que seria `whatweb`: no terminal pomos este comando e o URL do site que queremos e dará então o resultado que queremos.

### HTTrack
O HTTrack é uma ferramenta para descarregar cópias locais de websites, permitindo estudar a estrutura e o código-fonte offline de forma totalmente passiva.

---

## 4. Resumo Rápido dos Passos Iniciais
- **1.º passo:** usar o URL para ir buscar o endereço de IP; se tiver mais que um é porque o website está por trás de uma firewall.
- **2.º passo:** usar o ficheiro `robots.txt` para ver os diretórios que possam estar escondidos pelos próprios motores de busca.
- **3.º passo:** usar o `sitemap.xml` para ver páginas do site que possam não estar disponíveis no frontend.
- **4.º passo:** usar o BuiltWith ou o Wappalyzer ou o comando `whatweb` para saber as tecnologias por trás de cada website.

---

## 5. WHOIS
WHOIS é um serviço público que diz quem registou um domínio (por exemplo, `empresa.com`) e quando.
Uma consulta WHOIS costuma mostrar:
- o registante (pessoa ou empresa) e, por vezes, contactos;
- as datas de criação, atualização e expiração do domínio;
- os servidores DNS do domínio;
- a entidade registadora (a empresa onde o domínio foi comprado).

Muitos domínios têm os dados pessoais ocultos por serviços de privacidade, por isso nem sempre aparece tudo.

---

## 6. Website Footprinting com Netcraft
- **Categoria:** Reconhecimento Passivo (OSINT)
- **Ferramenta:** Netcraft Site Report (`sitereport.netcraft.com`)
- **Fase:** STEP 2 - Passive Reconnaissance

**O que é e para que serve?**
O Netcraft é uma ferramenta de OSINT passiva que recolhe e agrega informações históricas e de infraestrutura de websites sem enviar tráfego direto/malicioso para o alvo (evitando a geração de logs ou alertas em WAF/IDS).

**O que procurar no Relatório Netcraft:**
1. **Network & Background Information**
   - **IP Address & Registrar:** confirma a localização física e quem registou o domínio.
   - **Netblock Owner / Hosting:** identifica o fornecedor de alojamento (AWS, DigitalOcean, Hetzner, etc.).
   - **WAF Detection:** se o dono do bloco de IPs for Cloudflare ou Akamai, o site está atrás de um Reverse Proxy / WAF.
   - *Relevância Prática:* permite validar se o IP pertence ao escopo autorizado do teste de intrusão.
2. **Hosting History (Histórico de Alojamento)**
   - *O que mostra:* a evolução ao longo dos anos dos IPs, Web Servers e Sistemas Operativos associados ao domínio.
   - *O que procurar:* IPs antigos utilizados antes de a empresa adotar um WAF.
   - *Relevância Prática (WAF Bypass):* se o site ativou Cloudflare recentemente, o IP antigo presente na tabela pode ser o IP real do servidor (origin server). Se o servidor antigo ainda estiver no ar, atacar diretamente esse IP contorna o WAF.
3. **Web Server & Technology Details**
   - **Web Server & Versão:** ex.: Apache/2.4.41, nginx/1.18.0, Microsoft-IIS/10.0.
   - **Linguagem / Framework:** ex.: PHP/7.4.3, ASP.NET, Python.
   - **CMS (Content Management System):** ex.: WordPress, Joomla, Drupal.
   - *Relevância Prática:* permite procurar por vulnerabilidades conhecidas (CVEs / Exploit-DB) com base na versão exata e ajuda a escolher dicionários e extensões corretas para a fase de fuzzing no recon ativo (ex.: procurar por `.aspx` em IIS ou `.php` em Apache).
4. **SSL / TLS Certificates**
   - **Subject Alternative Names (SANs):** outros domínios/subdomínios associados ao mesmo certificado SSL.
   - *Relevância Prática:* excelente fonte para descoberta passiva de subdomínios (ex.: `dev.alvo.com`, `admin.alvo.com`).

**Checklist de Anotações Rápidas (Template de Lab):**

| Parâmetro | Valor Encontrado | Próximo Passo |
| :--- | :--- | :--- |
| Domínio Principal | `alvo.com` | Validar com `whois` / `dig` |
| IP Atual / Netblock | ... | Validar se pertence ao escopo |
| WAF / Cloudflare? | `[ ] Sim` `[ ] Não` | Se Sim: verificar histórico de IPs |
| IP Real (Hosting History) | ... | Testar se responde diretamente na porta 80/443 |
| Web Server / CMS | ... | Pesquisar exploits da versão (`searchsploit`) |
| Subdomínios (SANs) | ... | Adicionar à lista de alvos de enumeração |

**Transição para a Próxima Fase (STEP 3 - Recon Ativo):**
Com as informações do Netcraft recolhidas:
1. Validar IPs e Nameservers na CLI (`host`, `dig`, `nslookup`).
2. Executar `nmap` contra o IP/bloco de IPs confirmado.
3. Se detetado CMS (ex.: WordPress), agendar scan direcionado com `wpscan` ou `gobuster`.

---

## 7. DNS Recon (DNSdumpster e `dnsrecon`)
- `dnsrecon` já está instalado no Kali Linux.
- `dnsdumpster.com` — site para fazer DNS recon.

### DNSdumpster - Recon Passivo de DNS
- **Categoria:** Reconhecimento Passivo (OSINT / Domain Mapping)
- **Ferramenta:** `dnsdumpster.com`
- **Fase:** STEP 2 - Passive Reconnaissance

**O que é e para que serve?**
O DNSdumpster é um scanner de DNS baseado na web que faz uma varredura profunda para descobrir hosts relacionados a um domínio. Sendo uma ferramenta passiva/semi-passiva, ela mapeia a infraestrutura de DNS sem disparar alarmes nos sistemas de defesa da empresa alvo.

**O que o DNSdumpster nos dá? (O que procurar):**
1. **DNS Servers (Nameservers):** mostra quais são os servidores de nomes autorizados (ex.: Cloudflare, Route53 da AWS) e identifica quem gere o DNS da empresa.
2. **MX Records (Mail Exchangers):** identifica os servidores de email (ex.: Google Workspace, Microsoft 365, servidores próprios). Se a empresa tiver um servidor de email próprio (on-premise) mal configurado fora do perímetro principal, pode ser um vetor de ataque interessante.
3. **TXT Records:** registos de texto que muitas vezes contêm chaves de configuração, políticas de envio de email (SPF) ou validações de serviços de terceiros.
4. **Hosting / IP & Localização:** mapeia os endereços IP associados a cada subdomínio encontrado e o fornecedor de alojamento.
5. **Mapa Gráfico (Network Topology):** o grande diferencial do DNSdumpster — desenha um gráfico visual ligando o domínio aos subdomínios, IPs e servidores de email, ajudando a perceber visualmente a infraestrutura e a detetar subdomínios esquecidos (ex.: `test.alvo.com`, `dev.alvo.com`).

**DNSdumpster vs. Ferramentas de CLI (ex.: `dnsrecon`):**

| Característica | DNSdumpster (Web) | `dnsrecon` (Kali CLI) |
| :--- | :--- | :--- |
| Tipo de Recon | Passivo (consulta bases de dados/APIs) | Ativo/Misto (faz consultas diretas aos nameservers) |
| Vantagem | Visual, rápido, não gera logs no alvo | Automatizável em scripts, exporta JSON/XML |
| Quando usar | Início imediato da fase de OSINT | Quando precisas de integrar numa pipeline de testes |

---

## 8. WAFW00F, Sublist3r, Google Dorks, Wayback Machine e GHDB

- **WAFW00F:** ferramenta pré-instalada no Kali usada para identificar Web Application Firewalls (WAF). Serve para saber que proteções o alvo tem ativas antes de iniciar a fase de scanning/exploração, evitando bloqueios de IP e falsos positivos.

- **Sublist3r:**
  - *Conceito:* ferramenta em Python que automatiza a recolha de subdomínios utilizando múltiplas fontes OSINT (motores de busca e APIs como Netcraft, VirusTotal, etc.).
  - *Objetivo:* encontrar páginas ou servidores esquecidos/não mapeados (ex.: `dev.alvo.com`, `admin.alvo.com`).
  - *Sintaxe básica:* `sublist3r -d <domínio>`

- **Enumeração Manual com Google Dorks:**
  Uso de operadores avançados de pesquisa no Google para filtrar resultados e encontrar informação sensível ou superfícies de ataque expostas.
  - `site:ine.com` → limita a pesquisa apenas às páginas indexadas do domínio `ine.com`.
  - `site:*.ine.com` → o asterisco (`*`) funciona como wildcard para encontrar todos os subdomínios do alvo.
  - `inurl:forum` → procura por URLs que contenham a palavra `"forum"`.
  - `intitle:admin` → filtra páginas onde o título da janela/separador contenha a palavra `"admin"`.
  - `filetype:pdf` (ou `doc`, `xls`, `txt`, `bak`) → procura ficheiros com extensões específicas indexados pelo Google.
  - `cache:ine.com` → mostra a cópia guardada em cache pelo Google da página (útil se o site estiver offline ou tiver alterado o conteúdo).
  - *Exemplos de Dorks para Identificar Ficheiros Sensíveis:*
    - `inurl:auth_user_file.txt` → procura por ficheiros de utilizadores/autenticação expostos.
    - `inurl:passwd.txt` → procura por ficheiros de passwords ou definições do sistema deixados por lapso.

- **Wayback Machine (`archive.org`):** consulta do histórico visual e estrutural de um website. Útil para descobrir rotas antigas, diretórios esquecidos no servidor e vazamento de dados passados.

- **GHDB (Google Hacking Database):** repositório comunitário de Google Dorks. Serve como base de dados de pesquisas avançadas para encontrar falhas de configuração, diretórios sensíveis e credenciais expostas sem ter de criar as pesquisas do zero.

---

## 9. theHarvester e Have I Been Pwned (HIBP)

### `theHarvester` — Passive Reconnaissance & OSINT
O `theHarvester` é uma ferramenta pré-instalada no Kali Linux desenhada para a recolha massiva de informação pública (OSINT) sobre uma organização. O seu foco principal é identificar e-mails de colaboradores, subdomínios, IPs, nomes de utilizadores e URLs em múltiplos motores de busca e bases de dados públicas.

**Para que serve no Pentesting?**
- Mapeamento de Superfície de Ataque: identifica subdomínios e servidores expostos que a organização pode ter esquecido.
- Preparação para Engenharia Social / Phishing: consegue extrair e-mails e nomes reais de funcionários para criar alvos em testes de simulação de phishing.
- Pegada Digital (Footprinting): avalia o volume de dados sensíveis que o alvo deixa exposto na internet sem saber.

**Fontes de Dados (Data Sources):**
O `theHarvester` recolhe dados de dezenas de motores de busca e APIs gratuitas/pagas:
- Motores de Pesquisa: Google, Bing, DuckDuckGo, Yahoo
- Bases de Dados OSINT / Ameaças: Shodan, Censys, VirusTotal, ThreatCrowd, Hunter.io
- Plataformas Profissionais: LinkedIn

**Comandos e Sintaxe Básica:**
- Pesquisa Geral (todas as fontes gratuitas): `theHarvester -d exemplo.com -b all`

### Have I Been Pwned (HIBP) — Credential & Breach OSINT
O Have I Been Pwned (`haveibeenpwned.com`) é um serviço gratuito de inteligência de fontes abertas (OSINT) que agrega centenas de milhões de contas comprometidas em vazamentos de dados (*data breaches*) públicos e no mercado negro.

**Para que serve no Pentesting?**
- Identificação de Passwords/Hashs Vazadas: permite verificar se os e-mails da empresa alvo (descobertos com o `theHarvester`) já viram as suas credenciais expostas em breaches passadas (ex.: LinkedIn, Adobe, Canva).
- Testes de Password Reuse: permite avaliar se os utilizadores da empresa reutilizam passwords antigas em serviços corporativos (ex.: VPN, SSH, Portais Web).
- Ataques de Credential Stuffing / Password Spraying: as informações de vazamentos servem de base para construir dicionários de passwords realistas focados na empresa alvo.

**Funcionalidades Principais:**
- Pesquisa por E-mail / Domain: permite introduzir um e-mail individual ou pesquisar um domínio inteiro (usando verificação de propriedade) para listar todas as violações em que a organização esteve envolvida.
- Pwned Passwords: uma base de dados enorme com centenas de milhões de passwords em texto limpo ou hash (SHA-1) que foram expostas publicamente.
- API para Integração: pode ser integrado em scripts (Python, Bash) ou ferramentas de automação para auditar listas de e-mails em massa.

**Caso de Uso no Fluxo de Reconhecimento:**
1. Etapa 1: usar o `theHarvester` para extrair e-mails corporativos (ex.: `joao.silva@alvo.com`).
2. Etapa 2: consultar o Have I Been Pwned para verificar em que vazamentos esse e-mail apareceu.
3. Etapa 3: analisar a antiguidade do vazamento e o tipo de dados expostos (passwords em plaintext, hashes, perguntas de segurança).

**Consideração Ética / Scope:**
O HIBP serve para reconhecimento passivo e auditoria. O uso de credenciais encontradas em breaches para tentar aceder a sistemas sem autorização explícita no contrato de pentest (Rules of Engagement) é ilegal.

---

## 10. Nota sobre Enumeration
Enumeration (enumeração) é a fase em que, depois de saberes que um alvo existe, extrais informação concreta e detalhada dos seus serviços. É mais profunda do que o reconhecimento: em vez de saberes só que há uma máquina, passas a saber o que corre nela e o que se pode obter.

**O que se tenta descobrir:**
- Portas abertas e serviços, e as suas versões (por exemplo, “Apache 2.4.18”).
- Utilizadores e contas válidas.
- Partilhas de ficheiros (como as do SMB).
- Nomes de máquinas, domínios e diretórios web.
- Configurações que possam estar mal feitas.

**Onde se encaixa:**
- Recolha de informação (*information gathering*): quem é o alvo e o que se vê de fora. Pode ser passiva ou ativa.
- Enumeração: pedidos diretos aos serviços para tirar detalhes. É sempre ativa, porque interages com o alvo.
- Exploração: usar o que a enumeração revelou para aproveitar uma falha.

**Porque interessa:** a enumeração é o que decide o passo seguinte. Uma versão de software, por exemplo, pode ter uma falha conhecida, e é por aí que se escolhe o ataque.

**Ferramentas típicas (vais encontrá-las no curso):** o Nmap com deteção de versões (`nmap -sV`), o `smbclient` e o `enum4linux` para SMB, o `gobuster` para diretórios web.

