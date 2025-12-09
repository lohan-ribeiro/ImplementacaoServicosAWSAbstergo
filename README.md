# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 09/12/2025  
Empresa: Abstergo Industries   
Responsável: Lohan Ribeiro Cerqueira  

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Lohan Ribeiro Cerqueira. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- Amazon S3 (Simple Storage Service);

- Armazenamento de arquivos com custo otimizado e alta durabilidade;

- Descrição de caso de uso:  

    A empresa possuía grande volume de arquivos armazenados localmente e em instâncias EC2, o que aumentava os custos de manutenção e redundância. A migração desses arquivos para buckets no Amazon S3, utilizando classes de armazenamento como S3 Standard-IA e S3 Glacier, permitiu reduzir gastos com armazenamento inativo e melhorar a resiliência. O ciclo de vida do S3 também foi configurado para mover automaticamente arquivos menos acessados para camadas mais baratas, garantindo economia contínua.

Etapa 2:

- Amazon DynamoDB;

- Banco de dados NoSQL totalmente gerenciado e escalável;

- Descrição de caso de uso:

    Alguns sistemas internos utilizavam servidores de banco de dados tradicionais, exigindo manutenção de hardware e licenciamento. A migração de partes do sistema para o DynamoDB eliminou custos de infraestrutura, graças ao modelo serverless. O serviço cobra apenas pelo throughput utilizado, o que reduziu custos em períodos de baixa demanda. A escalabilidade automática removeu a necessidade de superdimensionar recursos, gerando economia adicional.

Etapa 3: 
- AWS Lambda;

- Execução de código sob demanda sem necessidade de servidores;

- Descrição de caso de uso:  

    Diversas tarefas internas, como processamento de logs e rotinas periódicas, eram executadas em instâncias EC2 que permaneciam ligadas mesmo quando não estavam em uso. Com a adoção do AWS Lambda, o processamento passou a ocorrer apenas quando acionado, eliminando completamente o custo de servidores ociosos. Essa mudança reduziu significativamente gastos mensais e simplificou a operação, devido à ausência de administração de servidores.



## Conclusão
A implementação dos serviços Amazon S3, DynamoDB e AWS Lambda na empresa Abstergo Industries proporcionou redução significativa de custos imediatos, além de maior eficiência e escalabilidade operacional, o que aumentarão a eficiéncia e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

[lista de anexos, como manuais, documentos, planilhas, entre outros]

Assinatura do Responsável pelo Projeto:

Lohan Ribeiro Cerqueira
