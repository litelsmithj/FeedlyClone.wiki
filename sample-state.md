{
  entities: {
    feeds: {
      1: {
        id: 1,
        name: "Cryptocurrency", 
        layout: "title-only", # magazine (default), cards, article
        sort: "most_popular" # popular+latest (default), latest, oldest
      },
      2: {
        id: 2,
        name: "Business", 
        layout: "magazine",
        sort: "popular+latest"
      },
      3: {
        id: 3,
        name: "FinTech", 
        layout: "cards",
        sort: "latest"
      }
    },
    users: {
      1: {
        id: 1,
        username: "goldenGoose",
        email: "litelsmithj@gmail.com"       
      },
      2: {
        id: 2,
        username: "john_cena",
        email: "jcena@wwe.com"
      }
    },
    sources: {
        1: {
           id: 1, 
           name: "Vitalik Buterin",
           type: "person", #group
           publisher: "Bitcoin Magazine",
           public: true,
           website_link: "ethereum.com"
        },
        2: {
           id: 2, 
           name: "All in Pod",
           type: "group",
           publisher: "Independent",
           public: true,
           website_link: "allinpodcast.com"
        }
    },
    articles: {
        1: {
           id: 1, 
           title: "Why Bitcoin is cool",
           body: "good good nothing but good", 
           source_id: 1,
           feed_id: 1,
           website_link: "ethereum.com/bitcoin"
        },
        2: {
           id: 2, 
           title: "China vs USA",
           body: "we're all fucked", 
           source_id: 2,
           feed_id: 2,
           website_link: "allinpodcast.com/CHIIINA"
        },
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username and/or password"],
    articleForm: ["Article cannot be blank"],
  },
  session: { currentUserId: 1 }
}