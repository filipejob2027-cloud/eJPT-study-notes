# Introduction to Information Gathering (Active & Passive Recon)

## 1. Introduction to Information Gathering

**Information gathering** é o primeiro passo de qualquer teste de intrusão e consiste em recolher o máximo de informação útil sobre um alvo (indivíduo, empresa, website ou sistema) antes de avançar para fases seguintes. Quanto mais contexto tiveres no início, mais eficazes serão as etapas seguintes.

Divide-se em dois tipos principais:
* **Passive information gathering:** recolher informação sem interagir diretamente com os sistemas do alvo.
* **Active information gathering:** recolher informação interagindo diretamente com o alvo (exige sempre autorização).

O que se costuma procurar em cada abordagem:
* **No reconhecimento passivo:** endereços IP e informação DNS, nomes de domínio e dados de registo/propriedade, e-mails e perfis públicos, tecnologias web e subdomínios.
* **No reconhecimento ativo:** portas abertas nos sistemas alvo, detalhes da infraestrutura interna e enumeração direta de informação a partir dos sistemas.

---

## 2. Target Scoping

**Target scoping** é definir exatamente que sistemas, redes ou aplicações tens autorização para testar. Num pentest não se testa "tudo o que aparece" — testa-se apenas o que está explicitamente autorizado, respondendo à pergunta: *o que estou autorizado a recolher sobre este alvo?*

Tipos de alvos mais comuns:
* **Domínios:** domínio principal e possíveis subdomínios (ex.: `mail.exemplo.com`, `admin.exemplo.com`).
* **IPs ou gamas de rede:** um único IP (ex.: `192.168.1.10`) ou uma sub-rede (ex.: `192.168.1.0/24`), muito comum em ambientes internos ou de laboratório.
* **Aplicações:** uma aplicação web específica, portal de login ou API, focando apenas na aplicação e não necessariamente no servidor inteiro.

Diferença essencial:
* **In-Scope:** ativos onde tens autorização para recolher informação, fazer scan e enumerar.
* **Out-of-Scope:** ativos onde não podes interagir (ex.: serviços de terceiros, domínios externos fora do scope ou sistemas de outras organizações).

Sem um bom scope, arriscas-te a fazer scans a hosts irrelevantes, falhar o alvo real ou ficar com resultados cheios de ruído.

---

## 3. Passive Info vs Active Info

* **Reconhecimento Passivo:** não faz ligação direta aos servidores do alvo, tem baixo risco de deteção e costuma ser feito primeiro. Exemplos: dados de registo de domínio, registos DNS, conteúdo público do site, resultados em motores de busca e e-mails públicos.
* **Reconhecimento Ativo:** envia tráfego direto para o alvo, tem maior visibilidade e costuma vir depois do reconhecimento passivo. Exemplos: hosts ativos, portas abertas, serviços em execução e respostas de rede.

Regra base: **começar sempre pelo reconhecimento passivo antes de avançar para o reconhecimento ativo**, com o objetivo de construir um mapa do alvo (domínios/subdomínios, IPs, infraestrutura de alojamento, tecnologias/serviços, portas abertas e informação exposta publicamente).

---

## 4. Estratégia de Reconhecimento (Recon Strat)

**STEP 1: Definir o alvo**
* Identificar o domínio, endereços de IP ou *network range* (rede)
* Confirmar o que está dentro do *scope*

**STEP 2: Reconhecimento passivo**
* Recolher informação pública
* Construir uma ideia inicial do alvo
* Identificar potenciais superfícies de ataque

**STEP 3: Reconhecimento ativo**
* Descobrir *live hosts*
* Identificar portas abertas (*open ports*)
* Detetar serviços expostos

**STEP 4: Documentar e organizar a minha pesquisa (fazer um relatório)**
* Gravar domínios, IPs e portas
* Preparar a informação para enumerar (*enumeration*)
* Evitar repetir o trabalho depois

### Erros Comuns de Principiantes
* Iniciar varrimentos sem definir o âmbito
* Ignorar o reconhecimento passivo
* Varrer tudo em vez de alvos relevantes
* Não documentar os resultados
* Confiar nos resultados das ferramentas sem verificação
* Evitar estes erros poupará tempo e melhorará a precisão

### Key Takeaways
* A definição do âmbito do alvo determina o que é permitido testar
* O reconhecimento passivo vem antes do reconhecimento ativo
* O reconhecimento consiste em recolher dados significativos
* Uma abordagem estruturada melhora os resultados e a eficiência
