# Requisitos de Software
## Requisitos Funcionais (RF)

### Módulo de Pacientes
* RF01: O sistema deve possibilitar o registro diário dos parâmetros de diálise (pressão arterial, drenagem inicial, UF total, tempo de permanência, glicose, dextrose)
* RF02: O sistema deve permitir o registro de sintomas durante o tratamento
* RF03: O sistema deve enviar lembretes via e-mail sobre horários de medicação e sessões de diálise
* RF04: O sistema deve permitir o cadastro de informações sobre os remédios utilizados (nome, horário, frequência)
* RF05: O sistema deve exibir histórico de tratamento com gráficos e tendências dos parâmetros
* RF06: O sistema deve permitir a comunicação com o médico responsável via chat
* RF07: O sistema deve permitir o upload de documentos e exames relacionados ao tratamento para visualização do médico

### Módulo de Médicos
* RF08: O sistema deve exibir um painel de controle com dados de todos os pacientes vinculados a ele
* RF09: O sistema deve enviar ao médico alertas via email para acontecimentos fora da normalidade com os pacientes
* RF10: O sistema deve gerar relatórios do tratamento do paciente (deve ser possível gerar um relatório por paciente e um relatório geral)
* RF11: O sistema deve destacar divergências e situações de risco nos valores registrados
* RF12: O sistema deve permitir o envio de recomendações personalizadas aos pacientes conforme o médico preferir

### Módulo Administrativo
* RF13: O sistema deve permitir o gerenciamento de usuários e permissões
* RF14: O sistema deve permitir o vinculamento do médico com o paciente
* RF15: O sistema deve possibilitar a auditoria de acessos e modificações
* RF16: O sistema deve realizar backup automático dos dados
* RF17: O sistema deve gerar estatísticas de uso e relatórios de desempenho
* RF18: O sistema deve permitir o cadastro de pacientes com informações pessoais e clínicas
* RF19: O sistema deve permitir o cadastro de médicos e seus locais de atendimento


## Requisitos Não-Funcionais (RNF)

### Usabilidade
* RNF01: O sistema deve possuir interface intuitiva e acessível para usuários idosos.
* RNF02: O sistema deve ser responsivo para uso em dispositivos móveis e desktop.
* RNF03: O sistema deve oferecer orientações contextuais para auxiliar no uso das funcionalidades.

### Segurança
* RNF04: O sistema deve criptografar todos os dados pessoais e clínicos dos pacientes.
* RNF05: O sistema deve estar em conformidade com a LGPD.

### Desempenho
* RNF06: O sistema deve ter tempo de resposta inferior a 2 segundos para operações comuns.
* RNF07: O sistema deve suportar múltiplos acessos simultâneos sem degradação do desempenho.
* RNF08: O sistema deve estar disponível 24/7.

### Manutenibilidade
* RNF09: O sistema deve permitir atualizações sem interromper o serviço.
* RNF10: O sistema deve possuir documentação técnica completa.

### Escalabilidade
* RNF11: O sistema deve ser escalável horizontalmente para atender ao crescimento do número de usuários e volume de dados sem perda de desempenho.

### Confiabilidade
* RNF12: O sistema deve registrar logs de erros e falhas para auditoria e análise posterior.

### Portabilidade
* RNF13: O sistema deve ser compatível com os principais navegadores modernos (Chrome, Firefox, Safari, Edge).
* RNF14: O sistema deve poder ser executado em diferentes sistemas operacionais, como Windows, macOS e Linux.

### Auditabilidade
* RNF15: O sistema deve manter histórico de alterações em dados sensíveis, com identificação do usuário responsável.



