# Sample State
``` js
{
    entities: {
        users: {
            8: {
                id: 8,
                firstName: "Patrick",
                lastName: "Fermenter",
                email: "afermenter@gmail.com",
                primaryLocation: "New York"
            },
            16: {
                id: 16,
                firstName: "Jocelyn",
                lastName: "Shins",
                email: "jshins@gmail.com",
                primaryLocation: "Los Angeles"
            },
            25: {
                id: 25,
                firstName: "Johnny",
                lastName: "Roads",
                email: "jroads@gmail.com",
                primaryLocation: "Los Angeles"
            }
        },
        restaurants: {
            1: {
                id: 1,
                name: "Tulip Apothecary",
                ownerId: 8,
                email: "tapoth@gmail.com",
                address: "4783 Old Broadway",
                city: "New York",
                state: "NY",
                zip: "10027"
            },
            5: {
                id: 5,
                name: "Cafe Wonderful",
                ownerId: 16,
                email: "cwonder@gmail.com",
                address: "540 Rose Ave",
                city: "Los Angeles",
                state: "CA",
                zip: "90291"
            }
        },
        favorites: {
            2: {
                id: 2,
                userId: 8,
                restaurantId: 5
            },
            7: {
                id: 7,
                userId: 25,
                restaurantId: 25
            }
        },
        reviews: {
            1: {
                id: 1,
                rating: 5,
                review: "I loved the service and spicy pork",
                reservationId: 3,
                userId: 8,
                restaurantId: 5,
                imgUrl: "https://imagesvc.meredithcorp.io/v3/mm/image?url=https%3A%2F%2Fstatic.onecms.io%2Fwp-content%2Fuploads%2Fsites%2F9%2F2020%2F04%2F16%2Fspicy-cumin-braised-pork-FT-RECIPE0520-1.jpg"
            },
            2: {
                id: 2,
                rating: 3,
                review: "My food was tasty but parking was hard to find",
                reservationId: 5,
                userId: 25,
                restaurantId: 5,
            } [for PM: no image as it's not required to submit a review]
        },
        businessHours: {
            1: {
                id: 1,
                date: 0, [for PM: .getDay() to return 0-6 day of the week],
                openAt: 8, [for PM: will need to determine how to add in minutes],
                closeAt: 22,
                restaurantId: 5
            },
            6: {
                id: 6,
                date: 5,
                openAt: 10,
                closeAt: 20,
                restaurantId: 5
            }
        },
        timeslots: {
            3: {
                id: 3,
                date: Mon, 11 Jan 2021 20:00:00 UTC +00:00,
                duration: 2, [for PM: represents a 2 hour block],
                available: false, [for PM: booked to reservation 1 below, set to not available]
                business_hours_id: 1
            },
            25: {
                id: 3,
                date: Wed, 13 Jan 2021 10: 00: 00 UTC +00: 00,
                duration: 2,
                available: true,
                business_hours_id: 6
            }

        },
        reservations: {
            1: {
                id: 1,
                date: Mon, 11 Jan 2021,
                time: 20: 00: 00 UTC +00: 00,
                party_size: 4,
                timeslot_id: 3
            },
            6: {
                id: 6,
                date: Mon, 18 Jan 2021,
                time: 14: 00: 00 UTC +00: 00,
                party_size: 2,
                timeslot_id: 18
            }
        },
        restaurantCategories: {
            1: {
                id: 1,
                name: "Sichuan"
            },
            6: {
                id: 6,
                name: "Seafood"
            },
            12: {
                id: 12,
                name: "French"
            }
        },
        restaurantCategoryJoins: {
            1: {
                id: 1,
                restaurantCategoryId: 6,
                restaurantId: 1
            },
            18: {
                id: 18,
                restaurantCategoryId: 1,
                restaurantId: 5
            }
        },
        menu: {
            2: {
                id: 2,
                name: "Lunch",
                restaurantId: 1
            },
            4: {
                id: 4,
                name: "Dinner",
                restaurantId: 1
            }            
        },
        menuCategories: {
            1: {
                id: 1,
                name: "Desset",
                menuId: 2
            },
            2: {
                id: 2,
                name: "Main",
                menuId: 2
            },
            4: {
                id: 4,
                name: "Starter",
                menuId: 2
            }            
        },
        items: {
            1: {
                id: 1,
                name: "Mala Pot",
                description: "A spicy pot of assorted meats, vegetables and noodles",
                price: 29.99,
                imgUrl: "https://futuredish.com/wp-content/uploads/2020/06/Mala-Xiang-Guo-2.jpg"
            },
            2: {
                id: 2,
                name: "Tofu",
                description: "Fried in garlic chili oil",
                price: 12.99
            }, [for PM: image left out to show items can be added without]
            3: {
                id: 3,
                name: "Seared Tuna",
                description: "Fresh catch of the day and lightly seared to lock in flavor",
                price: 34.99,
                imgUrl: "https://hips.hearstapps.com/hmg-prod.s3.amazonaws.com/images/190226-seared-tuna-435-1552085484.jpg"               
            },
            4: {
                id: 4,
                name: "Mama Burger",
                description: "Mama's famous smokehouse burger, served with fries and a mothers love",
                price: 9.99,
                imgUrl: "https://static.wikia.nocookie.net/allenandwright/images/7/72/56_Mama_Burger.jpg/revision/latest/scale-to-width-down/340?cb=20180124000242"
            },
            7: {
                id: 7,
                name: "Chocolate Cake",
                description: "Rich, chocolatey heaven on a plate. Served with a side of ice cream",
                price: 7.99                
            }                                    
        },
        menuItemsJoins: {
            1: {
                id: 1,
                menuCategoryId: 2,
                itemId: 3
            },
            2: {
                id: 2,
                menuCategoryId: 4,
                itemId: 3
            }, [for PM: same food item can belong to multiple categories]
            4: {
                id: 4,
                menuCategoryId: 1,
                itemId: 7
            },
            6: {
                id: 6,
                menuCategoryId: 4,
                itemId: 1
            } [for PM: same category will have multiple food items]                        
        },
    },
    ui: {
        loading: true/false,
        modal: true/false [for PM: the login/signup popup]
    },
    errors: {
        session: ["Incorrect username/password combination"],
        userCreation: ["Please fill out all require fields"],
        restaurantCreation: ["Please enter a valid email"],
        reviews: ["Please enter a rating"],
        businessHours: ["Opening time must be before closing time"],
        reservations: ["There are currently no available timespots with 2 hours of your desired reservation"],
        itemCreation: ["You must fill out a price for your item"]
    },
    session: { currentUserId: 8 }
}
```