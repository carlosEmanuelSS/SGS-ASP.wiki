# Requisitos e Regras de Negócio

Este documento detalha as especificações do Sistema de Gestão Social ASP, divididas em Requisitos Funcionais (o que o sistema faz), Requisitos Não Funcionais (como o sistema se comporta) e Regras de Negócio (premissas institucionais que o software deve respeitar).

---

## 1. Requisitos Funcionais (RF)

### 1.1 Cadastro de Educandos e Famílias
* **RF01** – O sistema deve permitir o cadastro de educandos com informações pessoais.
* **RF02** – O sistema deve permitir o cadastro completo do núcleo familiar do educando.
* **RF03** – O sistema deve vincular obrigatoriamente o educando a uma família ou responsável.
* **RF04** – O sistema deve permitir o registro de informações socioassistenciais.
* **RF05** – O sistema deve permitir anexar documentos ao cadastro do educando.

### 1.2 Gestão de Atividades e Turmas
* **RF06** – O sistema deve permitir o cadastro de atividades, oficinas e cursos.
* **RF07** – O sistema deve permitir definir informações da atividade.
* **RF08** – O sistema deve permitir associar educadores e unidades às atividades.
* **RF09** – O sistema deve permitir definir limite de vagas por atividade.
* **RF10** – O sistema deve permitir vincular educandos às atividades.
* **RF11** – O sistema deve permitir a troca de atividades do educando, mantendo o histórico.

### 1.3 Controle de Frequência
* **RF12** – O sistema deve permitir o registro de presença e ausência dos educandos.
* **RF13** – O sistema deve armazenar o histórico de frequência.
* **RF14** – O sistema deve permitir que educadores registrem a frequência.

### 1.4 Histórico e Acompanhamento
* **RF15** – O sistema deve manter o histórico completo do educando.
* **RF16** – O sistema deve registrar evolução e atividades realizadas.
* **RF17** – O sistema deve registrar ocorrências e observações.
* **RF18** – O sistema deve permitir o registro de visitas e agendamentos.
* **RF19** – O sistema deve permitir anexar arquivos ao histórico.

### 1.5 Atendimentos Socioassistenciais
* **RF20** – O sistema deve permitir o registro de atendimentos.
* **RF21** – O sistema deve registrar dados do atendimento.
* **RF22** – O sistema deve permitir registrar encaminhamentos.
* **RF23** – O sistema deve permitir definir o nível de acesso do atendimento.

### 1.6 Relatórios
* **RF24** – O sistema deve gerar relatórios de frequência.
* **RF25** – O sistema deve gerar relatórios de participação.
* **RF26** – O sistema deve gerar relatórios cadastrais.
* **RF27** – O sistema deve gerar relatórios de atendimentos.
* **RF28** – O sistema deve gerar relatórios de evolução.
* **RF29** – O sistema deve permitir relatórios personalizados.
* **RF30** – O sistema deve permitir filtragem de relatórios.

### 1.7 Gestão de Usuários e Acesso
* **RF31** – O sistema deve permitir o cadastro de usuários.
* **RF32** – O sistema deve controlar acesso por perfil.
* **RF33** – O sistema deve restringir funcionalidades por nível.
* **RF34** – O sistema deve garantir a confidencialidade das informações.

### 1.8 Gestão de Doações
* **RF35** – O sistema deve permitir o cadastro de doações recebidas.
* **RF36** – O sistema deve registrar informações como tipo, data e valor/quantidade.
* **RF37** – O sistema deve permitir o cadastro de doadores.
* **RF38** – O sistema deve permitir consultar e acompanhar as doações.
* **RF39** – O sistema deve gerar relatórios de doações.

---

## 2. Requisitos Não Funcionais (RNF)

### 2.1 Segurança
* **RNF01** – Controle de acesso por meio de autenticação de usuários (login e senha).
* **RNF02** – Diferentes níveis de acesso conforme o perfil do usuário.
* **RNF03** – Garantir a confidencialidade das informações sensíveis.
* **RNF04** – Registrar logs de acesso e ações realizadas pelos usuários.
* **RNF05** – Proteger os dados contra acessos não autorizados.
* **RNF06** – Utilizar mecanismos de criptografia para proteção de dados sensíveis.

### 2.2 Desempenho
* **RNF07** – Tempo de resposta adequado nas operações de consulta e cadastro (meta: < 3 segundos).
* **RNF08** – Suportar múltiplos usuários simultâneos sem degradação significativa de desempenho.
* **RNF09** – Garantir eficiência na geração de relatórios, mesmo com grande volume de dados.

### 2.3 Usabilidade e Disponibilidade
* **RNF10** – Interface intuitiva e de fácil utilização.
* **RNF11** – Navegação simples e organizada entre as funcionalidades.
* **RNF14** – Disponibilidade para acesso 24 horas por dia, 7 dias por semana (24/7).
* **RNF15** – Estabilidade durante sua utilização, evitando falhas e indisponibilidades frequentes.

### 2.4 Conformidade Legal (LGPD)
* **RNF24** – Conformidade com a Lei Geral de Proteção de Dados (LGPD).
* **RNF25** – Garantir a proteção e privacidade dos dados pessoais dos usuários.
* **RNF26** – Permitir a rastreabilidade das operações realizadas sobre dados pessoais.
* **RNF27** – Permitir a exclusão ou anonimização de dados pessoais, quando necessário.

---

## 3. Regras de Negócio (RN)

### 3.1 Vínculos e Cadastros Base
* **RN01** – Todo educando deve estar obrigatoriamente vinculado a um núcleo familiar ou responsável.
* **RN02** – Não deve ser permitido o cadastro duplicado de educandos no sistema.
* **RN02-A** – Não deve ser permitido o cadastro duplicado de profissionais no sistema, sendo o CPF ou outro identificador único o critério de verificação.
* **RN03** – O cadastro do educando deve conter informações socioassistenciais obrigatórias.
* **RN04** – O núcleo familiar deve possuir ao menos um responsável cadastrado.

### 3.2 Atividades e Frequência
* **RN09** – Cada atividade deve possuir um educador responsável previamente cadastrado.
* **RN10** – Toda atividade deve possuir limite de vagas definido.
* **RN11** – Não deve ser permitida a inclusão de educandos em atividades que já atingiram o limite de vagas.
* **RN14** – A presença ou ausência dos educandos deve ser registrada por atividade.
* **RN16** – Os registros de frequência devem ser armazenados no histórico do educando.

### 3.3 Atendimentos e Sigilo Profissional
* **RN17** – Todo atendimento deve estar vinculado a um educando ou núcleo familiar.
* **RN19** – O atendimento deve possuir nível de acesso definido no momento do registro (público ou confidencial). A alteração do nível de acesso após o registro somente poderá ser realizada por usuários com perfil de Coordenação ou Administrador.
* **RN20** – Atendimentos classificados como confidenciais devem ser acessíveis apenas por usuários autorizados.

### 3.4 Auditoria e Rastreabilidade
* **RN21** – Todas as ações relacionadas ao educando devem ser registradas em seu histórico.
* **RN22** – O histórico do educando não deve ser excluído, garantindo rastreabilidade das informações.
* **RN23** – Alterações relevantes devem ser registradas para fins de auditoria.

### 3.5 Doações
* **RN30** – Todas as doações recebidas pela instituição devem ser registradas no sistema.
* **RN31** – Cada doação deve conter obrigatoriamente as seguintes informações: tipo, data e valor ou quantidade. O campo de origem é obrigatório quando a doação não estiver vinculada a um doador cadastrado.
* **RN35** – Não deve ser permitido o registro de doações sem o preenchimento dos campos obrigatórios.