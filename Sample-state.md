```js
{
    entities: {
        users: { },
        posts: { }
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
        fundsTransaction: ['Something went wrong. Please contact your bank.'],
        coinTransaction: ['Insufficient funds to make this transaction.']
    }
}
```