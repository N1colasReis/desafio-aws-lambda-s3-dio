# ⚡ Desafio DIO - Automação na AWS com Lambda e Amazon S3

Repositório criado para documentar o desafio prático de automação de tarefas utilizando funções **AWS Lambda** integradas ao **Amazon S3**, desenvolvido durante o bootcamp na [DIO](https://www.dio.me/).

---

## 🎯 Objetivo do Projeto
O objetivo deste laboratório foi aplicar na prática os conceitos de computação serverless (sem servidor) e arquitetura orientada a eventos. Configuramos um ecossistema onde ações de upload de objetos em um bucket do Amazon S3 disparam de forma 100% automatizada a execução de uma função AWS Lambda, eliminando a necessidade de provisionar ou gerenciar servidores ligados 24/7.

---

## 🛠️ Tecnologias e Conceitos Absorvidos

* **AWS Lambda:** Serviço de computação serverless que executa linhas de código estritamente quando acionado por um gatilho, otimizando custos.
* **Amazon S3 (Simple Storage Service):** Utilizado como serviço de armazenamento de objetos seguro e escalável, atuando diretamente como o gatilho (*trigger*) do ecossistema.
* **Arquitetura Orientada a Eventos:** Compreensão prática de fluxos assíncronos na nuvem, onde eventos como `ObjectCreated` geram notificações que guiam a execução de microsserviços.
* **Gerenciamento de Identidade e Acesso (IAM):** Absorção do conceito de que serviços serverless dependem de permissões e *Roles* explícitas no IAM para interagirem de forma segura entre si.

---

## 🚀 Comprovação Prática (Execução)

O gatilho de integração foi adicionado com êxito no console da AWS. Abaixo está a evidência visual da arquitetura configurada, mostrando o Amazon S3 mapeado com sucesso para invocar a função `MinhaFuncaoS3Trigger`:

![Evidência do Desafio](./lambda-s3-sucesso.png)

---

## 📁 Organização do Repositório

* `README.md` - Documentação completa com objetivos, conceitos e insights.
* `lambda-s3-sucesso.png` - Captura de tela evidenciando o vínculo bem-sucedido entre o S3 e o Lambda.

---
💡 **Conecte-se comigo no LinkedIn!** [Nicolas Reis](www.linkedin.com/in/nicolas-reis-86a75a31a)
