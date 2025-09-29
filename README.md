# AWS Step Functions

## 📌 Introdução  
O **AWS Step Functions** é um ORQUESTRADOR de serviços que premite a criação de um fluxo de trabalho visual sem servidor (chamados de máquinas de estado), auxilia a usar os serviços da AWS para criar aplicações distribuídas, automatizar processos, orquestrar microsserviços e criar pipelines de dados e machine learning (ML).

![exemplo](https://github.com/user-attachments/assets/a7a0fed2-a53c-4cc0-b5a2-6a96a5045664)

---

## ⚡ Principais Características  
- Permite definir períodos para execução de cada serviço.  
- Possibilita criar workflows visuais e depois adicionar os serviços e recursos.  

### ✅ Benefícios  
- Tratamento de erros incorporado  
- Histórico de eventos de execução  
- Ajuste de escala automática  
- Alta disponibilidade  
- Pagamento conforme o uso  
- Segurança administrativa  

---

## 🔧 Funcionamento  

1. **Defina seu fluxo de trabalho** visualmente no **Workflow Studio**. O console gera automaticamente o código correspondente.  
   ![visualização do código](https://github.com/user-attachments/assets/b8655693-e813-4762-a643-3780e91ad204)


2. **Especifique os recursos** a serem acionados, como funções **Lambda** e tópicos do **SNS**.  
   ![novo fluxo](https://github.com/user-attachments/assets/22fdc386-3717-48bd-a203-c0e1e27e4fdc)


3. **Inicie a execução** para validar se o fluxo está funcionando corretamente. É possível inspecionar e depurar o histórico diretamente no console.  
   ![execução](https://github.com/user-attachments/assets/c0636047-70a1-4ad1-a4af-bd264a859f2e)


---

## 📂 Exemplo de criação a partir de um Modelo  

### Modelo: **Mapa distribuído para processar arquivos no S3**  
O Mapa distribuído copia dados meteorológicos da NOAA no S3. Em seguida, outro estado de mapa distribuído processará esses arquivos do S3 para encontrar a estação com a temperatura mais alta do mês.

![Criar Máquina de Estado](https://github.com/user-attachments/assets/ddeb0520-23b9-42ca-9d20-4e30b0b68387)
 

- No modelo os recursos são **criados automaticamente**  
- Recursos utilizados: **Lambda, S3 e DynamoDB**  

![modelos](https://github.com/user-attachments/assets/eb3c46cc-7279-4353-82a6-2562e484a0c6) 
![documentação do modelo](https://github.com/user-attachments/assets/ff21b73a-08b2-4cff-9ed2-a0d32b3f5d06) 
![bucket](https://github.com/user-attachments/assets/6be59711-1f26-4b54-bbf4-25b42b51a8fd)

---

## 📊 Validações  

- Pelo **CloudWatch**, é possível acompanhar e monitorar os logs de execução, tendo uma visão completa da execução dos serviços implantado no modelo.
  
  ![cloudwatch](https://github.com/user-attachments/assets/cd4906c8-fbff-46da-8ae5-ffc015c47e98)
  

⚠️ Importante: **Excluir o fluxo não exclui os serviços criados.**



