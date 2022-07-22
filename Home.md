Welcome to the API-Project-AirBnB wiki!

# Database Schema
![AirBnB_Clone_Schema_v2](https://user-images.githubusercontent.com/103216479/180556902-b1493309-71d5-4685-a8e8-e3d361d6bfd1.png)


***


# Redux State Shape - Pseudocode
```js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
        optionalOrderedList: []
    }
}
```

***

# Features List

### Feature: Spots - Required 1st feature with Full CRUD
Feature: Bookings
Feature: Reviews

***
