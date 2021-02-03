```javascript)
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "mako.nobo@protonmail.com"
      },
      2: {
        id: 2,
        email: "hasret.ozturk@rit.edu"
      },
      3: {
        id: 3, 
        email: "doggydoggy@email.gov"
      }
    },
    events: {
      1: {
        id: 1,
        title: "Mysteryland 2015",
        description: "Music festival in the beautiful Bethel Woods, Woodstock Fairgrounds",
        ticket_id: 1,
        event_details_id: 1
      },
      2: {
        id: 2,
        title: "Butterfly Exhibit",
        description: "Beautiful Butterfly exhibit watch them fly around",
        ticket_id: 2,
        event_details_id: 2
      }
    },
    event_details: {
      1: {
        id: 1,
        location: "Bethel Woods, New York",
        address: "200 Hurd Rd, Bethel, NY, 12720,
        venue: "Woodstock Fairgrounds",
        category: "Music", 
        recurring: False,
        start: 2015-08-29 12:00:00 -5:00,
        end: 2015-09-03 12:00:00 -5:00,
        display_start: true,
        display_end: true
      },
      2: {
        id: 2,
        location: "Rochester, New York",
        address: 1 Manhattan sq, Rochester, NY, 14607,
        venue: "Musuem of Play",
        category: "Community",
        recurring: true,
        start: 2011-01-14 09:00:00 -5:00,
        display_start: true,
        display_end: false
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
        user_id: 1,
        event_id: 1
      },
      2: {
        id: 2,
        quantity: 1000,
        price: 900,
        name: "General Admission & Camping",
        user_id: 1,
        event_id: 1
      },
      3: {
        id: 3,
        quantity: 200,
        price: 15.25,
        name: "All Day General Admission",
        user_id: 2,
        event_id: 2
      },
      4: {
        id: 4,
        quantity: 200,
        price: 30,
        name: "All Week General Admission",
        user_id: 2,
        event_id: 2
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