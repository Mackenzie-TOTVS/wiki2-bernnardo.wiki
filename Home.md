# 📌 Modelagem de Domínio do AgendeJá

## 📖 Introdução
O **AgendeJá** é um sistema de agendamento de consultas médicas que permite que pacientes marquem consultas online, médicos gerenciem suas agendas e recepcionistas administrem os horários disponíveis.  
Para modelar esse sistema de forma clara e estruturada, utilizamos **padrões de análise** e **técnicas de modelagem de domínio**.

---

## 🏛️ **Forma de Modelagem Utilizada**
Para realizar a modelagem, optamos por **duas abordagens principais**:
1. **Análise de frases nominais** → Extraímos os principais conceitos a partir dos casos de uso.
2. **Reutilização de padrões de análise** → Utilizamos o **Padrão de Gerenciamento de Cursos** como referência.

---

## 🔍 **Padrão de Análise Escolhido**
O padrão de análise que mais se alinha com o **AgendeJá** é o **Padrão de Gerenciamento de Cursos**.  

### **🔹 Por que escolhemos esse padrão?**
Esse padrão envolve:
- **Cadastro de alunos** → No nosso caso, os **pacientes**.
- **Cadastro de professores** → No nosso caso, os **médicos**.
- **Matrícula em disciplinas** → No nosso caso, o **agendamento de consultas**.
- **Controle de horários** → No nosso caso, os **horários disponíveis dos médicos**.
- **Registro de avaliações e acompanhamento de desempenho** → No nosso caso, o **status da consulta e notificações**.

Assim como em um sistema de gerenciamento de cursos, o **AgendeJá** precisa lidar com **agendamentos, usuários interagindo com serviços e gerenciamento de horários**.

---

## 🔄 **Adaptações feitas no modelo original**
Apesar de seguirmos a estrutura do **Gerenciamento de Cursos**, algumas **modificações foram necessárias** para atender às necessidades do sistema **AgendeJá**:

| Elemento do Padrão de Cursos | Elemento no AgendeJá | Modificações |
|------------------------------|----------------------|--------------|
| **Aluno**                    | **Paciente**        | Sem alterações. |
| **Professor**                | **Médico**          | Sem alterações. |
| **Matrícula em disciplina**  | **Consulta**        | Adaptamos para representar um agendamento de consulta. |
| **Controle de horários**      | **Agenda e Horários** | Mantivemos o conceito, mas vinculamos ao médico e recepcionista. |
| ❌ Não existe no padrão      | **Pagamento**        | Adicionamos para gerenciar transações financeiras. |
| ❌ Não existe no padrão      | **Recepcionista**    | Adicionamos para gerenciar a agenda dos médicos. |

---

## foto do projeto 

![Captura de Tela 2025-03-17 às 12 20 39](https://github.com/user-attachments/assets/12feebce-52dc-4d2c-b2c3-eb0d5b3a62ec)


---



## 🔍 Como ler o diagrama?
A melhor forma de interpretar este modelo é **seguindo o fluxo das conexões**. Vamos **iniciar a leitura** pelo **Paciente**, que é o ator principal do sistema, e seguir pelas outras classes.



## 📌 **1. Classe Paciente**
📍 **Primeiro ponto de leitura** → O **Paciente** é quem agenda as consultas no sistema.

- Atributos:
  - `nome: string` → Nome do paciente.
  - `cpf: string` → Identificador único do paciente.

➡ **Relacionamento**: O **Paciente** se conecta com a classe **Consulta** através da relação `"agenda"`.

- **Cardinalidade**: `Paciente "1" -- "0..*" Consulta`
  - **1 Paciente pode agendar várias Consultas** (`0..*`).
  - **Cada Consulta pertence a um único Paciente** (`1`).
  - **Motivo:** Um paciente pode precisar de mais de uma consulta ao longo do tempo.


## 📌 **2. Classe Consulta**
📍 **Segunda etapa** → A **Consulta** é a entidade principal que conecta várias partes do sistema.

- Atributos:
  - `id: int` → Identificador único da consulta.
  - `data: date` → Data da consulta.
  - `horario: time` → Horário exato da consulta.
  - `forma_pagamento: string` → Como a consulta será paga.

➡ **Relacionamento com Médico**: `"atende"`
- **Cardinalidade**: `Medico "1" -- "0..*" Consulta`
  - **1 Médico pode atender várias Consultas** (`0..*`).
  - **Cada Consulta está vinculada a um único Médico** (`1`).
  - **Motivo:** Um médico pode atender vários pacientes, mas cada consulta é única para um médico específico.

➡ **Relacionamento com Horário**: `"ocorre em"`
- **Cardinalidade**: `Consulta "1" -- "1" Horario`
  - **Cada Consulta tem um único Horário** (`1`).
  - **Cada Horário é exclusivo para uma Consulta específica** (`1`).
  - **Motivo:** Não podem existir duas consultas no mesmo horário.

➡ **Relacionamento com Pagamento**: `"tem"`
- **Cardinalidade**: `Consulta "1" -- "1" Pagamento`
  - **Cada Consulta possui exatamente 1 Pagamento** (`1`).
  - **Cada Pagamento está atrelado a apenas 1 Consulta** (`1`).
  - **Motivo:** Cada consulta exige um pagamento individual.



## 📌 **3. Classe Médico**
📍 **Terceira etapa** → O **Médico** é quem realiza as consultas.

- Atributos:
  - `nome: string` → Nome do médico.
  - `crm: string` → Número de registro do médico.

➡ **Relacionamento com Agenda**: `"possui"`
- **Cardinalidade**: `Medico "1" o-- "1" Agenda`
  - **Cada Médico possui exatamente 1 Agenda** (`1`).
  - **A Agenda pertence a um único Médico** (`1`).
  - **Motivo:** A agenda médica é exclusiva para cada profissional.

---

## 📌 **4. Classe Recepcionista**
📍 **Quarta etapa** → O **Recepcionista** gerencia os horários dos médicos.

- Atributos:
  - `id: int` → Identificador único do recepcionista.
  - `nome: string` → Nome do recepcionista.

➡ **Relacionamento com Horário**: `"gerencia"`
- **Cardinalidade**: `Recepcionista "1" -- "0..*" Horario`
  - **1 Recepcionista pode gerenciar vários Horários** (`0..*`).
  - **Cada Horário está vinculado a um único Recepcionista** (`1`).
  - **Motivo:** A recepção pode controlar múltiplos horários médicos.



## 📌 **5. Classe Horário**
📍 **Quinta etapa** → O **Horário** representa os horários disponíveis para consultas.

- Atributos:
  - `id: int` → Identificador único do horário.
  - `data: date` → Data disponível.
  - `hora_inicio: time` → Horário de início.
  - `hora_fim: time` → Horário de término.

➡ **Relacionamento com Agenda**: `"contém"`
- **Cardinalidade**: `Agenda "1" -- "0..*" Horario`
  - **1 Agenda pode conter vários Horários** (`0..*`).
  - **Cada Horário pertence a uma única Agenda** (`1`).
  - **Motivo:** A agenda deve gerenciar múltiplos horários de um médico.



## 📌 **6. Classe Pagamento**
📍 **Última etapa** → O **Pagamento** representa a transação financeira da consulta.

- Atributos:
  - `id: int` → Identificador único do pagamento.
  - `valor: float` → Valor pago pela consulta.
  - `forma_pagamento: string` → Método de pagamento (cartão, boleto, etc.).

➡ **Relacionamento com Consulta**: `"tem"`
- **Cardinalidade**: `Consulta "1" -- "1" Pagamento`
  - **Cada Consulta está associada a um único Pagamento** (`1`).
  - **Cada Pagamento pertence a apenas uma Consulta** (`1`).
  - **Motivo:** Cada atendimento gera um pagamento único.

---

## Telas do agendajá !

nessa primeira tela , conta com a tela de inicio do projeto , aonde o usuário pode fazer login e entrar para acessar as agenda dos medicos 

<img width="903" alt="Captura de Tela 2025-03-17 às 19 56 23" src="https://github.com/user-attachments/assets/7647d755-86e7-4eed-9cf3-2261e7f8fc1e" />

nessa segunda tela conta com a tela de pesquisa dos médicos  
<img width="856" alt="Captura de Tela 2025-03-17 às 20 09 33" src="https://github.com/user-attachments/assets/fc053cd9-cc94-4ff4-91b8-ea95b97b6ff0" />

ultima tela conta com as disponibilidades dos medicos e suas respectivas agendas 
<img width="823" alt="Captura de Tela 2025-03-17 às 20 15 09" src="https://github.com/user-attachments/assets/4ad77e7f-aa54-4e13-a229-e87149630937" />







---


## 🎯 **Conclusão**
O diagrama de domínio do **AgendeJá** foi projetado para cobrir todas as interações necessárias no fluxo de agendamento de consultas.  
Aqui está um resumo das principais decisões:

- **Paciente agenda múltiplas consultas**.
- **Cada consulta tem um médico, um horário e um pagamento**.
- **O recepcionista gerencia os horários**.
- **Cada médico possui uma agenda própria**.
- **Cada consulta só pode ocorrer em um horário específico**.

Dessa forma, garantimos **clareza, organização e escalabilidade** para o sistema.