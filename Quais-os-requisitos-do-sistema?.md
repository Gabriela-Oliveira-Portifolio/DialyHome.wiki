# Requisitos de Software
## Requisitos Funcionais (RF)

### Módulo de Pacientes

* RF01: O sistema deve possibilitar o registro diário dos parâmetros de diálise (pressão arterial, drenagem inicial, UF total, tempo de permanência, glicose, dextrose)
* RF02: O sistema deve permitir o registro de sintomas durante o tratamento
* RF03: O sistema deve enviar lembretes via e-mail sobre horários de medicação e sessões de diálise
* RF04: O sistema deve exibir histórico de tratamento com gráficos e tendências dos parâmetros
* RF05: O sistema deve permitir a comunicação com o médico responsável - Em analise
* RF06: O sistema deve permitir o upload de documentos e exames relacionados ao tratamento - Em analise


### Módulo de Médicos

* RF07: O sistema deve exibir um painel de controle com dados de todos os pacientes vinculados
* RF08: O sistema deve permitir configuração de alertas via e-mail para parâmetros fora da normalidade
* RF09: O sistema deve gerar relatórios de evolução do tratamento por paciente
* RF10: O sistema deve destacar divergências e situações de risco nos valores registrados
* RF11: O sistema deve permitir o envio de recomendações personalizadas aos pacientes


### Módulo Administrativo

* RF12: O sistema deve permitir o gerenciamento de usuários e permissões
* RF13: O sistema deve possibilitar a auditoria de acessos e modificações
* RF14: O sistema deve realizar backup automático dos dados
* RF15: O sistema deve gerar estatísticas de uso e relatórios de desempenho
* RF16: O sistema deve permitir o cadastro de pacientes com informações pessoais e clínicas
* RF17: O sistema deve permitir o cadastro de médicos e vinculação com seus pacientes




## Requisitos Não-Funcionais (RNF)

### Usabilidade
* RNF01: O sistema deve possuir interface intuitiva e acessível para usuários idosos ou com limitações
* RNF02: O sistema deve ser responsivo para uso em dispositivos móveis e desktop
* RNF03: O sistema deve oferecer orientações contextuais para auxiliar no uso das funcionalidades


### Segurança
* RNF04: O sistema deve criptografar todos os dados pessoais e clínicos dos pacientes
* RNF05: O sistema deve estar em conformidade com a LGPD e outras regulamentações de saúde - Em analise
* RNF06: O sistema deve realizar logout automático após período de inatividade


### Desempenho
* RNF07: O sistema deve ter tempo de resposta inferior a 2 segundos para operações comuns
* RNF08: O sistema deve suportar múltiplos acessos simultâneos sem degradação do desempenho
* RNF09: O sistema deve estar disponível 24/7

### Manutenibilidade

* RNF12: O sistema deve permitir atualizações sem interromper o serviço
* RNF11: O sistema deve possuir documentação técnica completa



