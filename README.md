# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 28/01/2026  
Empresa: Abstergo Industries  
Responsável: Bruno Setra

## Introdução

Este relatório apresenta o processo de implementação de serviços AWS na empresa Abstergo Industries, realizado por Bruno Setra. O objetivo do projeto foi propor a utilização de 3 serviços da Amazon Web Services com foco na diminuição imediata de custos operacionais, considerando que a empresa atualmente possui toda sua infraestrutura em ambiente on-premise.

A proposta busca migrar serviços tradicionais de TI para a nuvem, reduzindo investimentos em hardware, manutenção e infraestrutura física.

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1:

- **Nome da ferramenta:** Amazon EC2
- **Foco da ferramenta:** Migração de servidores de aplicação
- **Descrição de caso de uso:**  
  O Amazon EC2 permite a criação de servidores virtuais sob demanda. No contexto da Abstergo Industries, servidores físicos utilizados para aplicações internas podem ser migrados para instâncias EC2, eliminando a necessidade de aquisição e manutenção de hardware local. A empresa passa a pagar apenas pelo tempo de uso das instâncias, podendo desligá-las quando não estiverem em operação. Utilizando uma estratégia de AutoScaling o próprio provedor pode se
  encarregar de dimensionar de forma dinâmica os recursos das instâncias dos servidores, otimizando ainda mais os custos com Cloud, sem perder qualidade na
  entrega dos serviços ao cliente final.

- **Justificativa de custos:**  
  Redução de custos com compra de servidores, manutenção, refrigeração e energia elétrica, além da possibilidade de ajustar o tamanho das instâncias conforme a real necessidade de uso.

### Etapa 2:

- **Nome da ferramenta:** Amazon RDS
- **Foco da ferramenta:** Migração de bancos de dados para serviço gerenciado
- **Descrição de caso de uso:**  
  O Amazon RDS é um serviço gerenciado de banco de dados que suporta diversas opções como MySQL, PostgreSQL e SQL Server. A empresa pode migrar seus bancos de dados on-premise para o RDS, reduzindo a complexidade de administração, backups e atualizações.

- **Justificativa de custos:**  
  Diminuição de gastos com administração especializada, licenciamento, servidores dedicados e tarefas operacionais, já que a AWS assume grande parte do gerenciamento do banco de dados.

### Etapa 3:

- **Nome da ferramenta:** Amazon S3
- **Foco da ferramenta:** Armazenamento de arquivos e backups
- **Descrição de caso de uso:**  
  O Amazon S3 é um serviço de armazenamento altamente durável e de baixo custo. Ele pode ser utilizado para armazenar documentos corporativos, backups de sistemas, dados históricos e arquivos regulatórios da indústria farmacêutica, substituindo storages físicos locais.

- **Justificativa de custos:**  
  Redução de custos com equipamentos de armazenamento, manutenção e expansão de capacidade, pagando apenas pelo volume de dados armazenados.

## Conclusão

A implementação dos serviços AWS na empresa _Abstergo Industries_ tem como esperado a redução imediata de custos operacionais, além de maior flexibilidade e escalabilidade da infraestrutura de TI, podendo focar em seu négocio.

Com a migração de servidores, bancos de dados e armazenamento para a nuvem, a empresa elimina grande parte dos custos fixos associados ao ambiente on-premise e passa a adotar um modelo de pagamento conforme o uso. Recomenda-se a continuidade da migração para a nuvem e a avaliação de novos serviços AWS conforme a maturidade tecnológica da empresa evolui.

## Anexos

- Documentação oficial dos serviços Amazon EC2, RDS e S3

Assinatura do Responsável pelo Projeto:

Bruno Setra
