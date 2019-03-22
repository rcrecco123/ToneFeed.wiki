# Sample State
{
  
entities: {

    tracks: {

      1: {

        id: 1,

        title: "Track_1 by Ronald Crecco",

        authorId: 1,

       }

    },

    users: {

      1: {

        id: 1,

        username: "brandon_heat",

        track_ids: [1],

        comment_ids: [1],

      },

    }

   likes: {

       track_id: 1

    }

  },

  errors: {

    login: ["Invalid Username/Password"],

    comment: ["Comment cannot be blank"],

  },

  session: { currentUserId: 1 }

}