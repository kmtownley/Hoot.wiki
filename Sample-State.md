    
    {       
      entities: {       
       users: {  
         1: {
           id: 1,
           username: 'Anthony Bourdaine',
           email: 'Abourd@gmail.com',
           img_url: 'http://instaprofile.com,
           reviews: [2, 5, 7, 9]
         },
         2: {
           id: 2,
           username: 'Padma Lakshmi',
           email: 'Padma@bravo.org',
           img_url: 'http://mypic.com,
           reviews: [3]
         },
         3: {
           id: 3,
           username: 'PadmaL',
           email: 'Padma@bravo.org',
           img_url: 'http://mypic.com,
           reviews: [1]
         },
         4: {
           id: 4,
           username: 'MassimoB'
           email: 'massimobetturo@yahoo.org'
           img_url: 'http://instaprofile.com'
           reviews: [8, 11, 15]
         } 
       }
       reviews {
         1:  {
           id: 1,
           body: 'Great service and good food. Lots of options and everything is veggie friendly!
           business_id: 2,
           author_id: 3,
           star_rating: 4
        },
         2: {
           id: 2 {
           body: ‘I usually love this place but recently it has been bleh.
           business_id: 1
           author_id: 1,
           star_rating: 2 
         }
       }
       businesses { 
         1: {
           id: 1,
           name: ‘Ginger Root’,
           address: ‘802 Northampton Rd, New York City, NY, 10044,
           reviews:  [1]
         },
         2: {
           id: 2,
           name: ‘Silver Spoon’,
           address: ‘18 First Avenue, New York City, NY, 10032,
           reviews: [2]
         } 
       }
       ui: {
         errors: {
           login: ["Sorry, the username provided does not match any in our records"],
           star_rating: ["Please provide a star rating"],
           review_body: ["Please add a review before submitting"],  
         }
       }
         
       session: {
         current_user { 
           username: 'PadmaL',
           id: 3,
           reviewed_post_ids [3]
         }
       }     
     }      

