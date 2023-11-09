```javascript...
{
    session: {
            currentUser:"..."
        },
    entities:{
        users:{
            1:{
                id: 1,
                name: "Robert Lee",
                Username: "DispicableLee",
                tracks: [1,2],
                playlists: [1,2]
            },
            2:{
                id: 2,
                name: "Bob",
                Username: "another bob",
                tracks: [3,4],
                playlists: [3,4]
            }
        }
        tracks: {
            1:{
                name: "song blah blah",
                uploaderId: 1,
                url: "someurl"
                likes:[1,2,3]

            },
            2:{
                name: "song blah blah",
                uploaderId: 1,
                url: "someurl"
                likes:[]
            },
            3:{
                name: "song blah blah",
                uploaderId: 2,
                url: "someurl"
            },
            4:{
                name: "song blah blah",
                uploaderId: 2,
                url: "someurl"
            }
        }
        playlists: {
            1:{
                id: 1,
                name: "playlist blahg "
                uploaderId: 1,
                tracks: [1,2]

            },

            2:{
                id: 1,
                name: "playlist blahg "
                uploaderId: 1,
                tracks: [1,2]

            }
            3:{
                id: 3,
                uploaderId: 2,
                tracks:[3,4]
                likes: [3,4]
            }
            4:{
                id: 3,
                uploaderId: 2,
                tracks:[3,4]
                likes: [3,4]
            }
        }
        likes: {
            1:{
                id:1,
                userId: 1,
                trackId: 1,
                playlist:1
            }
            2:{
                id:1,
                userId: 1,
                trackId: 2,
                playlist:2
            }
            3:{
                id: 3,
                userId: 2,
                trackId: 3,
                playlistId: 3
            }
            4:{
                id: 4,
                userId: 2,
                trackId: 4,
                playlistId: 4
            }
        }
    },
    ui:{
        songIsPlayling: true/false
        loggedIn: true/false
    }
    errors: {
        login: ["Incorrect username/password combination"],
        trackForm: ["track must have a name"],
        playlistForm: ["playlist must have a name"]
    }
}
```