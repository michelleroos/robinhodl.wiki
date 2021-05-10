```js
const robinhodlSampleState = 

{
    entities: {
        coins: {
            1: {
                id: 1,
                name: "Bitcoin",
                symbol: "BTC"
            },
            2: {
                id: 2,
                name: "Etherium",
                symbol: "ETH"
            },
            3: {
                id: 3,
                name: "Synthetix",
                symbol: "SNX"
            },
            4: {
                id: 4,
                name: "Doguecoin",
                symbol: "DOGE"
            },
        },
        portfolio: {
            1: {
                id: 1,
                userId: 1,
                coinId: 3,
                numCoins: 1003
            },
            2: {
                id: 2,
                userId: 1,
                coinId: 4,
                numCoins: 520
            },
        },
        watchlist: {
            1: {
                id: 1,
                coinId: 1
            },
            2: {
                id: 2,
                coinId: 2
            }
        },
        transfer: {
            1: {
                id: 1,
                userId: 1,
                type: "deposit",
                amount: 10000
            },
            2: {
                id: 2,
                userId: 1,
                type: "withdrawal",
                amount: 9000
            },
        },
        order: {
            1: {
                id: 1,
                userId: 1,
                coinId: 3,
                amount: 100
            },
            2: {
                id: 2,
                userId: 1,
                coinId: 4,
                amount: 1000
            },
        },
    },
    session: {
        currentUser: {
            userID: 1,
            firstName: "Groot",
            lastName: "Groot",
            email: "iamgroot@marvel.com"
        }
    },
    ui: {
        modal: 'signup-offer',
        loading: 'true'
    },
    errors: {
        login: ['Incorrect email or password.'],
        order: ['Not Enough Buying Power.'],
        transfer: ['Something went wrong. Please contact your bank.']
    }
}
```