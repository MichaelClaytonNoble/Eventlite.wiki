```javascript...```)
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
        location: "Bethel Woods, New York",
        address: "200 Hurd Rd, Bethel, NY, 12720,
        venue: "Woodstock Fairgrounds",
        recurring: False,
        start: 2015-08-29 12:00:00 -5:00,
        end: 2015-09-03 12:00:00 -5:00,
        displayStart: true,
        displayEnd: true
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
        displayStart: true,
        displayEnd: false
      }
    },
    eventsByCategory: {
      1: {
        id: 1,
        name: "Community",
        event: ["Butterfly Exhibit"]
      },
      2: {
        id: 2,
        name: "Music",
        event: ["Mysteryland 2015"]
      }
    },
    followsParallelToUser: {
      1: {
        id: 1,
        events: ["Butterfly Exhibit"]
      },
      2: {
        id: 2,
        events: ["Mysteryland 2015"]
      }
    },
    ticketsParralelToUser: {
      1: {
        id: 1,
        quantity: 10000,
        price: 450,
        name: "General Admission",
        event_id: 1
      },
      2: {
        id: 2,
        quantity: 200,
        price: 30,
        name: "All Week General Admission",
        event_id: 2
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