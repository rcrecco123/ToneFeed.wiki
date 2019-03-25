# Sample State
{
  
entities: {

    tracks: {

      1: {

        id: 1,

        title: "Track_1 by Ronald Crecco",

        authorId: 1,

         }

       2: {

        id: 2,

        title: "Track_2 by Ronald Crecco",

        authorId: 1,

       }

    },

    users: {

      1: {

        id: 1,

        username: "brandon_heat",

        track_ids: [1, 2],

        comment_ids: [1],

      },

      2: {

       id: 2,

       username: "maria",

       track_ids: [],

       comment_ids: [],

      }

    }

   comments: {

      1: {

        id: 1,

        author_id: 1,

        track_id: 1,

        body: "yoooooo this is FIRE!!!!!!"

       }
   
}

   }

   likes: {

       1: { 

       id: 1,

       user_id: 1
       
       track_id: 1

      },

      2: {

      id: 2,

      user_id: 2

      track_id: 2

     }

  },

  errors: {

    login: ["Invalid Username/Password"],

    comment: ["Comment cannot be blank"],

  },

  session: { currentUserId: 1 }

}