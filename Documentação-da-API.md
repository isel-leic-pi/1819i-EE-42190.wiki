# <a name='DocApi'></a> </a>_Football Chelas Application API_

   * [Obter a lista de todas as ligas](#competitions)
   * [Obter as equipas de uma determinada liga](#leagueById)
   * [Criar um grupo atribuindo-lhe nome e descrição](#createGroup)
   * [Editar um grupo, alterando o seu nome e descrição](#updateGroup)
   * [Listar todos os grupos](#listAllGroups)
   * [Obter os detalhes de um grupo, com o seu nome, descrição e equipas que o constituem](#groupDetails)
   * [Adicionar uma equipa a um grupo](#addTeamToGroup)
   * [Remover uma equipa de um grupo](#deleteTeamFromGroup)
   * [Obter os jogos das equipas de um grupo entre duas datas](#teamGames)

### <a name='competitions'></a> Obter a lista de todas as ligas

Representa uma lista com todas as competições de futebol.        
 * Método **HTTP** a ser utilizado: **_GET_**
 * **_Hostname_**: _localhost_
 * **Port**: 3000
 * **_URI_**: **focaG4/leagues**

### Resultado retornado para o **_status code_**:

 * 200 **OK**, com a resposta em **_JSON_**
```json
{
    'count': 147,
    'filters': {},
    'competitions': [
        {
            'id': 2006,
            'area': {
                'id': 2001,
                'name': 'Africa'
            },
            'name': 'WC Qualification',
            'code': null,
            'emblemUrl': null,
            'plan': 'TIER_FOUR',
            'currentSeason': {
                'id': 7,
                'startDate': '2015-10-07',
                'endDate': '2017-11-14',
                'currentMatchday': 6,
                'winner': null
            },
            'numberOfAvailableSeasons': 1,
            'lastUpdated': '2018-06-04T23:54:04Z'
        },
        {
            'id': 2025,
            'area': {
                'id': 2011,
                'name': 'Argentina'
            },
            'name': 'Supercopa Argentina',
            'code': null,
            'emblemUrl': null,
            'plan': 'TIER_FOUR',
            'currentSeason': {
                'id': 27,
                'startDate': '2018-03-15',
                'endDate': '2018-03-15',
                'currentMatchday': null,
                'winner': {
                    'id': 2069,
                    'name': 'CA River Plate',
                    'shortName': 'River Plate',
                    'tla': 'RIV',
                    'crestUrl': null
                }
            },
            'numberOfAvailableSeasons': 1,
            'lastUpdated': '2018-06-04T23:54:32Z'
        },
        ...
    ]
}
```

 * 404 - significa que o grupo especificado não foi encontrado.
```json
Not Found
```


## <a name='leagueById'></a>Obter as equipas de uma determinada liga

Representa a lista com todas as equipas de uma determinada liga que é especificada no _URI_ do pedido.        
 * Método **HTTP** a ser utilizado: **_GET_**
 * **_Hostname_**: _localhost_
 * **Port**: 3000
 * **_URI_**: **focaG4/leagues/\<lid>/teams** : onde o `lid` é o identificador da competição para obter as equipas.

### Resultado retornado para o **_status code_**:

 * 200 **OK**, com a resposta em **_Json_**
```json
{
    'count': 18,
    'filters': {},
    'competition': {
        'id': 2017,
        'area': {
            'id': 2187,
            'name': 'Portugal'
        },
        'name': 'Primeira Liga',
        'code': 'PPL',
        'plan': 'TIER_ONE',
        'lastUpdated': '2018-11-12T13:50:09Z'
    },
    'season': {
        'id': 183,
        'startDate': '2018-08-10',
        'endDate': '2019-05-19',
        'currentMatchday': 11,
        'winner': null
    },
    'teams': [
        {
            'id': 496,
            'area': {
                'id': 2187,
                'name': 'Portugal'
            },
            'name': 'Rio Ave FC',
            'shortName': 'Rio Ave',
            'tla': 'RIO',
            'crestUrl': null,
            'address': 'Praça da República, n.º35, Apartado 42 Vila do Conde 4481-909',
            'phone': '+351 (252) 640590',
            'website': 'http://www.rioave-fc.pt',
            'email': 'geral@rioave-fc.pt',
            'founded': 1939,
            'clubColors': 'Green / White',
            'venue': 'Estádio do Rio Ave Futebol Clube',
            'lastUpdated': '2018-10-15T15:08:59Z'
        },
        ...
    ]
}
```

* 400 **_Bad Request_**, com a mensagem de erro
 ```json
{
    'message': 'Parameter 'competitionId' is expected to be either an integer in a specified range or a competition code.',
    'errorCode': 400
}
```

 * 404 - significa que o grupo especificado não foi encontrado.
```json
Not Found
```

## <a name='createGroup'></a>Criar um grupo atribuindo-lhe nome e descrição

Representa a criação de um grupo, com equipas favoritas, sendo que este pedido apenas cria o grupo, onde mais tarde poderá adicionar equipas.        
 * Método **HTTP** a ser utilizado: **_POST_**
 * **_Hostname_**: _localhost_
 * **Port**: 3000
 * **_URI_**: **focaG4/favourites/teams/**
 * **_Headers_**: Content-Type : application/x-www-form-urlencoded
 * **_Body_**: No corpo do pedido deve existir o nome e a descrição para o grupo a criar.
```json
{
  'name': 'The Beast',
  'description': 'SLBENFICA'
}
```

### Resultado retornado para o **_status code_**:

 * 201 - significa que o grupo foi criado com sucesso
```json
{
    'id': 'u5QQKGcBVzdk7FUHJCZj',
    'result': 'created'
}
```

 * 400 - significa que houve um erro no pedido feito. (ex: não colocou corpo no pedido)
```json
{
    'message': 'Invalid body resquest',
    'statusCode': 400
}
```

## <a name='updateGroup'></a>Editar um grupo, alterando o seu nome e a sua descrição

Este tipo de pedido, no seguimento do pedido anterior serve para dado um identificador de um determinado grupo, alterar a sua descrição e o seu nome.        
 * Método **HTTP** a ser utilizado: **_PUT_**
 * **_Hostname_**: _localhost_
 * **Port**: 3000
 * **_URI_**: **focaG4/favourites/teams/\<tgid>** - onde **_tgid_** é o id do grupo
 * **_Headers_**: Content-Type : application/x-www-form-urlencoded
 * **_Body_**: No corpo do pedido deverá estar contido o nome que pretende dar ao grupo, bem como uma descrição.
```
name=liga%20espanhola&description=equipas%20favoritas
```
 
### Resultado retornado para o **_status code_**:

 * 200 - significa sucesso na operação.
```json
{
    'id': 'u5QQKGcBVzdk7FUHJCZj',
    'result': 'updated'
}
```

 * 404 - significa que o grupo especificado não foi encontrado.
```json
Not Found
```

## <a name='listAllGroups'></a>Listar todos os grupos

Representa a lista com todos os grupos.        
 * Método **HTTP** a ser utilizado: **_GET_**
 * **_Hostname_**: _localhost_
 * **Port**: 3000
 * **_URI_**: **focaG4/favourites/teams**

### Resultado retornado para o **_status code_**:

 * 200 **OK**, com a resposta em **_JSON_**
```json
[
    {
        'id': 'u5QQKGcBVzdk7FUHJCZj',
        'content': {
            'name': 'Worst teams',
            'description': 'porto, sporting, braga',
            'teams': []
        }
    },
    {
        'id': '2rm5ImcB12G609ppeVXI',
        'content': {
            'name': 'the best',
            'description': 'Benfica',
            'teams': []
        }
    }
]
```

 * 404 **_Not Found_**, com a mensagem de erro
```json
Resource not found
```

## <a name='groupDetails'></a>Obter os detalhes de um grupo, com o seu nome, descrição e equipas que o constituem
Mostra todos os detalhes de um determinado grupo.        
 * Método **HTTP** a ser utilizado: **_GET_**
 * **_Hostname_**: _localhost_
 * **Port**: 3000
 * **_URI_**: **focaG4/favourites/teams/\<gid>** onde **_tgid_** é o id do grupo 

### Resultado retornado para o **_status code_**:

 * 200 **OK**, com a resposta em **_Json_**
```json
{
    'id': '2rm5ImcB12G609ppeVXI',
    'content': {
        'name': 'the best',
        'description': 'Benfica',
        'teams': []
    }
}
```

 * 404 **_Not Found_**, com a mensagem de erro
```json
Not Found
```

 * 405 **_Method not allowed_**, com a mensagem de erro
```json
Method Not Allowed
```


## <a name='addTeamToGroup'></a>Adicionar uma equipa a um grupo

Adiciona uma equipa existente a um grupo.        
 * Método **HTTP** a ser utilizado: **_PUT_**
 * **_Hostname_**: _localhost_
 * **Port**: 3000
 * **_URI_**: **focaG4/favourites/teams/\<tgid>/add/\<tid>** - onde **_tgid_** é o id do grupo onde adicionar a equipa e **_tgid_** o id da equipa a adicionar.
```json
{
  'name': 'liga espanhola',
  'descrição': 'equipas favoritas'
}
```
 
### Resultado retornado para o **_status code_**:

 * 200 - significa sucesso na operação.
```json
{
    'id': 'u5QQKGcBVzdk7FUHJCZj',
    'result': 'updated'
}
```

 * 404 **_Not Found_**, com a mensagem de erro
```json
Not Found
```

## <a name='deleteTeamFromGroup'></a>Remover uma equipa a um grupo

Adiciona uma equipa existente a um grupo.        
 * Método **HTTP** a ser utilizado: **_DELETE_**
 * **_Hostname_**: _localhost_
 * **Port**: 3000
 * **_URI_**: **focaG4/favourites/teams/\<tgid>/remove/\<tid>** - onde **_tgid_** é o id do grupo onde remover a equipa e **_tgid_** o id da equipa a remover.


### Resultado retornado para o **_status code_**:

 * 200 - significa sucesso na operação.
```json
{
    'id': 'u5QQKGcBVzdk7FUHJCZj',
    'result': 'updated'
}
```

 * 404 **_Not Found_**, com a mensagem de erro
```json
Not Found
```

## <a name='teamGames'></a>Obter os jogos das equipas de um grupo entre duas datas

Representa todos os jogos das equipas do grupo entre duas datas.        
 * Método **HTTP** a ser utilizado: **_GET_**
 * **_Hostname_**: _localhost_
 * **Port**: 3000
 * **_URI_**: **focaG4/favourites/teams/\<tgid>/matches?fromDate=\<fromDate>&toDate=\<todDate>** onde **_tgid_** é o id do grupo, **_fromDate_** data de inicio e **_toDate_**Date data de fim.

### Resultado retornado para o **_status code_**:

 * 200 **OK**, com a resposta em **_Json_**
```json
[
    {
        'id': 241195,
        'competition': {
            'id': 2017,
            'name': 'Primeira Liga'
        },
        'season': {
            'id': 183,
            'startDate': '2018-08-10',
            'endDate': '2019-05-19',
            'currentMatchday': 11,
            'winner': null
        },
        'utcDate': '2018-08-25T18:00:00Z',
        'status': 'FINISHED',
        'matchday': 3,
        'stage': 'REGULAR_SEASON',
        'group': 'Regular Season',
        'lastUpdated': '2018-11-11T16:02:50Z',
        'score': {
            'winner': 'DRAW',
            'duration': 'REGULAR',
            'fullTime': {
                'homeTeam': 1,
                'awayTeam': 1
            },
            'halfTime': {
                'homeTeam': 0,
                'awayTeam': 0
            },
            'extraTime': {
                'homeTeam': null,
                'awayTeam': null
            },
            'penalties': {
                'homeTeam': null,
                'awayTeam': null
            }
        },
        'homeTeam': {
            'id': 1903,
            'name': 'Sport Lisboa e Benfica'
        },
        'awayTeam': {
            'id': 498,
            'name': 'Sporting Clube de Portugal'
        },
        'referees': [
            {
                'id': 37629,
                'name': 'Luís Godinho',
                'nationality': null
            },
            {
                'id': 15715,
                'name': 'Rui Teixeira',
                'nationality': null
            },
            {
                'id': 37210,
                'name': 'António Godinho',
                'nationality': null
            },
            {
                'id': 37386,
                'name': 'António Nobre',
                'nationality': null
            },
            {
                'id': 37729,
                'name': 'Jorge de Sousa',
                'nationality': null
            }
        ]
    },
    ...
]
```

 * 400 **_Bad Request_**, com a mensagem de erro
```json
{
    'message': 'Parameter 'dateFrom' or 'dateTo' not in expected format: yyyy-MM-dd',
    'errorCode': 400
}
```

 * 404 **_Not Found_**, com a mensagem de erro
```json
Not Found
```
