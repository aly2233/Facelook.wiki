```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "guestyguest@yahoo.com",
                first_name: "Guesty",
                last_name: "Guest",
                birthday: "June 16th 1959",
                profilePic: "path/guest_profile.png",
                bannerPic: "path/guest_banner.png"
            },
            2: {
                id: 2,
                email: "pattyrobinson@oldmail.com",
                first_name: "Patty",
                last_name: "Robinson",
                birthday: "May 5th 1937",
                profilePic: "path/patty_profile.png",
                bannerPic: "path/patty_banner.png"
            },
            3: {
                id: 3,
                email: "spongebobsquarepants@krustykrab.com",
                first_name: "Spongebob",
                last_name: "Squarepants",
                birthday: "July 14th 1986",
                profilePic: "path/spongebob_profile.png",
                bannerPic: "path/spongebob_banner.png"
            }
        },
        posts: {
            1: {
                id: 1,
                body: "I can't find my nephew on this site",
                authorId: 2
            },
            2: {
                id: 2,
                body: "I love jellyfishing",
                authorId: 3
            },
            3: {
                id: 3,
                body: "Guesty guest guests guest guest",
                authorId: 1
            },
        },
        comments: {
            1: {
                id: 1,
                body: "I wonder if he likes Krabby Patties",
                authorId: 3,
                postId: 1
            },
            2: {
                id: 2,
                body: "Guest guest guest guest guest?",
                authorId: 1,
                postId: 1
            },
            3: {
                id: 3,
                body: "How is this sponge talking?",
                authorId: 2,
                postId: 2
            },
        },
        ui: {
            loading: true/false
        },
        errors: {
            login: ["Incorrect username or password"],
            postForm: ["Post cannot be blank"]
        },
        session: {
            currentUser: 1
        }
    }
}
```

