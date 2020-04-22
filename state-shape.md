```
{
	entities: {
            movies: {
                   1: {
                       id: 1,
                       year: 2009,
                       directorId: 3,
                       title: "The Proposal",
                       ratings: "PG-13"
                       }
                    },
            tv_shows: {
                    4: {
                       id: 4,
                       year: 2005,
                       creatorId: 12,
                       title: "How I Met your Mother",
                       ratings: "TV-14"
                        }
                      },
            castings: {
                    8: {
                       id: 8,
                       movieId: 1,
                       actorId: 5,
                        }
                      },
             actors: {
                    5: {
                       id: 5,
                       name: "Sandra Bullock"
                        },
                    3: {
                       id: 3,
                       name: "Anne Fletcher"
                        }
                      },
             episodes: {
                    10: {
                       id: 10,
                       seasonsId: 2,
                       title: "Single Stamina",
                        }
                      },
             seasons: {
                    2: {
                       id: 2,
                       tvShowId: 4,
                        }
                      },
             genres: {
                    2: {
                       id: 2,
                       type: "comedy"
                        }
                      },
             likes: {
                    7: {
                       likerId: 7,
                       movieId: 1,
                       tvShowId: 4
                        }
                      },
             myLists: {
                    7: {
                       userId: 7
                        }
                      },
             users: {
                    7: {
                       id: 7,
                       name: "John Smith",
                       accountId: 10
                        }
                      },
             accounts: {
                    10: {
                       id: 10,
                       email: "john_smith@gmail.com"
                        }
                      },
	},
	session: {
		currentUserId: 7
	},
	errors: {
		login: ["Incorrect email/password combination"]
	}
}
```
