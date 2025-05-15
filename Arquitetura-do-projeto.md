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
### Nivel1 - Contexto
![C4model_dialise_peritonial_Nivel1_Contexto puml](https://github.com/user-attachments/assets/8a1f485e-d8ff-445b-8175-bac8cfaa955c)
### Nivel2 - Containers
![C4model_dialise_peritonial_Nivel1_Container puml](https://github.com/user-attachments/assets/a1a6cdec-454b-4b2b-b3f7-b4f7a8a8ddf4)
### Nivel3 - Componentes
![C4model_dialise_peritonial_Nivel1_Componentes (Backend) puml](https://github.com/user-attachments/assets/dce90fab-a3a1-4809-8226-48cf4552454b)
### Fluxo Critico
![Fluxos_Criticos](https://github.com/user-attachments/assets/b59dffe6-95aa-489c-bcce-6be0d7ee1194)




## Legenda Estratégica:
## Camadas Arquiteturais
* Web: React + Bootstrap (Componentes reutilizáveis)
* API: Express + Services (Módulos funcionais)
* Dados: PostgreSQL + Sequelize (Modelagem relacional)

### Padrões Chave
* MVC para separação de responsabilidades
* Repository Pattern para isolamento da persistência
* Service Layer para encapsular regras de negócio


