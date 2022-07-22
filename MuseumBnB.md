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

## Feature: Spots - Full CRUD Required
* Get all Spots
* Get all Spots owned by the Current User
* Get details of a Spot from an id
* Create a spot
* Edit a spot
* Delete a spot

## Feature: Reviews
* Get all Reviews of the Current User
* Get all Reviews by a Spot's id
* Create a Review for a Spot based on the Spot's id
* Edit a Review
* Delete a Review


***
