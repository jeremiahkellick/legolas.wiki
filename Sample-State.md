```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'jeremiah@jeremiahkellick.com',
        firstName: 'Jeremiah',
        lastName: 'Kellick',
        balanceCents: 100000000
      },
      2: {
        id: 2,
        email: 'aragorn@gondor.com'
        firstName: 'Aragorn',
        lastName: 'son of Arathorn',
        balanceCents: 100000000000
      }
    },
    transactions: {
      1: {
        id: 1,
        userId: 2,
        symbol: 'AAPL',
        shares: 10,
        time: '2017-05-01T07:00:00.000Z'
      },
      2: {
        id: 2,
        userId: 2,
        symbol: GOOG,
        shares: 20
        time: '2018-10-04T05:57:18.925Z'
      },
      3: {
        id: 3,
        userId: 2,
        symbol: AAPL,
        shares: -5
        time: '2018-10-04T05:57:18.925Z'
      }
    },
    stocks: {
      aapl: {
        price: 224.29,
        charts: {
          '1y': { /* API response */ },
          '5y': { /* API response */ }
        }
      }
    },
    watches: {
      1: {
        userId: 1,
        symbol: 'AAPL'
      },
      2: {
        userId: 1,
        symbol: 'GOOG'
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"]
  },
  session: { currentUserId: 25 }
}
```
