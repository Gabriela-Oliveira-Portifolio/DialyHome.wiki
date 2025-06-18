Título do Projeto: Sistema Web para controle de informações geradas pela Dialise Peritoneal Domiciliar.

Nome do Estudante: Gabriela Constante de Oliveira.

Curso: Engenharia de Software.

# Resumo
Este documento apresenta o DialyHome, uma aplicação web desenvolvida para otimizar o monitoramento e o controle do tratamento de diálise peritoneal domiciliar. O sistema visa capacitar pacientes com insuficiência renal crônica a registrar seus dados clínicos de forma estruturada, enquanto oferece aos profissionais de saúde uma plataforma integrada para acompanhamento ágil e proativo, melhorando a gestão do tratamento e a qualidade de vida dos usuários.

# 1. Introdução
## Contexto: 
A insuficiência renal crônica (IRC) representa um desafio global de saúde pública, afetando milhões de indivíduos e demandando acompanhamento contínuo e rigoroso. A diálise peritoneal (DP) domiciliar emerge como uma modalidade de tratamento que confere maior autonomia aos pacientes, permitindo a realização do procedimento em seu ambiente residencial. Contudo, essa autonomia acarreta a necessidade crítica de monitoramento constante de parâmetros clínicos vitais, como pressão arterial, ultrafiltração (UF) total, níveis de glicose, sintomas e o tempo de permanência da solução dialítica no peritônio. O registro manual dessas informações é propenso a falhas, podendo resultar em atrasos no monitoramento, perda de dados e, consequentemente, comprometimento da eficácia do tratamento. Nesse cenário, a tecnologia desempenha um papel transformador na otimização dos processos de saúde, aprimorando a comunicação e a gestão de dados entre pacientes e equipes médicas. Diante dessa lacuna, o presente trabalho propõe o desenvolvimento de uma aplicação web robusta para facilitar o registro e o acompanhamento digitalizado dos dados clínicos da diálise peritoneal.

## Justificativa:
O desenvolvimento do DialyHome é justificado pela necessidade premente de soluções tecnológicas que abordem os desafios inerentes ao tratamento de diálise peritoneal domiciliar. Ao oferecer uma plataforma digital para o registro e monitoramento de dados, o DialyHome não apenas mitiga os riscos associados ao controle manual, como também promove uma gestão mais eficiente e segura do tratamento. Este projeto representa um avanço significativo na aplicação da tecnologia para aprimorar a saúde e o bem-estar de indivíduos com IRC.

## Objetivos: 
O objetivo primordial deste projeto é desenvolver uma solução digital abrangente para apoiar o tratamento de pacientes em diálise peritoneal domiciliar, priorizando a praticidade, a segurança e a eficácia do acompanhamento clínico. Especificamente, a aplicação web DialyHome visa:
*   **Facilitar o Registro de Dados:** Permitir que pacientes registrem diariamente informações estruturadas sobre seu tratamento, incluindo parâmetros vitais e sintomas.
*   **Otimizar o Acompanhamento Clínico:** Integrar automaticamente os dados registrados pelos pacientes em um painel acessível aos profissionais de saúde, possibilitando um monitoramento mais ágil, preciso e proativo.
*   **Promover a Adesão ao Tratamento:** Incorporar funcionalidades como lembretes automatizados (e-mail) para horários de medicação e sessões de diálise, reduzindo esquecimentos.
*   **Aprimorar a Intervenção Médica:** Fornecer notificações de risco aos médicos em tempo hábil, facilitando intervenções proativas e personalizadas.
*   **Garantir Acessibilidade e Usabilidade:** Desenvolver uma interface intuitiva e responsiva, acessível em diversos dispositivos (móveis e desktop), para proporcionar uma experiência fluida e amigável tanto para pacientes quanto para médicos.


# 2. Descrição do Projeto
## Tema do Projeto: Detalhes do tema, incluindo o produto ou ferramenta a ser desenvolvido.
## Problemas a Resolver: 
* Dificuldade no registro e controle manual de informações críticas da diálise peritoneal
* Atraso no acesso dos médicos aos dados dos pacientes
* Falta de monitoramento em tempo real de parâmetros clínicos importantes
* Comunicação inadequada entre pacientes e equipe médica
* Ausência de alertas para situações de risco ou irregularidades no tratamento
* Complexidade na visualização de tendências e padrões nos dados clínicos
## Limitações: 
Este projeto não abordará aspectos terapêuticos do tratamento ou recomendações clínicas automatizadas. Também não contempla a integração com dispositivos médicos na fase inicial. A aplicação não substitui a supervisão médica presencial e dependerá do correto preenchimento dos dados pelos usuários para garantir sua eficácia.

# 3. Especificação Técnica

3.1. Requisitos de Software
## Lista de Requisitos: 
## Requisitos Funcionais (RF)

### Módulo de Pacientes
* RF01: O sistema deve possibilitar o registro diário dos parâmetros de diálise (pressão arterial, drenagem inicial, UF total, tempo de permanência, glicose, dextrose)
* RF02: O sistema deve permitir o registro de sintomas durante o tratamento
* RF03: O sistema deve enviar lembretes via e-mail sobre horários de medicação e sessões de diálise
* RF04: O sistema deve permitir o cadastro de informações sobre os remédios utilizados (nome, horário, frequência)
* RF05: O sistema deve exibir histórico de tratamento com gráficos e tendências dos parâmetros
* RF06: O sistema deve permitir o upload de documentos e exames relacionados ao tratamento para visualização do médico

### Módulo de Médicos
* RF07: O sistema deve exibir um painel de controle com dados de todos os pacientes vinculados a ele
* RF08: O sistema deve enviar ao médico alertas via email para acontecimentos fora da normalidade com os pacientes
* RF9: O sistema deve gerar relatórios do tratamento do paciente (deve ser possível gerar um relatório por paciente e um relatório geral)
* RF10: O sistema deve destacar divergências e situações de risco nos valores registrados
* RF11: O sistema deve permitir o envio de recomendações personalizadas aos pacientes conforme o médico preferir

### Módulo Administrativo
* RF12: O sistema deve permitir o gerenciamento de usuários e permissões
* RF13: O sistema deve permitir o vinculamento do médico com o paciente
* RF14: O sistema deve possibilitar a auditoria de acessos e modificações
* RF15: O sistema deve realizar backup automático dos dados
* RF16: O sistema deve gerar estatísticas de uso e relatórios de desempenho
* RF17: O sistema deve permitir o cadastro de pacientes com informações pessoais e clínicas
* RF18: O sistema deve permitir o cadastro de médicos e seus locais de atendimento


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

## Representação dos Requisitos: 
[Diagrama de Caso de Uso](https://github.com/Gabriela-Oliveira-Portifolio/DialyHome/blob/main/diagrama_caso_uso.svg)

## 3.2. Considerações de Design
Para o layout do projeto, o MVP será criado inicialmente utilizando uma paleta em tons claros, com o verde como cor auxiliar principal. Essa escolha visa transmitir leveza, tranquilidade e segurança, sensações importantes para um sistema voltado à saúde, especialmente em um contexto sensível como o da diálise peritoneal domiciliar.

A estrutura da interface prioriza a simplicidade e a clareza, com foco em uma navegação intuitiva e direta. Os componentes serão dispostos de maneira hierárquica, destacando as informações mais relevantes, como dados clínicos recentes e notificações. O design responsivo será aplicado desde o início, garantindo que a aplicação funcione corretamente tanto em dispositivos móveis quanto em telas maiores, como notebooks e desktops.

## 3.3. Stack Tecnológica
### JavaScript/TypeScript
Escolhidos como linguagens principais tanto para o frontend quanto para o backend, permitindo compartilhamento de conhecimento e tipos entre as camadas do sistema.
### Frameworks e Bibliotecas
#### Frontend
* React: Framework para construção de interfaces de usuário, escolhido pela sua ampla adoção e documentação
* React Bootstrap: Biblioteca de componentes prontos que acelera o desenvolvimento da interface
* Chart.js: Para visualização de dados e gráficos de evolução do tratamento
* Axios: Para comunicação com a API

#### CI/CD
* GitHub Actions: Para integração contínua simples
Monitoramento e Logs
* Sentry: Para monitoramento de erros
#### Testes
* Jest: Framework de testes unitários React 
* Testing Library: Para testes de componentes 
* Supertest: Para testes de API

#### Gestão de Projeto
* Trello
Para gerenciamento de tarefas: 
* GitHub Wiki

## 3.4. Considerações de Segurança
O DialyHome trata dados sensíveis de saúde, o que torna a segurança da informação essencial. Para proteger a confidencialidade, integridade e disponibilidade dos dados, o sistema adotará autenticação segura, criptografia de senhas, e controle de acesso por perfis de usuário.
Além disso, o sistema contará com logs de auditoria e gestão de permissões. Todas essas práticas visam garantir a conformidade com a LGPD e oferecer um ambiente confiável tanto para pacientes quanto para profissionais de saúde.

## 3.5 Documentação C4
### C1


![](https://uml.planttext.com/plantuml/png/bLAzRXin3DuD-1qKJouG-vPEdTB4HZeqW94Ww6ZG4cCJaCI3n6kIlascedFH9xWNAtbsOhTJEnt5u_V3duigKAHBSJmwe-nZ5z3jHDhweMaAFCwt9BjkqrKidhDWbhddrBGHie5cLKAaJNFrVhQorFtDvoP15IoQMbyPuadcxK0_7gsmLCxJ5eIKwDnDLk0jmed6jmYHle4BrBz4gkXQB2ISDUq29_8K2Of3Lt1BLOfMGk3grAy-198IyNpoxaqci1SkodpJ_mZasKG-glaMyWvSUv2kvqheSOCE8XQ1gWfRLFQ24QJ_MOZhAIk4HDcOx3lu25oC-XeBPa_WkjhrBmPJ9dPLQp31G34UtJtRQne8ulEE4ofkOV4dZOtaRb_jlk167QeB6thXYDOcvGSk2Vhl_I-iWycWTblrwHQlGriTXxPu6zeVuklbaqnLW-Aw3eaJMHLPpkpNgHVT89RCUp-Oln9RNMQX1_87DmU5Mup7xPusUIzaopLQQ-soyADUb84CyhgfVqSSjl0V4iVAltfVQaVW8gPDGJq7Tpm4QtZVrmNcCDpmRm00)

### C2


![](https://uml.planttext.com/plantuml/png/ZLDDKzim4Brd9lz1pIdCXFZIKq-G10OwK5mIfiVCMbh8jhRaIZ8GElqnq4EdlJBz1VvZtRL321y7BfQiVQjz-vvs9qJmiIhoRkSTMPrN1jKYnZ9yI18FLyCBYeiggm9wxMn46uVQ5KcPWvMaxH1DJbaoVh-Toj7PyL5IG8Ze-MW-vWmWYtvODWMwdHHzSBPVGYI-Qg1wAMZPOMzh7JHEH-SvTbp_CQJTHWXCGPOZkx9IY1wCynBlTgPBhbhCzwvZ7mkWV1wQ0mPFIJQWkB6zRGdrDWxnchbQfqhm_6CloGdEkaZdfA7-NV_3C6mhZ5nb3VXbtn3aouKhy6MDYOGEEDJRKZ-w7QNM4lIlC9j3MGhxCc_l_kNK5ypKlc-KDSBh546pBisYHiv5QPAJnWjsQVWr3DJkDRaWq4DEykUWKHcdgb3LjvvMZPGhLHbUj286XGesLLkrjSaGIffdeByn5M6P7gfH-oVLFi8bJBMdCYQpPOdjLWAfTnf30ENnUqM1Miq6Ag_lBxZDHawygEyrDIH8MA-QvvUadCh0waPrmxnUi9faVGCHCWZ8nKOFs8bW6oC_7ycowmkuGGlj9O9uHOE1g5FV5HXzYp5Kt-OaDsFKJUMVulGfvezFzD6tiqWvtO2K4zj6tbtnM4YM93mysxVYLs_vhV0rxgbB-t3pL7Z5lZL-JKy-9GUpMJfT5znCtD3qgFxBlc3G7Y-nIPsCnia9VrxDV3PTUpmpy6nW6b-EPsaxDpkSnkF_7m00)

### C3

![](https://uml.planttext.com/plantuml/png/XLHDZzem4BqZyHzSJbG2SkcffsK1hLgn4Ytj6KtiAJjgRAUsGvTM_J5j3rNtYlONv8zrd03Y8uLBP8_d-RsPUV6D3-12eRDswmKPcHKAnKC8kN-T90w-3fOK7egqyEYaDG5D64Yhapm34q5z7rH6QJ9wrP_5qCVxQQB11tGSMeoipgs9cBmYQBT6V0UGGTU5d1OfoCzeL4zqXhCtuhRUTNZx5bOmbuxoa7nOvrWluy7CMOdUWt3ufI1FvP_o6NrFPELcIH84YpUuB3UIh1SeY1KxuAJVLh1iOKKAHjgOfa1PF-Yy5D_RBI7sIhkA85jxyWjjLP4XSzwN6rvLe36LFpFo6ANi8TNk3XqQIL7OadnmJC_vdhL6WHNX5ikSnun-hVDWTJFZd4kmtD5pnbqhD0SirmfEmpSqstqatqBF22535vhfXl6eYUrktqSKQ5PKPHiRw1EtlPx26GztN1U6pmDPqqZ7kLL2TVE5fd9D7fRyOUxWKEGWAIR56Uloho9f6yeq5oOvDF-Rv75VTqvXIWU250UhaftWVq6LJr5UJVtZoD_ZjAiWG0e-4j_kN3UETrKireUbm_cxQTmDjxFRSgc32dlx0djHG_bBuyvTEqVr10PPQMYttcDsRk439TFoAKxGIuShZ908E7FWDS29WwwbDnlXAidf_2u1sgtvcfyTlPWyXYvge6pXgm0dpoakgiTXqez7dOCWFl8JOMmztqlERgZxX6V2Q3Y1rjfks2ly0lu3)

## 3.6 Diagramas de caso de uso
#### Paciente
![](https://github.com/Gabriela-Oliveira-Portifolio/DialyHome/blob/main/diagrama_caso_uso_paciente.svg)

#### Medico
![](https://github.com/Gabriela-Oliveira-Portifolio/DialyHome/blob/main/diagrama_caso_uso_medico.svg)

#### Administrador
![](https://github.com/Gabriela-Oliveira-Portifolio/DialyHome/blob/main/diagrama_caso_uso_administrador.svg)

#### Atividades em comum médico e paciente
![](https://github.com/Gabriela-Oliveira-Portifolio/DialyHome/blob/main/diagrama_caso_uso_paciente_medico.svg)

# 4. Próximos Passos - 
No decorrer do Portfólio II, as funcionalidades detalhadas nesta RFC serão implementadas de forma incremental, visando a entrega progressiva de valor e a validação contínua do sistema. Ao término desta fase, o DialyHome estará apto a operar com todos os recursos propostos, proporcionando uma solução completa para o monitoramento da diálise peritoneal domiciliar.
Após a conclusão da implementação das funcionalidades, as próximas etapas estratégicas para a evolução da solução incluem:
*   **Conformidade Plena com a LGPD:** Implementação de todas as diretrizes e requisitos da Lei Geral de Proteção de Dados (LGPD), garantindo a máxima segurança e privacidade das informações sensíveis dos pacientes.
*   **Integração com Dispositivos Médicos:** Desenvolvimento de mecanismos para a aquisição automática de dados diretamente dos equipamentos de diálise peritoneal, eliminando a necessidade de registro manual e aumentando a precisão e a eficiência do monitoramento.

# 5. Referências - Listagem de todas as fontes de pesquisa, frameworks, bibliotecas e ferramentas que serão utilizadas.


Considerações Professor/a:

***

***

***

***

***

***

***
Considerações Professor/a:

***

***

***

***

***

***

***
Considerações Professor/a:

***

***

***

***

***

***

***