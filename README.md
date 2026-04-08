# 💼 Worker Income Calculator (Java)

Aplicação desenvolvida em Java com foco em **Programação Orientada a Objetos (POO)**, que calcula a renda mensal de um trabalhador com base em seu salário base e contratos por hora.

Este projeto foi criado com o objetivo de praticar conceitos fundamentais de Java e fortalecer a base em desenvolvimento back-end.

---

## 🚀 Funcionalidades

- Cadastro de departamento
- Cadastro de trabalhador
- Associação de nível (ENUM)
- Registro de múltiplos contratos por hora
- Cálculo de renda mensal com base nos contratos

---

## 🛠️ Tecnologias utilizadas

- Java
- Programação Orientada a Objetos (POO)
- Enum
- Manipulação de datas (`SimpleDateFormat`)
- Listas e coleções

---

## 📂 Estrutura do projeto
src/
├── application
│ └── Program.java
├── entities
│ ├── Department.java
│ ├── Worker.java
│ ├── HourContract.java
│ └── enums
│ └── WorkerLevel.java

---

## ▶️ Como executar

1. Clone o repositório:

bash
git clone https://github.com/CarlosFNC/worker-income-java.git

2. Abra o projeto em uma IDE (Eclipse, Spring Tool Suite ou IntelliJ)
3. Execute a classe: Program.java.

💻 Exemplo de uso

Enter department's name: Design
Enter worker data:
Name: Carlos
Level: MID_LEVEL
Base salary: 1200.00
How many contracts to this worker? 3

Enter contract#1 data:
Date (DD/MM/YYYY): 20/08/2018
Value per hour: 50.00
Duration (hours): 20

Enter contract#2 data:
Date (DD/MM/YYYY): 13/06/2018
Value per hour: 30.00
Duration (hours): 18

Enter contract#3 data:
Date (DD/MM/YYYY): 25/08/2018
Value per hour: 80.00
Duration (hours): 10

Enter month and year to calculate income (MM/YYYY): 08/2018

Name: Carlos
Department: Design
Income for: 08/2018: 3000.00

🧠 Conceitos aplicados
- Orientação a Objetos (POO)
- Composição entre classes (Worker → Department, Worker → Contracts)
- Uso de Enum para definição de níveis
- Encapsulamento
- Manipulação de datas
- Uso de listas e iteração

📌 Objetivo

Este projeto faz parte da minha jornada de aprendizado em desenvolvimento de software, com foco em Java e boas práticas de programação.

## 📷 Preview

![Preview do projeto](./assets/preview.png)

👨‍💻 Autor

Carlos Pereira

🔗 GitHub: https://github.com/CarlosFNC

🔗 LinkedIn: https://www.linkedin.com/in/carlos-eduardo7/

📣 Observações

Este é um projeto de estudo e está em constante evolução conforme avanço nos meus estudos em desenvolvimento back-end.