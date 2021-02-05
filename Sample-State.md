```javascript)
```javascript)
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "mako.nobo@protonmail.com",
        password_digest: "toheu932hcrpoeu89oeu7oe7ui67ui67",
        session_token: "oteuhoeu8g3chouotudh8"
      },
      2: {
        id: 2,
        email: "hasret.ozturk@rit.edu",
        password_digest: "othotoehitukm93chu829g238p32g90g32",
        session_token: "oecuhou89gk8ix8gex89o"
      },
      3: {
        id: 3, 
        email: "doggydoggy@email.gov",
        password_digest: "ohteu98oeug8ig98goeu897",
        session_token: "oteuheu8guixxhgi8oeuh"
      }
    },
    events: {
      1: {
        id: 1,
        title: "Mysteryland 2015",
        description: "Music festival in the beautiful Bethel Woods, Woodstock Fairgrounds",
        location: "Bethel Woods, New York",
        address: "200 Hurd Rd, Bethel, NY, 12720,
        venue: "Woodstock Fairgrounds",
        recurring: False,
        start: 2015-08-29 12:00:00 -5:00,
        end: 2015-09-03 12:00:00 -5:00,
        display_start: true,
        display_end: true,
        creator_id: 2
      },
      2: {
        id: 2,
        title: "Butterfly Exhibit",
        description: "Beautiful Butterfly exhibit watch them fly around",
        location: "Rochester, New York",
        address: 1 Manhattan sq, Rochester, NY, 14607,
        venue: "Musuem of Play",
        recurring: true,
        start: 2011-01-14 09:00:00 -5:00,
        display_start: true,
        display_end: false,
        creator_id: 1
      }
    },
    categories: {
      1: {
        id: 1,
        name: "Business"
      },
      2: {
        id: 2,
        name: "Food & Drink"
      },
      3: {
        id: 3,
        name: "Health"
      },
      4: {
        id: 4,
        name: "Community"
      },
      5: {
        id: 5,
        name: "Music"
      },
      6: {
        id: 6,
        name: "Charity & Causes"
      }
    },
    event_categories: {
      1:{
        id: 1,
        event_id: 1,
        category_id: 5
      },
      2:{
        id: 2,
        event_id: 2,
        category_id: 4
      }
    },
    follows: {
      1: {
        id: 1,
        user_id: 1,
        event_id: 1
      },
      2: {
        id: 2,
        user_id: 1,
        event_id: 2
      }
    },
    tickets: {
      1: {
        id: 1,
        quantity: 10000,
        price: 450,
        name: "General Admission",
        event_id: 1
      },
      2: {
        id: 2,
        quantity: 1000,
        price: 900,
        name: "General Admission & Camping",
        event_id: 1
      },
      3: {
        id: 3,
        quantity: 200,
        price: 15.25,
        name: "All Day General Admission",
        event_id: 2
      },
      4: {
        id: 4,
        quantity: 200,
        price: 30,
        name: "All Week General Admission",
        event_id: 2
      }
    },
    users_tickets: {
      1: {
        id: 1,
        user_id: 1,
        ticket_id: 1
      },
      2: {
        id: ,
        user_id: 2,
        ticket_id: 4
      }
    }
  },
  session: {
    currentUser: 1
  },
  ui: {
    modalOpen: true
  },
  errors: {
    userErrors: [],
    sessionErrors: [],
    postErrors: []
  }
}