```js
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
                coinid: 3,
                numCoins: 1003
            },
            2: {
                id: 2,
                userId: 1,
                coinid: 4,
                numCoins: 520
            },
        },
        watchlist: {
            id: 1, 
            userId: 1
        },
        fundTransaction: {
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
                amount: 4000
            },
        },
        coinTransaction: {
            1: {
                id: 1,
                userId: 1,
                coin: "SNX",
                amount: 100
            },
            2: {
                id: 2,
                userId: 1,
                coin: "BTC",
                amount: 5
            },
        },
    },
    session: {
        userID: 1,
        firstName: "Groot",
        lastName: "Groot",
        email: "just_groot@marvel.com"
    },
    ui: {
        modal: 'signup-offer',
        loading: 'true'
    },
    errors: {
        signin: ['Incorrect email or password.'],
        signup: [['Field cannot be blank.'], ['Username already taken.']],
        fundTransaction: ['Something went wrong. Please contact your bank.'],
        coinTransaction: ['Insufficient funds to make this transaction.']
    }
}
```