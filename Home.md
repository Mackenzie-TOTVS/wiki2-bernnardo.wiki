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
| ❌ Não existe no padrão      | **Notificações**     | Adicionamos para avisar os pacientes sobre consultas. |

---

