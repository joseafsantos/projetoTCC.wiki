Anotações para o TCC

Cronograma módulo notificações Sindilojas Arapiraca

Levantamento de requisitos 24h
Validação de requisitos 16h
Desenvolvimento 64h
Testes 16h
Implantação 16h

Requisitos funcionais:

- Precisa filtrar os dados por data
- Precisa ter a opção de envio de sms ou mensagem do whatsapp
- Caso não exista BD na data selecionada precisa exibir uma mensagem de erro
- Mensagem para certificados a vencer e vencidos
- Mensagem deve constar contato para retorno




Requisitos não-funcionais:

- Página responsiva (verificar a necessidade, pois a aplicação será acessada unicamente via desktop)
- Quantidade pré-determinada de pedidos
- Botões diferentes para SMS e Whatsapp (verificar a disponibilidade de apis para as funcionalidades)


Incorporação de basicamente 2 APIs, uma para conversão das informações
do Banco de Dados de CSV para JSON, e uma segunda para o envio de SMS
coletando a informação do destinatário diretamente do BD.

Desenvolvimento da página HTML do módulo com login e senha complexa
visando acesso indevido a informações sensíveis.

- Criar componente de tabela, linha que se repete dependendo do BD ou tabela criada com informações do BD
- Criar componente de busca por data com a finalidade de alimentar a tabela
- Criar componente de inclusão de cliente (pedido será chave primária)
	- Inserir informações manualmente ou via CSV/JSON
- Desenvolver método dinâmico para expansão da tabela
- Criar layout da aplicação
- Desenvolver CSS da aplicação e dos componentes
- Buscar api de envio de notificação
	- E-mail, sms e whatsapp
		- tentar fazer isso utilizando os números e e-mails do Sindilojas como remetente
- Criar BD com dados da planilha de renovação
- Abstrair as informações necessárias para o Front
	- Pedido
	- Cliente (nome e razão se for CNPJ)
	- CNPJ (não informar CPF na notificação)
	- Tipo (tentar criar uma solução que resuma essa informação)
	- Validade (dd/mm/aaa)

- Criar uma solução para inclusão de novos registros através do front



