# 🚀 Desafio DIO: Infraestrutura como Código (IaC) com EC2 e Security Group

Este é o repositório que documenta a solução prática para o desafio de **Infraestrutura como Código (IaC)**, utilizando o **AWS CloudFormation** para provisionar uma **Instância EC2** e um **Security Group** de forma interdependente.

O foco principal foi o domínio do uso de `Parameters` (para flexibilidade de entrada) e a função intrínseca `!Ref` para garantir a correta vinculação e ordem de criação dos recursos.

---

## 📄 Descrição do Desafio

Este projeto é a continuação prática do desafio de CloudFormation, focado na criação de um recurso mais complexo: uma Instância EC2 (Máquina Virtual) e o Security Group necessário para o seu acesso, tudo via IaC.

O principal objetivo foi dominar o uso de **Parameters** para entradas do usuário e a função **`!Ref`** para garantir a comunicação e o vínculo entre os recursos (a EC2 precisa do ID do Security Group criado antes de ser provisionada).

### 💻 Infraestrutura Implementada

| Recurso Principal | Serviço AWS | Objetivo |
| :--- | :--- | :--- |
| **Instância EC2 + Security Group** | AWS CloudFormation | Provisionar uma máquina virtual (`t2.micro`) e definir uma regra de acesso SSH (porta 22) de forma automatizada e parametrizada. |

---

## 📁 Arquivos e Trecho-Chave do Template

O núcleo da implementação é o template YAML que define a arquitetura:

* **`ec2-security-stack.yaml`**: Contém a definição completa da infraestrutura.

### Ponto de Interdependência: `!Ref`

O código abaixo ilustra o ponto crucial da solução: a vinculação da Instância EC2 ao Security Group, garantindo que o ID do SG (gerado em tempo real) seja passado corretamente para a EC2.

```yaml
# Trecho do Security Group Ingress, usando Parâmetro 'SSHLocation'
SecurityGroupIngress:
  - IpProtocol: tcp
    FromPort: '22'
    ToPort: '22'
    CidrIp: !Ref SSHLocation 

# Trecho da Instância EC2, referenciando o Security Group
EC2Instance:
  Type: AWS::EC2::Instance
  Properties:
    # ... Outras propriedades
    SecurityGroupIds:
    - !Ref EC2SecurityGroup # << Ponto-chave: Vinculando a EC2 ao SG


    
