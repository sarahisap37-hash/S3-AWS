#  Laboratório 4: Como trabalhar com o Amazon EBS

##  Visão geral

Este laboratório aborda o **Amazon Elastic Block Store (EBS)**, um serviço de armazenamento persistente utilizado com instâncias EC2.

Você irá aprender a:
- Criar volumes EBS
- Associá-los a instâncias EC2
- Configurar sistemas de arquivos
- Criar snapshots
- Restaurar volumes

---

##  Objetivos

Ao final deste laboratório, você será capaz de:

- Criar um volume EBS  
- Associar e montar em uma instância EC2  
- Criar snapshots  
- Restaurar volumes a partir de snapshots  

---

##  Duração

Aproximadamente **30 minutos**

---

##  Restrições

O ambiente possui permissões limitadas. Ações fora do escopo podem gerar erros.

---

##  O que é o Amazon EBS?

O **Amazon EBS** fornece armazenamento persistente para EC2.

### Características:
- Persistente (independente da instância)
- Alto desempenho
- Alta disponibilidade
- Escalável (1 GB até 16 TB)
- Suporte a snapshots (backup no S3)

---

##  Acesso ao console AWS

1. Clique em **Iniciar laboratório**
2. Aguarde o status ficar ativo
3. Abra o console AWS
4. Permita pop-ups se necessário

---

##  Tarefa 1: Criar volume EBS

1. Acesse **EC2 → Volumes**
2. Clique em **Criar volume**
3. Configure:
   - Tipo: `gp2`
   - Tamanho: `1 GiB`
   - Zona: mesma da instância
4. Adicione tag:
   - Name: `My Volume`
5. Clique em **Criar volume**

---

##  Tarefa 2: Associar volume

1. Selecione o volume
2. Clique em **Ações → Anexar volume**
3. Escolha instância **Lab**
4. Dispositivo: `/dev/sdf`
5. Clique em **Associar**

---

##  Tarefa 3: Conectar na instância

1. Vá em **Instâncias**
2. Selecione **Lab**
3. Clique em **Conectar**
4. Use **EC2 Instance Connect**

---

##  Tarefa 4: Configurar sistema de arquivos

### Verificar discos:
```bash
df -h