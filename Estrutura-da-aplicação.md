# </a>_Estrutura da aplicação_

   * [Servidor](#AppServer)
      * [football-data.js](#football-data)
      * [foca-db.js](#foca-db)
      * [foca-services.js](#foca-services)
      * [auth-service.js](#auth-service)
      * [foca-web-api.js](#foca-web-api)
   
   * [Cliente](#AppClient)

   ## <a name='AppServer'></a> Servidor
   
### <a name='football-data'></a>football-data.js
A implementação deste ficheiro serve para fazer o acesso à API football-data através da utilização do módulo request-promise-native que usa as promessas presentes no ECMAScript versão 6 em vez das Bluebird promises usadas no módulo request-promise para fazer os pedidos HTTP.
Este módulo exporta todas as funções de acesso a dados necessários para a API desenvolvida e estas retornam conteúdo em formato JSON.

### <a name='foca-db'></a> foca-db.js
Este módulo é utilizado para fazer o acesso à base de dados elasticsearch utilizada pela nossa API para armazenar os grupos. Uma vez que o acesso à base de dados é através de pedidos HTTP, utilizamos também o módulo node request-promise-native.

### <a name='foca-server'></a> foca-server.js
A nossa aplicação utiliza um servidor web baseado em endpoints (rotas especificas) através do modulo express. Para cada endpoint existe um middleware associado como função de callback. Os callbacks tem acesso ao request, response e next para cada pedido HTTP. Todo o processo de routing é feito com este módulo, e é assim que a nossa aplicação responde aos pedidos para os endpoints.
O registo de todos os endpoints são feitos antes do servidor ficar à escuta, nomeadamente o registo das rotas implementadas em foca-web-api.

### <a name='foca-services'></a> foca-services.js
Este módulo é responsável por implementar a lógica requerida pelo foca-web-api, nomeadamente efetuar pedidos a outras fontes de dados (*elasticsearch*).
Todas as funções implementadas em foca-services.js retornam sempre conteúdo em formato JSON.

### <a name='auth-service'></a> auth-service.js
É neste módulo que é feito o acesso à base de dados, mas agora em relação ao utilizador. Existem as funções para obter o utilizador com base no seu username (sendo este único) assim como a criação de um novo utilizador. Para armazenar na base de dados, o ideal será guardar o username e o hash da palavra-passe de modo a que a nossa aplicação nunca tenha acesso às informações confidenciais dos utilizadores.
  
### <a name='foca-web-api'></a> foca-web-api.js
Este modulo é responsável por exportar as rotas para o server. Tem como dependências o módulo foca-services. De modo a utilizar as funções fornecidas pelo foca-service, este módulo é responsável por introduzir os parâmetros recebidos no request às funções do service.

## <a name='AppClient'></a> Cliente

A aplicação cliente tem por objetivo dar uso à API desenvolvida nas fases anteriores. É constituída por um conjunto de fragmentos e uma página *html*, sendo assim uma *single page application.* A página é carregada no *entry point* e apartir dai os restantes pedidos que ocorrem ao servidor são apenas para obtenção de dados (ligas e grupos) e não para recursos estáticos. O *script* associado a cada página é executado quando existe uma mudança no fragmento, em que cada *script* associa as funções aos botões de cada página (efetuar uma pesquisa, login, etc). 
