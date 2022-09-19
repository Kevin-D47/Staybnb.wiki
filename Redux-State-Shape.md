```store = {
  session: {
    user: {
      id, username, email,
    },
  },
  spots: {
    allSpots: [
      [spotId]: {
        id, ownerId, name, city, state, country, lat, lng, description, price, previewImage, avgRating,   
      },
    ],
    spotDetails: {
      id, ownerId, name, city, state, country, lat, lng, description, price, previewImage, avgRating, 
      Owner: { id, firstName, lastName },
      Images: [{ id, imageableId, url }],
    },
  },
  reviews: {
    spot: {
      [reviewId]: {
        id, spotId, userId, review, stars,   
        User: { id, firstName, lastName },
        Images: [{ id, imageableId, url }],
      },
    },
  },
};```