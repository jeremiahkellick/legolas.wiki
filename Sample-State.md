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
    portfolios: {
      1: {
        id: 1,
        userId: 2,
        startTime: '2017-05-01T07:00:00.000Z'
      },
      2: {
        id: 2,
        userId: 2,
        startTime: '2018-10-04T05:57:18.925Z'
      }
    },
    shareOwnerships: {
      1: {
        id: 1,
        portfolioId: 1,
        companySymbol: 'AAPL',
        shares: 10
      },
      2: {
        id: 2,
        portfolioId: 2,
        companySymbol: 'AAPL',
        shares: 10
      },
      3: {
        id: 3,
        portfolioId: 2,
        companySymbol: GOOG,
        shares: 20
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
        companySymbol: 'AAPL'
      },
      2: {
        userId: 1,
        companySymbol: 'GOOG'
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