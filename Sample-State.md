```
{
    entities: {

        users: {
            1: {
                id: 1,
                email: 'hansaem_kim@hotmail.com',
                first_name: 'Hansaem',
                last_name: 'Kim'
            },
            2: {
                id: 2,
                email: 'francis_chan@gmail.com',
                first_name: 'Francis',
                last_name: 'Chan'
            },
        },

        posts: {
            1: {
                id: 1,
                body: 'Hello, My name is Hansaem Kim',
                user_id: 1
            },
            2: {
                id: 2,
                body: 'I challenge myself everyday to become a good developer',
                user_id: 1
            },
        },

        comments: {
            1: {
                id: 1,
                body: "Hi, Hansaem! I am Francis",
                user_id: 2,
                post_id: 1,
                parent_comment_id: null
            },
            2: {
                id: 2,
                body: 'Hey, Francis!',
                user_id: 1,
                post_id: 1,
                parent_comment_id: 1
            },
        },

        likes: {
            1: {
                id: 1,
                user_id: 2,
                post_id: 1 
            },
            2: {
                id: 2,
                user_id: 2,
                post_id: 2
            },
        }
    },

    ui: {
        modal: true
    },

    errors: {
        login: ["Invalid username/password. Please try again."],
        createPost: ["Post body cannot be blank"]
    },

    session: {
        currentUser: 11
    }
}
```