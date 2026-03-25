# Personas e Empatia

A etapa de Empatia do Design Thinking foi fundamental para compreendermos as reais necessidades dos usuários do **Sistema de Gestão Social ASP**. Mapeamos todas as partes interessadas e criamos personas para guiar o desenvolvimento das funcionalidades, garantindo que a tecnologia resolva os problemas do dia a dia da instituição.

## 1. Mapeamento de Stakeholders (Partes Interessadas)
Mapeamos todos os envolvidos direta ou indiretamente com a solução para garantir que o sistema atenda a todas as necessidades arquiteturais e de negócio:

**Stakeholders Internos (Usuários do Sistema):**
* **Analista de TI (Administrador):** Responsável por manter o sistema no ar, gerenciar permissões, garantir a segurança da informação e dar suporte à equipe.
* **Secretaria e Equipe Técnica (Assistentes Sociais/Psicólogos):** Responsáveis por realizar matrículas, registrar o núcleo familiar, registrar atendimentos (públicos e confidenciais) e gerar os relatórios de prestação de contas.
* **Educadores Sociais (Instrutores de Oficinas):** Usuários da ponta que utilizarão o sistema diariamente para realizar o controle de presença e justificar faltas de suas respectivas turmas.
* **Coordenação / Diretoria:** Consomem os dados do sistema (Dashboards) para tomar decisões estratégicas e acompanhar o número de atendidos e vagas disponíveis.

**Stakeholders Externos (Impactados pelo Sistema):**
* **Educandos (Crianças e Adolescentes):** Beneficiários diretos que terão seu histórico, frequência e evolução devidamente acompanhados.
* **Famílias / Responsáveis:** O núcleo familiar que é assistido pela ONG e cujos dados socioeconômicos precisam ser mantidos em sigilo e segurança.
* **Órgãos Financiadores e Parceiros:** Entidades governamentais ou privadas que recebem os relatórios gerados pelo sistema para a manutenção dos recursos e doações.

---

## 2. Personas do Projeto

### Persona 1: Sérgio, o Analista de TI (Administrador do Sistema)
* **Perfil:** Trabalha na Ação Social do Planalto há mais de 5 anos. É o responsável técnico por garantir que a rede, os servidores e a segurança da informação da ONG funcionem perfeitamente.
* **Necessidades e Objetivos:** Deseja uma solução tecnológica integrada, estável e que permita personalização para a realidade da instituição. Precisa que o sistema automatize a geração de relatórios para otimizar o tempo da equipe.
* **Dores/Frustrações:** Sente-se frustrado com as falhas operacionais e o suporte ineficiente do sistema atual (Bússola Social). Sofre com o retrabalho gerado pela necessidade de cruzar dados fragmentados que ficam divididos entre o sistema, planilhas eletrônicas e o Trello.

### Persona 2: Ana, a Assistente Social (Equipe Técnica / Secretaria)
* **Perfil:** Profissional que atua diretamente no acolhimento das famílias e dos educandos, realizando matrículas, visitas domiciliares e acompanhamentos.
* **Necessidades e Objetivos:** Precisa registrar atendimentos de forma rápida, mantendo o histórico familiar unificado e garantindo o sigilo rigoroso das informações quando os atendimentos são confidenciais.
* **Dores/Frustrações:** Perde muitas horas de trabalho tentando consolidar dados para gerar os relatórios de prestação de contas exigidos por financiadores. O sistema atual não se adapta bem aos fluxos específicos do seu trabalho social.

### Persona 3: Carlos, o Educador Social (Instrutor de Oficina)
* **Perfil:** Profissional responsável por ministrar diretamente as atividades esportivas, culturais ou educacionais para os jovens da ASP.
* **Necessidades e Objetivos:** Precisa de uma ferramenta simples, rápida e sem burocracia para visualizar a lista da sua turma, realizar o registro diário de presença/ausência e justificar faltas.
* **Dores/Frustrações:** Passa muito tempo lidando com burocracias de preenchimento, o que tira o foco do seu trabalho principal: acompanhar a evolução, o comportamento e o desenvolvimento socioeducativo das crianças.

---

## 3. Brainstorming: "How Might We?" (Como poderíamos?)
Utilizando a abordagem de ideação, transformamos as principais dores levantadas nas entrevistas em perguntas que guiaram a criação das nossas funcionalidades de software:

* **HMW 1:** Como poderíamos automatizar a consolidação de dados e a geração de relatórios de prestação de contas, para que a equipe técnica deixe de fazer trabalho manual e ganhe tempo para focar no atendimento direto às famílias?
* **HMW 2:** Como poderíamos facilitar e agilizar o registro diário de presença nas oficinas, para que os educadores não percam tempo com burocracias de preenchimento de listas de papel ou planilhas?
* **HMW 3:** Como poderíamos garantir que o histórico do educando, as atividades e os dados do núcleo familiar estejam conectados de forma lógica em um único banco de dados, para evitar informações fragmentadas e retrabalho para a equipe de TI?
* **HMW 4:** Como poderíamos garantir a segurança e o sigilo dos dados das famílias, permitindo que os atendimentos psicológicos ou sociais mais sensíveis sejam visualizados apenas pelas pessoas autorizadas?


