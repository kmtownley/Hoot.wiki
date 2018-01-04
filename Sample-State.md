    
    {       
      entities: {       
       users: {  
         1: {
           id: 1,
           username: 'Anthony Bourdaine',
           email: 'Abourd@gmail.com',
           imgUrl: 'http://instaprofile.com,
           reviews: [2, 5, 7, 9]
         },
         2: {
           id: 2,
           username: 'Padma Lakshmi',
           email: 'Padma@bravo.org',
           imgUrl: 'http://mypic.com,
           reviews: [3]
         },
         3: {
           id: 3,
           username: 'PadmaL',
           email: 'Padma@bravo.org',
           imgUrl: 'http://mypic.com,
           reviews: [1]
         },
         4: {
           id: 4,
           username: 'MassimoB'
           email: 'massimobetturo@yahoo.org'
           imgUrl: 'http://instaprofile.com'
           reviews: [8, 11, 15]
         } 
       }
       reviews {
         1:  {
           id: 1,
           body: 'Great service and good food. Lots of options and everything is veggie friendly!
           businessId: 2,
           authorIid: 3,
           starRating: 4
        },
         2: {
           id: 2 {
           body: ‘I usually love this place but recently it has been bleh.
           businessId: 1
           authorId: 1,
           starRating: 2 
         }
       }
       businesses { 
         1: {
           id: 1,
           name: ‘Ginger Root’,
           address: ‘802 Northampton Rd, New York City, NY, 10044,
           phoneNumber: '674-353-8798',
           cuisine: 'Traditional Thai',
           imgUrl: 'photify.com',
           reviewIds:  [1],
           rating: 4
         },
         2: {
           id: 2,
           name: ‘Silver Spoon’,
           address: ‘18 First Avenue, New York City, NY, 10032,
           phoneNumber: '674-353-8798',
           cuisine: 'Modern American',
           imgUrl: 'photify.com',
           reviewIds: [2],
           rating: 3
         } 
       }
       ui: {
         errors: {
           login: ["Sorry, the username provided does not match any in our records"],
           starRating: ["Please provide a star rating"],
           reviewBody: ["Please add a review before submitting"],  
         }
       }
         
       session: {
         currentUser { 
           username: 'PadmaL',
           id: 3,
           reviewedPostIds [3]
         }
       }     
     }      

