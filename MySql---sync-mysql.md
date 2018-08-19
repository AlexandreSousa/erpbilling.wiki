**sync-mysql**

Aqui vamos detalhar a utilização do modulo sync-mysql

Criar uma Conexão  

Primeiramente devemos chamar o nosso modulo  
`var MySql = require('sync-mysql');`

em seguida criamos a conexão  

`var conn = new MySql({
        host: '127.0.0.1',
        user: 'root',
        password: '',
        database: 'database'
    })`


Fechar conexão  
`connection.dispose()`


**Monitorando as conexões**

Podemos monitorar a conexão com o Banco de Dados da seguinte maneira  
Primeiramente devemos nos conectar por terminal no mysql e depois executar o seguinte comando  
`SHOW PROCESSLIST;`