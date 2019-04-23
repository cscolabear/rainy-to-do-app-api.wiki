# index
- [PHP Requirement](#requirement)
- [GraphQL Request Example](#graphql-request-example)
  - [fetch data](#fetch-data)
  - [batch insert](#batch-insert)

---

### Requirement

配合 https://github.com/pamcy/Rainy-To-Do-App 建立的 API

使用 graphql - http://graphql.org/

兩個 branch 分別使用兩個不一樣的 Graphql 套件
- (主要以這個為主)https://github.com/cscolabear/rainy-to-do-app-api/tree/rebing/graphql-laravel
  - https://github.com/rebing/graphql-laravel

- https://github.com/cscolabear/rainy-to-do-app-api/tree/nuwave/lighthouse
  - https://github.com/nuwave/lighthouse

- client 端個人選用 https://github.com/f/graphql.js/
  - 用什麼方式都可以，`建議用 post 把 graphql request string 送出`
  - 目前 get, post 都是啟用狀態; config/graphql.php - schemas.method = ['get', 'post']

---


### graphql request example

 - #### fetch data
```graphql
query {
  products(
    limit: 2
    # page: 2
    order: {
      field: "price"
      order: DESC
    }
  )
  {
    data {
      id
      title
      price
      source {
        name
      }
      category {
        name
      }
    }
    total
    from
    to
  }
}
```

or http get request
```http
/graphql?query=query {products(limit:2 order:{field:"price" order:DESC}){data{id title price source{name} category{name}}total from to}}
```

response
```json
{
  "data": {
    "products": {
      "data": [
        {
          "id": 5,
          "title": "創客精神 - 北歐瘋手作燈工作坊",
          "price": 1800,
          "source": {
            "name": "niceday"
          },
          "category": {
            "name": "藝文手作"
          }
        },
        {
          "id": 1,
          "title": "【新北坪林】乘著 SUP 去旅行，北勢溪遊河趣！",
          "price": 1200,
          "source": {
            "name": "niceday"
          },
          "category": {
            "name": "愛上戶外"
          }
        }
      ],
      "total": 5,
      "from": 1,
      "to": 2
    }
  }
}
```


 - #### batch insert
```graphql
mutation {
  insertProducts(
    data: [
      {
      	source: "niceday"
        prefix_url: "//play.niceday.tw"
      	category: "愛上戶外"
      	title: "title 123"
      	description: "desc 123"
      	link: "cola.io/1234"
      	img: "//cola.io/abc.jpg"
      	price: "$ 1,234 起"
      }
    ]
  ) {
    affected_rows
  }
}
```

or http get request
```http
/graphql?query=mutation{insertProducts(data:[{source:"niceday" prefix_url:"//play.niceday.tw" category:"愛上戶外" title:"title 123" description:"desc 123" link:"cola.io/1234" img: "//cola.io/abc.jpg" price:"$ 1,234 起"}]){affected_rows}}
```

response
```json
{
  "data": {
    "insertProducts": {
      "affected_rows": 1
    }
  }
}
```