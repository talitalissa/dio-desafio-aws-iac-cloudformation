# Desafio de Projeto DIO: Infraestrutura como Código com AWS CloudFormation

Este repositório documenta a solução do Desafio de Projeto da [Digital Innovation One (DIO)](https://www.dio.me/) sobre a implementação de uma infraestrutura automatizada com AWS CloudFormation.

O objetivo foi aplicar os conceitos de **Infraestrutura como Código (IaC)** para provisionar uma infraestrutura web que demonstra **padronização, replicação e segurança**, utilizando um template YAML.

---

## 🎯 Objetivo

O desafio consistiu em implementar uma "Stack" no AWS CloudFormation que fosse além de um único recurso, criando uma arquitetura automatizada. Este repositório serve como a documentação central do projeto, contendo o template utilizado e os insights sobre o processo.

---

## 📖 O que é Infraestrutura como Código (IaC)?

Infraestrutura como Código (IaC) é a prática de gerenciar e provisionar infraestrutura de TI (como redes, servidores, load balancers) através de arquivos de definição legíveis por máquina (como o YAML do CloudFormation), em vez de configuração manual ou ferramentas interativas.

**Principais Vantagens (Aprendizados do Desafio):**

* **Padronização:** Garante que cada ambiente (desenvolvimento, testes, produção) seja idêntico, eliminando o "funciona na minha máquina".
* **Replicação / Repetibilidade:** Permite criar ou recriar uma infraestrutura complexa inteira em minutos, de forma confiável.
* **Versionamento:** O template YAML pode ser armazenado no Git, permitindo rastrear quem mudou o quê na infraestrutura, da mesma forma que fazemos com código de aplicação.
* **Automatização:** Reduz o erro humano ao automatizar tarefas complexas e repetitivas.

---

## ⚙️ O Projeto: Arquitetura Automatizada

Para atender aos requisitos de **padronização, replicação e segurança**, o template deste projeto provisiona uma arquitetura web escalável:

1.  **Application Load Balancer (ALB):** É o ponto de entrada. Ele recebe o tráfego da internet (Porta 80) e o distribui entre as instâncias.
2.  **Auto Scaling Group (ASG):** Gerencia as instâncias EC2. Ele garante que sempre teremos um número mínimo de instâncias rodando (ex: 2) para **replicação** e alta disponibilidade.
3.  **Launch Template:** É o "molde" ou "planta" usado pelo ASG. Ele define que cada nova instância criada será idêntica (mesma AMI, mesmo tipo `t2.micro`, mesmo script de instalação do Apache). Isso garante a **padronização**.
4.  **Security Groups (Firewall):** Implementamos a **segurança** em camadas:
    * `SGLoadBalancer`: Permite tráfego da internet (Porta 80).
    * `SGInstancias`: Permite tráfego (Porta 80) **apenas** vindo do `SGLoadBalancer`. As instâncias ficam protegidas do acesso direto da internet.

### Diagrama Conceitual da Arquitetura

```mermaid
graph TD;
    Internet[Usuário da Internet] -->|Porta 80| ALB(Application Load Balancer);
    
    subgraph "Infraestrutura AWS (VPC)"
        subgraph "Auto Scaling Group (Replicação)"
            EC2_1(EC2 - Apache);
            EC2_2(EC2 - Apache);
        end

        ALB -->|Porta 80| TG(Target Group);
        TG --> EC2_1;
        TG --> EC2_2;
    end

    style ALB fill:#FF9900,color:#fff
    style EC2_1 fill:#0073bb,color:#fff
    style EC2_2 fill:#0073bb,color:#fff
