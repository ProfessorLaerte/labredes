# ENE0011 - Laboratório de Redes

- **Instituição:** Universidade de Brasília (UnB)
- **Departamento:** Departamento de Engenharia Elétrica (ENE)
- **Curso:** Engenharia de Redes de Comunicação
- **Disciplina:** ENE0011 - Laboratório de Redes
- **Professor responsável:** Prof. Dr. Laerte Peotta de Melo

---

## 1. Equipe de Monitoria 2026/02

Monitores da disciplina Laboratório de Redes:

- Beatriz Silva Nascimento
- Melissa Aragão Leite
- Pedro Corrêa Demétrio

---

## 2. Apresentação

A disciplina **ENE0011 - Laboratório de Redes** tem como objetivo proporcionar aos alunos experiências práticas relacionadas aos conceitos fundamentais de redes de computadores, protocolos de comunicação e dispositivos de interconexão.

Ao longo do curso, os estudantes irão configurar, analisar e testar redes de computadores utilizando equipamentos reais e ambientes de simulação, consolidando os conhecimentos teóricos adquiridos em disciplinas correlatas.

Este repositório reúne os **roteiros de laboratório**, **materiais de apoio** e **instruções práticas** necessárias para a execução das atividades.

---

## 3. Objetivos da Disciplina

- Compreender o funcionamento de dispositivos de rede (hubs, switches, roteadores);
- Configurar e operar roteadores e switches, com ênfase em equipamentos Cisco;
- Analisar protocolos de comunicação nas camadas de rede e transporte;
- Interpretar informações operacionais e de diagnóstico de equipamentos de rede;
- Desenvolver raciocínio prático para identificação e resolução de problemas em redes;
- Aplicar boas práticas de segurança em dispositivos de rede (senhas seguras, acesso remoto via *Secure Shell* - SSH, *hardening* de camada 2).

---

## 4. Organização do Repositório

A estrutura do repositório segue o padrão abaixo:

- `laboratorios/` - Roteiros dos experimentos práticos (dispositivos de rede, segurança, *Virtual Local Area Networks* - VLANs, *Variable Length Subnet Mask* - VLSM, redundância, *troubleshooting* e serviços de infraestrutura *Dynamic Host Configuration Protocol* - DHCP e *Domain Name System* - DNS).
  - `topologias/` - Arquivos de simulação e topologias do Cisco Packet Tracer (`.pkt`).
- `images/` - Diagramas técnicos e ilustrações esquemáticas das práticas de laboratório.

Cada laboratório possui um roteiro próprio, com cabeçalho institucional, tema e pré-requisito (quando houver), contendo:
- Objetivo do experimento;
- Fundamentação teórica;
- Topologia e cenário (diagrama e tabela de endereçamento);
- Roteiro prático, com comandos comentados (nos Experimentos 09 a 11, cenário, requisitos e testes de aceite);
- Verificação e testes, com diagnóstico de falhas;
- Questões para análise;
- Critérios de avaliação (rubrica somando 10,0 pontos);
- Entregáveis e conclusão.

---

## 5. Laboratórios Práticos

### 5.1 Laboratórios de Redes Locais

| Laboratório | Tema | Roteiro | Packet Tracer |
|:------------:|:------|:-------:|:-------------:|
| **01** | Introdução aos Dispositivos de Redes | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/01) | - |
| **02** | Configurar Senhas Seguras e SSH | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/02) | - |
| **03** | Configurar Sub-redes com VLSM | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/03) | [Baixar Arquivo](./laboratorios/topologias/experimento_03_nao_configurado.pkt) |
| **04** | VLAN e Roteamento Estático | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/04) | [Baixar Arquivo](./laboratorios/topologias/experimento_04_nao_configurado.pkt) |
| **05** | Topologia Redundante com VLANs, EtherChannel, Roteamento Inter-VLAN, DHCP Snooping e *Dynamic ARP Inspection* (DAI) | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/05) | [Baixar Arquivo](./laboratorios/topologias/experimento_05_nao_configurado.pkt) |
| **06** | Desafio de Resolução de Problemas (Troubleshooting) | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/06) | [Baixar Arquivo](./laboratorios/topologias/experimento_06_nao_resolvido.pkt) |

### 5.2 Laboratórios de Serviços de Rede

| Laboratório | Tema | Roteiro | Ambiente / Simulador |
|:------------:|:------|:-------:|:--------------------:|
| **07** | Configuração e Análise do Protocolo DHCP | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/07) | PNetLab (Linux) |
| **08** | Configuração e Análise do Serviço DNS | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/08) | PNetLab (Linux) |

### 5.3 Laboratórios Integradores com Equipamentos Físicos

| Laboratório | Tema | Roteiro | Ambiente / Equipamentos |
|:------------:|:------|:-------:|:-----------------------:|
| **09** | Filial Isolada: VLANs, Roteamento Inter-VLAN, DHCP e Acesso Seguro em Equipamentos Físicos | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/09) | Cisco 2960-24TT e 1921 |
| **10** | A Filial Cresce: Expansão, DHCP Snooping, DAI e Diagnóstico de Falhas Provocadas | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/10) | Cisco 2960-24TT e 1921 |
| **11** | Interligação de Filiais com Roteamento Estático | [Acessar](https://professorlaerte.github.io/labredes/labs/#/lab/11) | Cisco 2960-24TT, 1921 e 1941 |

### 5.4 Simuladores Complementares

O hub [**Simul-Net**](https://peotta.github.io/Simul-Net/) reúne simuladores visuais que mostram, passo a passo, o funcionamento de protocolos. Os módulos de apoio aos laboratórios são:

<p align="center">
  <a href="https://peotta.github.io/Simul-Net/">
    <img src="images/simul-net.png" alt="Simul-Net: simuladores visuais de redes e protocolos seguros, passo a passo, no navegador (UnB)" width="480">
  </a>
</p>

| Simulador | Laboratórios de apoio |
|:----------|:---------------------:|
| [SSH](https://peotta.github.io/Simul-Net/#/sim/ssh) | 02, 09 |
| [DHCP (DORA)](https://peotta.github.io/Simul-Net/#/sim/dhcp) | 05, 07, 09, 10 |
| [ARP](https://peotta.github.io/Simul-Net/#/sim/arp) | 05, 10 |
| [ICMP (*Internet Control Message Protocol*: ping e traceroute)](https://peotta.github.io/Simul-Net/#/sim/icmp) | 11 |

### 5.5 Cronograma do Semestre 2027/1

Período letivo: 15 de março a 16 de julho de 2027 (100 dias letivos). As aulas ocorrem às sextas-feiras, exceto na Sexta-feira Santa (26/03/2027). A partir do Laboratório 07, cada laboratório ocupa duas aulas: uma de **teoria**, com a fundamentação do tema, e outra de **prática**, com a execução do roteiro.

| Aula | Data | Atividade | Laboratório |
|:----:|:----:|:----------|:-----------:|
| 01 | 19/03/2027 | Prática | 01 |
| 02 | 02/04/2027 | Prática | 02 |
| 03 | 09/04/2027 | Prática | 03 |
| 04 | 16/04/2027 | Prática | 04 |
| 05 | 23/04/2027 | Prática | 05 |
| 06 | 30/04/2027 | Prática | 06 |
| 07 | 07/05/2027 | Teoria | 07 |
| 08 | 14/05/2027 | Prática | 07 |
| 09 | 21/05/2027 | Teoria | 08 |
| 10 | 28/05/2027 | Prática | 08 |
| 11 | 04/06/2027 | Teoria | 09 |
| 12 | 11/06/2027 | Prática | 09 |
| 13 | 18/06/2027 | Teoria | 10 |
| 14 | 25/06/2027 | Prática | 10 |
| 15 | 02/07/2027 | Teoria | 11 |
| 16 | 09/07/2027 | Prática | 11 |

A sexta-feira 16/07/2027 fica reservada para reposição, tutoria e recuperação de atividades. O cronograma pode ser ajustado conforme o calendário acadêmico oficial e as necessidades da turma.

---

## 6. Metodologia

As atividades laboratoriais serão desenvolvidas de forma **prática e supervisionada**, envolvendo:
- Configuração direta de equipamentos;
- Análise de saídas de comandos;
- Observação do comportamento da rede;
- Registro técnico dos comandos e evidências.

Nos Experimentos 01 a 06, cada laboratório ocupa uma aula. A partir do Experimento 07, cada laboratório ocupa duas aulas, uma teórica e outra prática.

O aluno deve seguir rigorosamente os roteiros e registrar os resultados conforme solicitado.

---

## 7. Avaliação

A avaliação da disciplina é feita **exclusivamente pela entrega dos laboratórios**. Cada um dos 11 laboratórios recebe nota de 0,0 a 10,0 pontos, conforme a rubrica do respectivo roteiro, com os seguintes pesos:

| Laboratórios | Modalidade | Peso na nota final |
|:------------:|:-----------|:------------------:|
| 01 a 08 | Individual | 7,0 pontos |
| 09 a 11 | Em grupo (um relatório por grupo) | 3,0 pontos |

A **Nota Final** é calculada por:

$$\text{Nota Final} = 0{,}7 \times \overline{N}_{01\text{--}08} + 0{,}3 \times \overline{N}_{09\text{--}11}$$

em que $\overline{N}$ é a média aritmética das notas (0,0 a 10,0) dos laboratórios indicados. Assim, cada laboratório individual contribui com até 0,875 ponto e cada laboratório em grupo com até 1,0 ponto. É aprovado o estudante com Nota Final igual ou superior a 5,0 e frequência igual ou superior a 75%.

Cada laboratório é avaliado com base em:
- Execução correta, verificada pelos testes de aceite e de conectividade;
- Qualidade dos relatórios técnicos e respostas às questões de análise;
- Cumprimento dos prazos de entrega estabelecidos (regras na seção seguinte).

### Prazos de entrega dos relatórios

- **Entrega pelo Microsoft Teams** até as 23h59 do dia da aula seguinte.
- **Atraso:** desconto de 10% por dia, até 50%, por no máximo 7 dias. Depois disso, nota zero. **Não será aceito trabalho após 7 dias de atraso.**
- **Nenhum relatório é aceito após 12/07/2027.**

---

## 8. Requisitos

- Conhecimentos básicos de arquitetura TCP/IP;
- Familiaridade com o ambiente de simulação Cisco Packet Tracer e PNetLab;
- Noções de comandos básicos em sistemas Linux;
- Atenção às normas de segurança e integridade do laboratório.

---

## 9. Bibliografia e Documentos Normativos

### 9.1 Bibliografia Básica

- **KUROSE, James F.; ROSS, Keith W.** Redes de computadores e a Internet: uma abordagem top-down. 8. ed. Porto Alegre: Pearson/Bookman, 2021.
- **LAMMLE, Todd.** Cisco CCNA Routing and Switching Complete Study Guide. 2. ed. Indianapolis: Sybex, 2016.
- **ODOM, Wendell.** CCNA 200-301 Official Cert Guide, Volume 1. Indianapolis: Cisco Press, 2020.

### 9.2 Bibliografia Complementar

- **COMER, Douglas E.** Interligação de redes com TCP/IP: princípios, protocolos e arquitetura. 5. ed. Rio de Janeiro: Elsevier, 2006.
- **FOROUZAN, Behrouz A.** Comunicação de dados e redes de computadores. 4. ed. São Paulo: McGraw-Hill, 2008.
- **TANENBAUM, Andrew S.; WETHERALL, David J.** Redes de computadores. 5. ed. São Paulo: Pearson, 2011.

### 9.3 Documentos Normativos e Técnicos

- **DROMS, Ralph.** Dynamic Host Configuration Protocol. [**RFC 2131**](https://datatracker.ietf.org/doc/html/rfc2131). Bucknell University, 1997.
- **MOCKAPETRIS, Paul.** Domain names - implementation and specification. [**RFC 1035**](https://datatracker.ietf.org/doc/html/rfc1035). ISI, 1987.
- **IEEE 802.1Q.** IEEE Standard for Local and metropolitan area networks - Bridges and Bridged Networks. IEEE, 2018.

---

## 10. Observações Importantes

- Os arquivos `.pkt` disponíveis na pasta `laboratorios/topologias/` devem ser abertos utilizando a versão recomendada do Cisco Packet Tracer.
- As evidências de execução (telas de teste de conectividade, tabelas de roteamento e saídas da CLI) devem ser anexadas aos relatórios de cada prática (individuais nos Experimentos 01 a 08, conforme o roteiro; um único relatório por grupo nos Experimentos 09 a 11).

---

## 11. Uso de Inteligência Artificial

Em conformidade com a Política de Integridade Acadêmica e Uso Responsável da Inteligência Artificial da Faculdade de Tecnologia (FT/UnB), aprovada pelo Conselho da FT em 30/09/2026, e com a Resolução CNE/CP nº 1/2026, estabelecem-se as seguintes diretrizes:

### 11.1 Declaração Docente
Declara-se que este material didático foi elaborado com apoio de ferramentas de inteligência artificial generativa (Claude, ChatGPT e Gemini), sob estrita supervisão, revisão técnica e responsabilidade do professor responsável.

### 11.2 Diretrizes para os Estudantes
- **Regime Geral da Disciplina:** O uso de ferramentas de IA generativa é **permitido** como instrumento de apoio ao aprendizado em todas as atividades laboratoriais (pesquisa conceitual de RFCs, esclarecimento de sintaxe de comandos, interpretação de saídas e suporte à redação técnica dos relatórios).
- **Declaração de Uso de IA Generativa:** Quando houver influência relevante da IA sobre o conteúdo, a metodologia, a programação, a análise, a interpretação, os resultados ou as conclusões de uma entrega, o estudante deve incluir a Declaração de Uso de IA Generativa no relatório.
- **Atividades com Restrição ou Vedação:** Nenhuma atividade laboratorial possui restrição ou vedação específica.
- **Provas e Avaliações Individuais:** O uso de IA é **vedado**, salvo indicação expressa no enunciado.
- **Responsabilidade Acadêmica:** O estudante é o único responsável pela exatidão técnica, autoria e originalidade de suas entregas. Todas as configurações práticas, comandos executados e capturas de telas e comandos devem ser obrigatoriamente produzidos pelo estudante.
- **Condutas Vedadas:**
  - Fabricar, adulterar ou simular saídas de comandos, capturas de telas e comandos ou evidências de laboratório;
  - Apresentar análises e conclusões elaboradas com o uso de IA sem reflexão, revisão ou contribuição intelectual própria;
  - Inserir dados sensíveis, credenciais de acesso ou informações confidenciais em plataformas públicas de IA.

### 11.3 Garantias Institucionais
- **Sem perfilização e monitoramento:** não são utilizados reconhecimento de emoções, *proctoring* ou perfilização de estudantes (Resolução CNE/CP nº 1/2026, art. 41).
- **Resolução completa:** Diretrizes para a Utilização da Inteligência Artificial – IA na Educação Brasileira, em todos os níveis, etapas e modalidades de ensino. [acesse a resolução](https://www.gov.br/mec/pt-br/cne/2026/novembro-2026/rcp001_26.pdf)
