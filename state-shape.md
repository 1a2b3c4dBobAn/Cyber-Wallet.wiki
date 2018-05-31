const sampleState = {

    entities: {

    users: {
      1: {
        id: 1,
        userName: "Rich$Boi",
        email: "Rich$boi@ayeeeee.com",
        buyingPower: 2000000
      },

      2: {
        id: 2,
        userName: "Paper$Boi",
        email: "Paper$boi@ayeeeee.com",
        buyingPower: 1999000
      }
    },


    portfolios: {
      2: {
        id: 1,
        userId: 2,
        value: 1000,

        // holdings are  asset_id: size , key-value pairs
        // this object is dynamically updated by the Fills table.

        holdings: {
          5: 11,
          9: 30,
          20: 200
        }
      },

      2: {
        id: 2,
        userId: 1,
        value: 1000,

        // holdings are  asset_id: size , key-value pairs
        // this object is dynamically updated by the Fills table.

        holdings: {
          2: 10,
          4: 17,
          19: 20
        }
      }
    },


    watchlists: {
      1: {
        id: 1,
        userId: 1,

        // Watched assets are stored as an array of Asset.id values
        assetId: [7]
      },

      2: {
        id: 2,
        userId: 2,

        // Watched assets are stored as an array of Asset.id values
        assetId: [1]
      }
    },

    fills: {
      1191: {
        id: 1191,
        assetId: 4,
        portfolioId: 10,
        price: 200,
        size: 20,
        side: "sell",
        timestamp: 1519211811670
      },

      1192: {
        id: 1192,
        assetId: 1,
        portfolioId: 2,
        price: 100,
        size: 10,
        side: "buy",
        timestamp: 1519211811670
      }
    },
     
    prices: {
     1:{
       id: 1,
       asset_id: 2,
       function: TIME_SERIES_WEEKLY,
       close_prices: [9, 2, 5, 6, 6, 1, 3, 7 ]
       },

     2:{
       id: 1,
       asset_id: 10,
       function: TIME_SERIES_WEEKLY,
       close_prices: [100, 97, 95, 92, 95, 96, 94, 100, 97, 95, 92, 95, 96, 94, 92, 95, 96, 94,94,100, 97, 95 ,94, 92, 95, 96,]
       }
     },

    assets: {
      1: {
        id: 1,
        symbol: "ECORP",
        name: "E Corp",
        description: "E Corp is a multinational conglomerate that makes..",
        ceo: "Phillip Price",
        latestPrice: 100
        }
      }
     },

     ui: {
         loading: true/false
     },

      errors: {
        login: ["Password does not match email"],
        tradeForm: ["Insufficient buying power."],
        tradeForm: ["Insufficient number of assets."],
      },

     session: {
        id: 100,
        email: "test@test.com"
      }
  };