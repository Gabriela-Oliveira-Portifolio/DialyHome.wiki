# Arquitetura
A arquitetura do sistema será monolítica modular, composta por um único sistema com separação clara entre componentes internos:

### Camada de Apresentação: 
Interfaces web responsivas para pacientes e médicos, implementadas utilizando React e Bootstrap. Esta camada será responsável pela experiência do usuário, com rotas e componentes separados para cada tipo de usuário.

### Camada de Aplicação: 
Implementa a lógica de negócios como módulos internos dentro da mesma aplicação:
* Módulo de Diálise: 
  * Gerencia registros de sessões de diálise
* Módulo de Sintomas: 
  * Processamento e armazenamento de sintomas
* Módulo de Alertas: 
  * Geração e envio de notificações
* Módulo de Comunicação: 
  * Gerencia mensagens entre pacientes e médicos
* Módulo de Análise: 
  * Processamento de dados para identificar tendências

### Camada de Dados: 
Um único banco de dados relacional (PostgreSQL) para armazenamento de todas as informações do sistema, com esquema bem definido e normalizado.


## Padrões de Arquitetura
O sistema adotará os seguintes padrões arquiteturais:

* Padrão MVC (Model-View-Controller): 
* * Separação clara entre os dados (Model), a apresentação (View) e a lógica de negócio (Controller), facilitando a manutenção do código.
* Repository Pattern: 
* * Para abstrair e encapsular o acesso aos dados, permitindo mudanças futuras na camada de persistência sem afetar a lógica de negócios.
* Service Layer: 
* * Camada de serviços que encapsula a lógica de negócios complexa, separando-a dos controladores.


## Modelos C4
[Diagrama C4 dialise peritonial](https://github.com/Gabriela-Oliveira-Portifolio/DialyHome/blob/main/C4model_dialise_peritonial.svg)


![C4model_dialise_peritonial_Nivel1_Contexto puml](https://github.com/user-attachments/assets/fa3fead6-77a3-4212-be6f-5ea26c5fb93c)


![C4model_dialise_peritonial_Nivel1_Container puml](https://github.com/user-attachments/assets/d3702ede-f1ac-4205-9185-bb0b7d40050a)


![C4model_dialise_peritonial_Nivel1_Componentes (Backend) puml](https://github.com/user-attachments/assets/adde912a-7191-4845-9f02-d967a65d4e35)


![Fluxos_Criticos](https://github.com/user-attachments/assets/a7629e4d-451e-4598-a9b4-1baffffbee8b)


📚 Legenda Estratégica
Camadas Arquiteturais
Web: React + Bootstrap (Componentes reutilizáveis)
API: Express + Services (Módulos funcionais)
Dados: PostgreSQL + Sequelize (Modelagem relacional)

Padrões Chave
MVC para separação de responsabilidades
Repository Pattern para isolamento da persistência
Service Layer para encapsular regras de negócio


