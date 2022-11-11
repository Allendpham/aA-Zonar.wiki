```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
   },
   servers: {
     all_servers: {
     1: {
         id: 1,
         name: "BobbyBob Server",
         preview_img: "https://example.jpg",
         ownerId: 1,
         users_ids: [1, 2, 3],
         channels_ids: [1, 2, 3]
      },
      2: {
         id: 2,
         name: "Gaming Fun",
         preview_img: "https://example.png",
         ownerId: 2,
         users_ids: [1, 2, 3],
         channels_ids: [1, 2, 3]
         },
      },
   },
      current_server: {
         id: 1,
         name: "BobbyBob Server",
         preview_img: "https://example.jpg
         ownerId: 1
         users_ids: [1, 2, 3],
         channels_ids: [1, 2, 3]
   },
   channels: {
      all_channels: {
      1: {
         id: 1,
         name: "Kitchen",
         serverId: 1
      },
      2: {
         id: 2,
         name: "Clean toilet",
         serverId: 1
       },
      },
   },
      current_channel: {
         id: 1,
         name: "Kitchen",
         serverId: 1,
         channel_messages_ids: [1, 2, 3]
   },
   messages: {
      1: {
         id: 1,
         userId: 1,
         channelId: 1,
         createdAt: 11/11/11
         updatedAt: 11/11/11
         message: "ayoooo"
      }, 
      2: {
         id: 2,
         userId: 2,
         channelId: 1,
         createdAt: 11/11/11
         updatedAt: 11/11/11
         message: "what"
      },
      3: {
         id: 3,
         userId: 1,
         channelId: 1,
         createdAt: 11/11/11
         updatedAt: 11/11/11
         message: "cool whip"
      }
   },
   private_chat: {
      all_private_chats: {
         1: {
            id: 1, 
            name: 'Testing'
         }, 2: {
            id: 2,
            name: 'Testing2'
         }
      },
      current_private_chat: {
            id: 2,
            name: 'Testing2',
            users_ids: [1, 2, 3],
            messages: [1, 2, 3]
      },
   },
   session: {
      user: {
         id: 1,
         username: 'Demo',
         email: 'example@test.io,
         phone_number: '123-456-7890',
         preview_img: 'https://my-face.jpg'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```