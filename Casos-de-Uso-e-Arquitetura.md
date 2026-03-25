# Casos de Uso e Arquitetura

Este documento descreve as interações entre os usuários e o Sistema de Gestão Social ASP, detalhando os perfis de acesso, os fluxos de uso e os indicadores de sucesso esperados para o projeto.

---

## 1. Atores do Sistema
Os perfis de acesso foram desenhados para garantir a segurança e a segregação de funções dentro da plataforma:

* **Administrador:** Responsável pela gestão completa do sistema, incluindo cadastro de usuários, controle de acessos e configurações gerais.
* **Secretaria:** Responsável pelo cadastro de educandos, famílias, atividades, matrículas e registro de doações.
* **Educador:** Responsável pelo registro de frequência e acompanhamento dos educandos nas atividades.
* **Coordenação:** Responsável pelo acompanhamento geral das atividades e análise de relatórios gerenciais.
* **Equipe Técnica:** Responsável pelo registro de atendimentos socioassistenciais e acompanhamento dos educandos (incluindo a gestão de acessos confidenciais).

---

## 2. Diagrama de Casos de Uso (UML)

*(Nota: O diagrama UML visualizando as interações dos atores com o sistema está disponível nos arquivos originais de modelagem da equipe).*

![Diagrama de Casos de Uso](Insira-o-link-da-sua-imagem-aqui-depois)

---

## 3. Descrição dos Casos de Uso (Fluxos)

| UC | Nome | Ator | Fluxo Principal | Fluxo Alternativo |
|---|---|---|---|---|
| **UC01** | Cadastrar Educando | Secretaria | Informar dados, vincular família, salvar | Educando já cadastrado: mostrar aviso e permitir atualização |
| **UC02** | Cadastrar Família | Secretaria | Informar dados do responsável, adicionar membros, salvar | Dados incompletos: notificar usuário e bloquear salvamento |
| **UC03** | Cadastrar Profissional | Admin / Secretaria | Informar dados, definir função e status, salvar | Profissional já cadastrado: permitir atualização |
| **UC04** | Cadastrar Atividade | Sec. / Coord. | Informar dados, definir horários, vagas, associar educador | Educador não cadastrado: exibir aviso |
| **UC05** | Vincular Educando à Ativ. | Secretaria | Selecionar educando, atividade, verificar vaga, confirmar | Sem vaga: impedir vínculo e registrar notificação |
| **UC06** | Registrar Frequência | Educador | Selecionar atividade, visualizar lista, registrar presença, salvar | Ausência não justificada: registrar observação |
| **UC07** | Registrar Atendimento | Equipe Técnica | Selecionar educando/família, informar dados, definir acesso, salvar | Falha ao salvar: registrar log e notificar usuário |
| **UC08** | Consultar Histórico | Ed. / Coord. / Eq. Téc. | Buscar educando, visualizar histórico, analisar | Educando não encontrado: exibir alerta |
| **UC09** | Gerar Relatórios | Coord. / Admin | Selecionar tipo, definir filtros, gerar relatório | Dados insuficientes: gerar relatório parcial e notificar |
| **UC10** | Gerenciar Usuários | Administrador | Cadastrar usuário, definir perfil, salvar | Perfil inválido: bloquear ação e notificar |
| **UC11** | Registrar Doação | Sec. / Admin | Informar dados da doação, vincular doador, salvar | Dados incompletos: exibir aviso e bloquear salvamento |
| **UC12** | Consultar Doações | Coord. / Admin | Acessar módulo, aplicar filtros, visualizar resultados | Sem resultados: exibir mensagem “Nenhum registro encontrado” |

---

## 4. Indicadores de Sucesso (KPIs)
Para garantir a efetividade da implementação do sistema e a mitigação dos "Silos de Dados" mapeados na fase de descoberta, foram estabelecidos os seguintes indicadores de qualidade e desempenho:

* 📉 **Redução de tempo de emissão de relatórios:** ≥ 50%
* 📉 **Redução de inconsistências de dados:** ≥ 80%
* 📈 **Percentual de frequência registrada corretamente:** ≥ 95%
* 🟢 **Disponibilidade do sistema:** 99,5% uptime