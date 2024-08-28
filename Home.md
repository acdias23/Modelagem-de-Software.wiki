# UC-07 Vender
| Identificação | UC-07 Vender |
|-------------------|-------------------------|
| Função | Realizar venda de ações |
| Atores | Usuário |
| Pré-condição | Estar logado no sistema |
| Pós-condição | A ordem de venda fica disponível para a visualização na carteira do usuário |
| Fluxo Principal | 1. O usuário poderá escolher qual ação deseja vender <br>
2. O usuário envia uma ordem de venda por quantidade de ações ou por valor <br>
3. O usuário confirma a OV |
| Fluxo Alternativo |
1.1. O usuário seleciona a ação a ser vendida
1.2. O usuário coloca OV a mercado
1.3. O usuário confirma a OV

2.1. O usuário seleciona a ação a ser vendida
2.2. O usuário configura um gatilho para o valor desejado
2.3. O usuário confirma o gatilho de OV|
| Fluxo de Exceção | 

1. O usuário não confirma a OV
2. O sistema cancela a OV automaticamente 

