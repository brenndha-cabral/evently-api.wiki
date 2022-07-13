![DRE](https://github.com/brenndha-cabral/evently-api/blob/main/public/assets/images/DER.png)

# Formato das entidades

## Tabela Users:

```json
[
  {
     "id": 1, // Chave primária auto incrementada
     "name": "John Doe",
     "email": "johndoe@gmail.com",
     "password": "senhasegura",
     "image": "https://www.clipartmax.com/middle/m2i8m2G6N4H7i8N4_john-doe-icon-png/",
     "adm": true,
     "email": "2011-08-01T19:58:51.947Z",
  },

  /* ... */
]
```

## Tabela Events:

```json
[
  {
    "id": 21, // Chave primária auto incrementada
    "title": "Evento maneiríssimo de Programação",
    "description": "Evento anual que junta a galera de programação para se atualizar, fazer networking e beber uma gelada",
    "date": "2011-08-01T19:58:51.947Z",
    "value": 120.70,
    "adress": "Avenida da Programação, 1345, São Paulo"
    "image": "https://upload.wikimedia.org/wikipedia/commons/1/1f/Primoc.png",
    "created": "2011-08-01T19:58:51.947Z"
  },

  /* ... */
]
```

## Tabela Orders:

```json
[
  {
    "id": 21, // Chave primária auto incrementada
    "userId": 1, // Chave estrangeira, referenciando o id da tabela `Users`
    "eventId": 1, // Chave estrangeira, referenciando o id da tabela `Events`
    "status": Enum com essas três possibilidades: "active" || "canceled" || "ended",
    "created": "2011-08-01T19:58:51.947Z"
  },

  /* ... */
]
```

***

> :information_source: Os dados acima são fictícios, e estão aqui apenas como exemplo.