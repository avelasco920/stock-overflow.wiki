```javascript
{  
  entities: {  
    companies: {  
      16: {  
        id: 16,
        name: "Apple",
        symbol: "AAPL",
        marketPrice: 169.94,
        ceo: "Tim Cook",
        founding_year: 1976,
        employees: 10,000+,
        hqLocation: "Cupertino, CA",
        biography: "Apple Inc. is an American multinational technology company headquartered in Cupertino, California that designs, develops, and sells consumer electronics, computer software, and online services.",
        num_shares_owned: 10,
        current_user_watching: true,
      },
      629: {  
        id: 629,
        name: "Alphabet",
        symbol: "GOOG",
        marketPrice: 1018.90,
        num_shares_owned: 18,
        currentUserWatching: true,
      },
      513: {  
        id: 513,
        name: "Facebook",
        symbol: "FB",
        market_price: 178.85,
        numSharesOwned: 30,
        currentUserWatching: true,
      },
    },
    user: {
      57: {
        id: 57,
        username: "angel_investor",
        email: "angel_investor123@gmail.com",
        contactNumber: "415-555-5555",
        stocksValue: 3164.62,
        cashValue: 281.25,
        portfolio_value: 3445.87,
        img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg",
        sharesOwned: { 
          16: 10, 
          513: 30,
          629: 18, 
          828: 12
        },
        companies_watching: [16, 214, 417, 513, 629, 828, 1236, 1522, 2335]
      }
    }
    newsArticles: {
      28: {
        id: 28,
        publisher: "New York Times",
        title: "Equifax’s Maddening Unaccountability",
        body: "I don’t doubt the company regrets what happened. But I don’t think it cares that much either.",
        publishDate: "09/11/2017",
        imgUrl: "https://static01.nyt.com/images/2017/09/12/opinion/12zeynepWeb/12zeynepWeb-master768.jpg",
        urlSource: "https://www.nytimes.com/2017/09/11/opinion/equifax-accountability-security.html?rref=collection%2Ftimestopic%2FFinances&action=click&contentCollection=timestopics&region=stream&module=stream_unit&version=latest&contentPlacement=10&pgtype=collection"
      },
      32: {
        id: 32,
        publisher: "Forbes",
        title: "GOP Tax Bill Is The End Of All Economic Sanity In Washington",
        body: "There's no economic justification whatsoever for a tax cut at this time. U.S. GDP is growing, unemployment is close to 4 percent (below what is commonly considered "full employment"), corporate profits are at record levels and stock markets are soaring. It makes no sense to add any federal government-induced stimulus to all this private sector-caused economic activity, let alone a tax cut as big as this one.",
        publishDate: "11/19/2017",
        imgUrl: "https://specials-images.forbesimg.com/imageserve/755b1102fbda407a886cfc10383ad6bf/960x0.jpg?fit=scale",
        urlSource: "https://www.forbes.com/sites/stancollender/2017/11/19/gop-tax-bill-is-the-end-of-all-economic-sanity-in-washington/"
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
      id: 57
    }
  }
}
```