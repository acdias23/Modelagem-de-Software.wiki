# UC-07 Vender
| Identificação | UC-07 Vender |
|-------------------|-------------------------|
| Função | Realizar venda de ações |
| Atores | Usuário |
| Pré-condição | Estar logado no sistema |
| Pós-condição | A ordem de venda fica disponível para a visualização na carteira do usuário e  |
| Fluxo Principal | 1. O usuário poderá escolher qual ação deseja vender <br> 2. O usuário envia uma ordem de venda por quantidade de ações ou por valor <br> 3. O usuário confirma a OV |
| Fluxo Alternativo | 1.1. O usuário seleciona a ação a ser vendida <br> 1.2. O usuário coloca OV a mercado <br> 1.3. O usuário confirma a OV <br> <br> 2.1. O usuário seleciona a ação a ser vendida <br> 2.2. O usuário configura um gatilho para o valor desejado <br> 2.3. O usuário confirma o gatilho de OV|
| Fluxo de Exceção | 1. O usuário não confirma a OV <br> 2. O sistema cancela a OV automaticamente |

# UC-08 Acessar carteira
| Identificação | UC-08 Acessar carteira |
|-------------------|-------------------------|
| Função | Acessar carteira de investimentos |
| Atores | Usuário |
| Pré-condição | Estar logado no sistema |
| Pós-condição | A pagina com informações da carteira é exibida |
| Fluxo Principal | 1. O usuário acessa a carteira para visualizar suas ações <br> 2. O usuário escolhe se deseja criar grupo de ações, agrupar ações ou visualizá-las separadamente, podendo filtrar por maiores altas ou baixas |
| Fluxo Alternativo | 1.1. O usuário seleciona a opção de compra de ações <br> 1.2. O usuário é redirecionado para pagina de compras (UC-03) <br> <br>  2.1. O usuário seleciona a opção de vende de ações <br> 2.2. O usuário é redirecionado a página de vendas (UC-07) <br> <br> 3.1. O usuário clica em gerar extrato <br> 3.2. O usuário seleciona o período desejado <br> 3.3. O sistema gera um extrato deste período <br> <br> 4.1. O usuário clica na opção de compra rápida em uma de suas ações <br> 4.2. O sistema realiza uma OC <br> <br> 5.1. O usuário clica na opção de venda rápida em uma de suas ações <br> 5.2. O sistema realiza uma OV <br> |
| Fluxo de Exceção | 1. O usuário não possui nada em sua carteira <br> 2. O sistema gera uma opção para direcionar a página de compras |

# UC-09 Autorizar Compra
| Identificação | UC-09 Autorizar Compra |
|-------------------|-------------------------|
| Função | Acessar carteira de investimentos |
| Atores | Usuário |
| Pré-condição | Estar logado no sistema |
| Pós-condição | A pagina com informações da carteira é exibida |
| Fluxo Principal | 1. O usuário acessa a carteira para visualizar suas ações <br> 2. O usuário escolhe se deseja criar grupo de ações, agrupar ações ou visualizá-las separadamente, podendo filtrar por maiores altas ou baixas |
| Fluxo Alternativo | 1.1. O usuário seleciona a opção de compra de ações <br> 1.2. O usuário é redirecionado para pagina de compras (UC-03) <br> <br>  2.1. O usuário seleciona a opção de vende de ações <br> 2.2. O usuário é redirecionado a página de vendas (UC-07) <br> <br> 3.1. O usuário clica em gerar extrato <br> 3.2. O usuário seleciona o período desejado <br> 3.3. O sistema gera um extrato deste período <br> <br> 4.1. O usuário clica na opção de compra rápida em uma de suas ações <br> 4.2. O sistema realiza uma OC <br> <br> 5.1. O usuário clica na opção de venda rápida em uma de suas ações <br> 5.2. O sistema realiza uma OV <br> |
| Fluxo de Exceção | 1. O usuário não possui nada em sua carteira <br> 2. O sistema gera uma opção para direcionar a página de compras |

