# Sample State 

    {
      entities: {
        events: {
          1: {
            id: 1,
            organizer_id:14,  // a foreign key for user.id 
            title: 'Halloween Party in Prospect Park',
            location: 'Prospect Park',
            start_date: 'October 31 2017', 
            end_date: 'October 31 2017',
            start_time: '6:00 pm', 
            end_time: '10:00 pm',
            category: 1,  // category id 
            ticket_type: 'free',
            price: '0.00',
            img_url: 'http...',
            attendees: [12,34,56] // user_ids 
          },
          2: {
            id: 2,
            organizer_id: 11, // a foreign key for user_id
            title: 'Comedy at Dusk',
            location: 'Jack\'s on fifth ',
            start_date: 'November 23 2017',
            end_date: 'November 23 2017',
            start_time: '6:00 pm',
            end_time: '10:00pm',
            description: 'Come and see the best up and coming talent NYC has to offer',
            category: 7, // category id 
            ticket_type: 'Paid',
            price: '40.00',
            img_url: 'http...',
            attendees: [1,2,3,4,5] // user_ids//
          }
        },
        users: {  
          2: {
            first_name: 'Allison,
            last_name: 'Micheals',
            users_live_events: [43,54,87], // event ids 
            users_past_live_events: [55,90,97] // event ids 
          },
          11: {
             email: 'rick@rick.com',
            first_name: 'Richard',
            last_name: 'Richardson',
            saved_events: [1,2,52], // event ids
            upcoming_event: [3,6], // event ids
            past_event: [12,34,26], // event ids
            current_users_live_events: [7,8,90],
            current_user_past_live_events: [24,33,62]
          }
        },
       categories: { 
         1:{
           id: 1,
           name: 'community'
         },
         2:{
           id: 2,
           name: 'holiday'
         },
         3: {
           id: 3
           name: 'music'
         } 
        } 
      },
      session: {
       11: {
            current_user_id: 11
         },
      }
      errors : {
        login: ["Incorrect username/password combination"],
        registration_form: ['Cannot leave Credit Card Number Blank'],
        create_event_form: ['Cannot leave event type blank']
      },
      ui: {
        loading: true/false
      }
    }
