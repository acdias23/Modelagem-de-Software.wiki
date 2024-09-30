
![Diagrama de casos de uso drawio](https://github.com/user-attachments/assets/2425ebfe-0a39-4ffe-85a3-461f429ad8a2)


# Especificação dos Casos de Uso
## UC-01 Gerenciar Cadastro
| Identificação     | UC-01 Gerenciar Cadastro | 
|-------------------|-------------------------|
| Função            | Realizar ou Alterar o cadastro  | 
| Atores            | Usuários  | 
| Pré-condição      |  - |
| Pós-condição      | Armazenar ou editar os dados cadastrados do usuário, possibilitando o acesso ao sistema |
| Fluxo Principal   | 1. O usuário solicita o cadastro no sistema <br> 2. O Sistema requisita os dados do usuário (Nome, Data de Nascimento, Endereço, Nacionalidade, RG, Comprovante de Endereço, Contato, E-mail) <br> 3. O Sistema solicita as Informações Financeiras (Dados Bancários, Renda, Histórico Profissional,  Conhecimento e experiência em investimentos, Objetivos de investimento, Perfil de risco, Criação de Senha, Assinatura digital) <br> 4. O usuário insere as informações requisitadas <br> 5. O Sistema envia os dados para verificação para o cadastro ser efetivado.|
| Fluxo Alternativo | 1. O usuário informa os dados a partir da conta Google <br> 2. Retorna ao passo 3 do Fluxo Principal <br><br> 1. O usuário já possui um cadastro no sistema e deseja alterá-lo. <br> 2. O sistema exibe os dados do usuário, possibilitando-o de fazer qualquer modificação. <br> 3. O sistema realiza uma nova verificação.|
| Fluxo de Exceção  | 1. O usuário não finaliza o preenchimento das caixas de texto de acordo com o requisitado <br> 2. O Sistema informa que os dados não foram completamente preenchidos<br>3. Retorna ao passo 2 do Fluxo Principal <br><br>1. O Cliente preenche dados incorretos ou senha muito fraca<br>2. O Sistema informa que os dados do cliente não condizem com o requerido<br>3. O Cliente corrige os dados<br>4. Retorna ao passo 4 do Fluxo Principal <br><br> 1. Os dados ou documentação do usuário não são aprovados na verificação. <br> 2.Indica a divergência do dado ou documentação. <br> 3. Retorna ao passo 2 do Fluxo Principal.

## UC-02 Logar
| Identificação     | UC-02 Logar | 
|-------------------|-------------------------|
| Função            | Realizar login  | 
| Atores            | Usuário  | 
| Pré-condição      | Ter realizado o cadastro |
| Pós-condição      | Utilizar as funções fornecidas pelo sistema  |
| Fluxo Principal   | 1. O usuário acessa a página de login do sistema <br>2. O Sistema informa as opções de acesso<br>3. O usuário informa o e-mail e a senha <br>4. O Sistema envia um código de verificação por e-mail ou SMS <br> 5. Quando validado o sistema libera o acesso. |
| Fluxo Alternativo | 1. O usuário não possuem login na plataforma<br> 2. O usuário é redirecionado a página de cadastro (Extensão para o caso de uso UC-01 Gerenciar Cadastro)<br>3. Retornar ao passo 3 do Fluxo Principal<br><br>1. O usuário acessa a conta com a própria conta Google<br>2. Retornar ao passo 4 do Fluxo Principal|
| Fluxo de Exceção  | 1. O Sistema informa que as credenciais estão erradas<br>2. Caso seja a primeira, segunda ou terceira tentativa, o usuário tem a possibilidade de  corrigir os dados. <br>3. Retornar ao passo 3 do Fluxo Principal.  <br> <br> 1. O Sistema informa que as credenciais estão erradas pela quarta vez. <br> 2. O login é bloqueado temporariamente e o bloqueio será comunicado por SMS ou e-mail.  <br> <br> 1. O Sistema informa que há divergência no Código de Verificação. 2. Retorna ao passo 4 do Fluxo Principal. |

## UC-03 Esquecer a Senha
| Identificação     | UC-03 Esquecer a Senha | 
|-------------------|-------------------------|
| Função            | Alterar a Senha  | 
| Atores            | Usuário  | 
| Pré-condição      | Não lembrar a senha durante o login |
| Pós-condição      | Utilizar as funções fornecidas pelo sistema  |
| Fluxo Principal   | 1. O usuário esqueceu a senha e deseja alterá-la <br> 2. O usuário insere o e-mail para a verificação. <br> 3. Um e-mail é enviado com o código de verificação. <br> 4. Após verificado o e-mail, o sistema possibilita o usuário de alterar a senha.<br> 5. Após alterada, o usuário é redirecionado a página de login (Extensão para o caso de uso UC-02 Logar) |
| Fluxo de Exceção  | - |

## UC-04 Cancelar
| Identificação     | UC-04 Cancelar | 
|-------------------|-------------------------|
| Função            | Cancelar Ordens de Compra e Venda  | 
| Atores            | Usuário  | 
| Pré-condição      | Possuir ordens de compra ou de venda |
| Pós-condição      | Não possuir mais ordens de compra ou venda  |
| Fluxo Principal   | 1. O usuário deve acessar a aba de Consulta <br> 2. O usuário seleciona a opção de "Cancelamento". <br> 3. O usuário informa qual a  ordem que deve ser cancelada. <br> 4. O sistema verifica se a ordem de compra ou venda já foi executada.<br> 5. Após feita a verificação, uma confirmação de cancelamento é solicitada pelo sistema.<br> 6. A ordem de compra ou venda é cancelada com sucesso.|
| Fluxo Alternativo | 1. O usuário possui dificuldade na hora de cancelar a sua ordem de compra ou venda <br> 2. O usuário acessa a aba de Solicitar Ajuda. <br>3. O usuário entra em contato com o atendimento ao cliente da B3. <br> 4. O funcionário solicita o  cancelamento da ordem de compra ou venda do usuário. <br> 5. Retornar ao passo 4 do Fluxo Principal |
| Fluxo de Exceção  | 1. O Sistema envia uma notificação informando que a ordem de compra ou venda já foi executada, portanto, não é possível cancelá-la.  |

## UC-05 Consultar
| Identificação     | UC-05 Consultar | 
|-------------------|-------------------------|
| Função            | Consultar o status e históricos das OC e OV | 
| Atores            | Usuário  | 
| Pré-condição      | O usuário deve estar logado|
| Pós-condição      | -  |
| Fluxo Principal   | 1. O usuário acessa a página de consulta do sistema <br> 2. Informa o código da ação que deseja consultar. <br> 3. Visualiza o status, histórico e ações relacionadas a Ordem de Compra e Venda e o sistema também exibe a data e hora do último login.|
| Fluxo Alternativo | - |
| Fluxo de Exceção  | - |

## UC-06 Modificar
| Identificação | UC-06 Modificar |
|-------------------|-------------------------|
| Função | Modificar Ordens de Compra e Venda |
| Atores | Usuários |
| Pré-condição | Possuir ordens de compra ou venda |
| Pós-condição | - |
| Fluxo Principal | 1. O usuário deve acessar a aba de Consulta <br> 2. O usuário deve selecionar qual OC ou OV que deseja modificar<br> 3. O usuário seleciona a opção "Modificar"<br>4. O sistema verifica se a ordem de compra ou venda já foi executada<br>5.Após a liberação da verificação, o usuário consegue fazer as modificações conforme necessita referente aquela OC ou OV<br>6. O usuário salva as modificações solicitadas|
| Fluxo Alternativo | 1. O usuário possui dificuldade na hora de modificar a sua ordem de compra ou venda <br>2. O usuário acessa a aba de Solicitar Ajuda <br>3. O usuário entra em contato com o atendimento ao cliente da B3 <br>4. O funcionário solicita a modificação da ordem de compra ou venda do usuário<br>5. Retornar ao passo 4 do Fluxo Principal|
| Fluxo de Exceção | 1. O Sistema envia uma notificação informando que a ordem de compra ou venda já foi executada, portanto, não é possível modificá-la|

## UC-07 Vender
| Identificação | UC-07 Vender |
|-------------------|-------------------------|
| Função | Realizar venda de ações |
| Atores | Usuário |
| Pré-condição | Estar logado no sistema |
| Pós-condição | A ordem de venda fica disponível para a visualização na carteira do usuário |
| Fluxo Principal | 1. O usuário poderá escolher qual ação deseja vender <br> 2. O usuário envia uma ordem de venda por quantidade de ações ou por valor <br> 3. O usuário confirma a OV <br> 4. O sistema envia a OV para a B3|
| Fluxo Alternativo | 1.1. O usuário seleciona a ação a ser vendida <br> 1.2. O usuário coloca OV a mercado <br> 1.3. O usuário confirma a OV <br> 1.4. O sistema envia a OV para a B3<br> <br> 2.1. O usuário seleciona a ação a ser vendida <br> 2.2. O usuário configura um gatilho para o valor desejado <br> 2.3. O usuário confirma o gatilho de OV <br> 2.4. O sistema envia a OV para a B3<br><br> 3.1 O usuário seleciona a ação a ser vendida <br> 3.2 O usuário coloca a opção de venda automaticamente por lote ou frações <br> 3.3 O sistema emite um aviso informando que a negociação está sendo feita através do mercado fracionário <br> 3.4. O sistema envia a OV para a B3 |
| Fluxo de Exceção | 1. O usuário não confirma a OV <br> 2. O sistema cancela a OV automaticamente |

## UC-08 Comprar
| Identificação | UC-08 Comprar |
|-------------------|-------------------------|
| Função | Comprar ações |
| Atores | Usuário |
| Pré-condição | Estar logado no sistema |
| Pós-condição | A ordem de compra fica disponível para a visualização na carteira do usuário |
| Fluxo Principal | 1. O usuário poderá escolher qual ação deseja comprar <br>2. O sistema apresenta o gráfico intraday e o histórico da ação <br> 3. O usuário envia uma ordem de compra por quantidade de ações ou por valor <br> 4. O usuário confirma a OC <br> 5. O sistema envia a OC para a B3|
| Fluxo Alternativo | 1.1. O usuário seleciona a ação a ser comprada<br> 1.2. O usuário coloca OC a mercado <br> 1.3. O usuário confirma a OC <br> 1.4. O sistema envia a OC para a B3<br> <br> 2.1. O usuário seleciona a ação a ser comprada<br> 2.2. O usuário configura um gatilho para o valor desejado <br> 2.3. O usuário confirma o gatilho de OC <br> 2.4. O sistema envia a OC para a B3<br><br> 3.1 O usuário seleciona a ação a ser comprada<br> 3.2 O usuário coloca a opção de compra automaticamente por lote ou frações <br> 3.3 O sistema emite um aviso informando que a negociação está sendo feita através do mercado fracionário <br> 3.4. O sistema envia a OC para a B3|
| Fluxo de Exceção | 1. O usuário não confirma a OC <br> 2. O sistema cancela a OC automaticamente |

## UC-09 Acessar Carteira
| Identificação | UC-09 Acessar Carteira |
|-------------------|-------------------------|
| Função | Acessar carteira de investimentos |
| Atores | Usuário |
| Pré-condição | Estar logado no sistema |
| Pós-condição | A página com informações da carteira é exibida |
| Fluxo Principal | 1. O usuário acessa a carteira para visualizar suas ações <br> 2. O usuário escolhe se deseja criar grupo de ações, agrupar ações ou visualizá-las separadamente, podendo filtrar por maiores altas ou baixas |
| Fluxo Alternativo | 1.1. O usuário seleciona a opção de compra de ações <br> 1.2. O usuário é redirecionado para pagina de compras (UC-08) <br> <br>  2.1. O usuário seleciona a opção de vende de ações <br> 2.2. O usuário é redirecionado a página de vendas (UC-07) <br> <br> 3.1. O usuário clica em gerar extrato <br> 3.2. O usuário seleciona o período desejado <br> 3.3. O sistema gera um extrato deste período <br> <br> 4.1. O usuário clica na opção de compra rápida em uma de suas ações <br> 4.2. O sistema realiza uma OC <br> <br> 5.1. O usuário clica na opção de venda rápida em uma de suas ações <br> 5.2. O sistema realiza uma OV <br> |
| Fluxo de Exceção | 1. O usuário não possui nada em sua carteira <br> 2. O sistema gera uma opção para direcionar a página de compras |

## UC-10 Cotar Ações 
| Identificação | UC-10 Cotar Ações |
 |----------------|-------------------| 
 | Função | Visualizar cotações de ações e realizar simulações de negócios |
 | Atores | Usuário |
 | Pré-condição | Usuário estar logado no sistema | 
 | Pós-condição | Usuário ter acesso às cotações das ações e poder realizar simulações de compra e venda |
|Fluxo Principal |1. O usuário acessa a tela de cotações do sistema. <br> 2. O sistema exibe a lista de ações na carteira do usuário com as seguintes informações: código da ação, nome da empresa, cotação atual, variação do dia, volume negociado. <br> 3. O usuário seleciona uma ação na lista. <br> 4. O sistema exibe um gráfico intraday e histórico da ação selecionada. <br> 5. O usuário personaliza a visualização das cotações conforme suas preferências.<br> 6. O usuário clica no botão "Simular Negócio" para a ação selecionada. <br> 7. O sistema exibe uma tela de simulação de compra ou venda da ação. <br> 8. O usuário preenche os dados da simulação (quantidade, preço, tipo de ordem). <br> 9. O sistema calcula e exibe o valor total da simulação.<br> 10. O usuário confirma a simulação.<br> 11. O sistema exibe o resultado da simulação. 
| Fluxo Alternativo | 1.1. O usuário clica no botão "Maiores Altas" ou "Maiores Baixas". <br> 1.2. O sistema exibe a lista de ações com as maiores altas ou baixas do dia. <br> 1.3. O usuário clica no botão "Simular Negócio" para uma ação na lista. <br> 1.4. Retorna ao passo 7 do Fluxo Principal. <br> 2.1. O usuário ativa a opção de "Sugestões de Compra e Venda". <br> 2.2. O sistema analisa o perfil do usuário e suas ações na carteira. <br> 2.3. O sistema exibe sugestões personalizadas de compra e venda de ações. <br> 3.1. O usuário ativa a opção de "Alertas de Cotação".<br> 3.2. O sistema solicita as preferências de alerta (cotação alvo, variação percentual, e-mail ou SMS).<br> 3.3. O usuário preenche as preferências.<br> 3.4. O sistema armazena as preferências e envia alertas conforme configurado. | 
| Fluxo de Exceção | 1. O usuário preenche dados inválidos na simulação de negócio. <br> 2. O sistema exibe uma mensagem de erro informando os dados incorretos. <br>3. O usuário corrige os dados.<br> 4. Retorna ao passo 9 do Fluxo Principal.

## UC-11 Solicitar Ajuda

| Identificação | UC-11 Solicitar Ajuda |
|----------------|-------------------| 
| Função | Fornecer suporte e orientação ao usuário | 
| Atores | Usuário, Funcionário | 
| Pré-condição | O usuário deve estar autenticado no sistema |
| Pós-condição | O usuário recebe as informações necessárias ou suporte solicitado | 
| Fluxo Principal | 1. O usuário acessa a seção de ajuda ou suporte no sistema <br> 2. O Sistema apresenta opções de ajuda, incluindo a "Guia do Iniciante" <br> 3. O usuário seleciona a "Guia do Iniciante" para obter orientações básicas <br> 4. O Sistema exibe a "Guia do Iniciante" com informações e tutoriais sobre como utilizar o sistema e como realizar operações básicas <br> 5. O usuário pode seguir as instruções da guia para entender o funcionamento do sistema e como realizar operações básicas |
| Fluxo Alternativo | 1. O usuário pode optar por contatar o suporte técnico diretamente através de um formulário ou chat <br> 2. O Sistema encaminha a solicitação para a equipe de suporte <br> 3. A equipe de suporte fornece assistência personalizada ao usuário, conforme solicitado | | Fluxo de Exceção | 1. O usuário não encontra a "Guia do Iniciante" ou tem dificuldades para acessá-la <br> 2. O Sistema exibe uma mensagem de erro ou redireciona o usuário para a equipe de suporte <br> 3. A equipe de suporte entra em contato com o usuário para resolver o problema <br><br> 1. O conteúdo da "Guia do Iniciante" está desatualizado ou incorreto <br> 2. O Sistema exibe uma mensagem informando que o conteúdo está sendo atualizado <br> 3. O usuário é orientado a contatar a equipe de suporte para obter informações corretas ou assistência imediata |

