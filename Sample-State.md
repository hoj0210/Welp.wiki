```javascript
{
     entities: {
	 users: {
            1: {
                id: 1,
                fName: "Joey",
                lName: "Tribbiani",
                zipCode: 90210,
                reviews: [1, 3]
            },
            2: {
                id: 2,
                fName: "Phoebe",
                lName: "Buffay",
                zipCode: 90211,
                reviews: 2
            }
         },
	 businesses: {
            21: {
                id: 21,
                name: "Central Perk",
                address: "123 Central Park Road",
                state: "NY",
                city: "New York",
                zipCode: 90023,
                hoursOperation: "10AM to 1AM" [note to PM, not sure if this is the right datatype to use for hours of operation],
                phoneNum: 7143453355,
                website: "www.centralperk.com",
                priceRange: 35 [note to PM, whether or not this should be dollar sign instead],
                reviews: [1, 2],
                categories: [1, 3]
            },
            15: {
                id: 47,
                name: "Alessandro's",
                address: "123 Jamboree Road",
                state: "NY",
                city: "New York",
                zipCode: 90023,
                hoursOperation: "1PM to 11PM" [note to PM, not sure if this is the right datatype to use for hours of operation],
                phoneNum: 2123334444,
                website: "www.alessandros.com",
                priceRange: 50 [note to PM, whether or not this should be dollar sign instead],
                reviews: 3,
                categories: 2
            }
         },
         reviews: {
            1: {
                id: 1,
                rating: 4.5,
                message: "The smelly cat singing lady makes this cafe so awesome",
                user_id: 1,
                business_id: 21
            },
            2: {
                id: 2,
                rating: 3,
                message: "There's always a group of six people that takes the best spot in the cafe",
                user_id: 2,
                business_id: 21
            },
            3: {
                id: 3,
                rating: 5,
                message: "Crazy chef, amazing Italian food!",
                user_id: 1,
                business_id: 47
            }
         },
         categories: {
            1: {
                id: 1,
                name: "Coffee"
            },
            2: {
                id: 2,
                name: "Restaurant"
            },
            3: {
                id: 3,
                name: "Study Spots"
            }
         }
     },
     ui: {
	loading: true/false
     },  
     errors: {
	login: ["Incorrect email and/or password"],
		review: ["Must fill in the stars", "Message cannot be blank"] 
     },
     session: {
	currentUser: 6
     }
}

