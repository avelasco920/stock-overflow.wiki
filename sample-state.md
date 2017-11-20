```javascript
{  
  entities: {  
    companies: {  
      16: {  
        id: 16,
        name: "Apple",
        symbol: "AAPL",
        market_price: 169.94,
        ceo: "Tim Cook",
        founding_year: 1976,
        employees: 10,000+,
        hq_location: "Cupertino, CA",
        biography: "Apple Inc. is an American multinational technology company headquartered in Cupertino, California that designs, develops, and sells consumer electronics, computer software, and online services.",
        current_user_watching: true,
      },
      629: {  
        id: 629,
        name: "Alphabet",
        symbol: "GOOG",
        market_price: 1018.90,
        current_user_watching: true,
      },
      513: {  
        id: 513,
        name: "Facebook",
        symbol: "FB",
        market_price: 178.85,
        current_user_watching: true,
      },
    },
    user: {
      57: {
        id: 57,
        username: "angel_investor",
        email: "angel_investor123@gmail.com",
        contact_number: "415-555-5555",
        stocks_value: 3164.62,
        cash_value: 281.25,
        portfolio_value: 3445.87,
        img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg",
        shares_owned: { 
          16: 10, 
          513: 30,
          629: 18, 
          828: 12
        },
        companies_watching: [16, 214, 417, 513, 629, 828, 1236, 1522, 2335]
      }
    }
  },
  ui: {
    loading: true/false,
    company: 16,
  },
  errors: {
    login: ["Incorrect username/password combination."],
    tradeForm: ["You don't have enough buying power to make the purchase."],
    tradeForm: ["You don't have that many shares to sell."],
  },
  session: {
    currentUser: {
      id: 57,
      username: "angel_investor",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg",
    }
  }
}
```