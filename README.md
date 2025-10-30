 Construindo sua Primeira Stack com AWS CloudFormation

 **Desafio Prático – Infraestrutura como Código (IaC) na AWS**  
Este projeto faz parte da minha formação em **Arquitetura na Nuvem AWS**, com foco em **automação de infraestrutura** utilizando o **AWS CloudFormation**.  
O objetivo é compreender como provisionar e gerenciar recursos na nuvem de forma automatizada, padronizada e segura, aplicando os conceitos de **IaC (Infrastructure as Code)**.

---

 Introdução ao CloudFormation

O **AWS CloudFormation** é uma ferramenta poderosa da **Amazon Web Services (AWS)** que permite criar e gerenciar recursos em nuvem de forma automatizada.  
Com ele, é possível descrever toda a infraestrutura — como servidores, redes, bancos de dados e segurança — por meio de **arquivos YAML ou JSON**.

Essa abordagem garante:
- **Consistência:** todos os ambientes são criados de forma idêntica;
- **Agilidade:** elimina tarefas manuais repetitivas;
- **Escalabilidade:** facilita a expansão de infraestruturas complexas.

---

 Benefícios e Funcionalidades

1.  Automatização Total
O CloudFormation automatiza o **provisionamento de recursos**, reduzindo erros humanos.  
É possível configurar **instâncias EC2**, **VPCs**, **buckets S3**, **bancos de dados RDS** e muito mais, tudo de forma programática.

---

2. Templates Modulares
Os **templates reutilizáveis** em YAML/JSON permitem definir recursos em múltiplas camadas e replicá-los em diferentes projetos.  
Isso traz **flexibilidade**, **padronização** e **manutenção simplificada**.

---

 3. Controle de Custos
Você paga **apenas pelos recursos provisionados**.  
O CloudFormation permite **criar e destruir stacks** conforme necessário, mantendo total controle financeiro e evitando desperdícios.

---

 4.  Alta Escalabilidade
Seja uma **arquitetura simples** ou um **ambiente distribuído globalmente**, o CloudFormation é altamente escalável.  
Ele pode ser usado para:
- Microsserviços;
- Ambientes de produção complexos;
- Aplicações multi-região.

---

 5.  Histórico de Alterações
Cada modificação em uma stack é **registrada automaticamente**, permitindo rastreabilidade e auditoria.  
Esse histórico é essencial para **segurança, conformidade e manutenção contínua**.

---

 O que é uma Stack?

Uma **stack** é um **conjunto de recursos AWS** definidos em um template, gerenciados como uma única unidade.  
Ela pode conter:
- Instâncias EC2  
- Redes VPC  
- Buckets S3  
- Bancos de dados RDS  
- Funções Lambda  

Com isso, você pode:
- **Criar:** provisionar todos os recursos definidos;  
- **Atualizar:** modificar configurações existentes;  
- **Excluir:** remover recursos de forma controlada.

---

 Etapas para Criar uma Stack via Console

 1. Acesse o Console AWS
No Console, vá até **CloudFormation** e clique em **Stacks**.

2. Clique em "Create Stack"
Selecione **Create stack** → *With new resources (standard)*.

3. Escolha o Template
Há duas opções:
- **Prepare template:** envie um arquivo YAML/JSON personalizado.  
- **Select a sample template:** use modelos prontos fornecidos pela AWS.

 4. Configure os Parâmetros
- **Nome da Stack:** identifique o ambiente (ex: `minha-primeira-stack`)  
- **Permissões:** selecione uma *role* com permissões adequadas  
- **Opções avançadas:** configure rede, logs, tags e segurança, se necessário.

 5. Revise e Crie
Revise as configurações e clique em **Create Stack**.  
O CloudFormation iniciará o **provisionamento automático** de todos os recursos definidos.

---

Aprendizados Fixados

Durante este desafio, aprendi:

Os fundamentos de Infraestrutura como Código (IaC);

Como criar e gerenciar stacks CloudFormation;

A diferença entre recursos manuais e provisionados por template;

A importância da documentação e versionamento para automação de infraestrutura.

---

Tecnologias e Ferramentas Utilizadas

 AWS CloudFormation — automação de infraestrutura

 Amazon EC2 / S3 / VPC — serviços gerenciados via stack

 Git / GitHub — versionamento e documentação

 Markdown (README.md) — documentação técnica

 YAML / JSON — definição de templates de infraestrutura

---

Referências

Documentação Oficial – AWS CloudFormation

Guia Rápido – Introdução ao CloudFormation

GitHub Markdown Guide

---


Desenvolvido por Beatriz Soares

Desafio proposto pela DIO – Formação AWS Cloud Practitioner.
 
          
