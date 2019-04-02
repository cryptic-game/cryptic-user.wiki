# cryptic-user
### Python Microservice for the community project Cryptic-User
##### Explanation of dict keys:
1. **user_uuid** is the unique identifier for a user account in the game.
2. **name** is the username of the player.
3. **country** is the country of the player.
4. **description** is the description in the user profile which can be changed.
5. **hacks** is the number of hacks the player performed in total.
6. **cluster** is the id of the cluster of the user or null if the user is not in a cluster.

* Use Endpoint **'create'** and the following dict format to create a user profile.

    ***input:***

        {
            "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e",
            "name": "SomeUser123",
            "country": "Germany"
        }

    ***returns:***

        {
            "user_response": {
                "success": "Profile has been created.",
                "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e",
                "name": "SomeUser123"
            }
        }

    Or if the user already has a profile:

        {
            "user_response": {
                "error": "Profile already exists for this user."
            }
        }

* Use Endpoint **'get'** and the following dict format to get the profile of a user.

    ***input:***

        {
            "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e"
        }

    ***returns:***

        {
            "user_response": {
                "success": {
                    "registered": 1554230034915,
                    "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e",
                    "country": "Germany",
                    "cluster_id": null,
                    "name": "SomeUser123",
                    "num_hacks": 0,
                    "description": ""
                }
            }
        }

* Use Endpoint **'description'** and the following dict format to update the profile description.

    ***input:***

        {
            "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e",
            "description": "Hello World!"
        }

    ***returns:***

        {
            "user_response": {
                "success": "Description has been updated.",
                "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e"
            }
        }

* Use Endpoint **'hacks'** and the following dict format to update the number of hacks of the user.

    ***input:***

        {
            "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e",
            "hacks": 1337
        }

    ***returns:***

        {
            "success": "Number of hacks has been updated.",
            "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e"
        }

* Use Endpoint **'cluster'** and the following dict format to update the cluster of the user.

    ***input:***

        {
            "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e",
            "cluster": 42
        }

    ***returns:***

        {
            "success": "Cluster has been updated.",
            "user_uuid": "12961f02-2469-4777-9ce4-3eae82359a8e"
        }

* If there is no user with this **'user_uuid'**:

    ***returns:***

        {
            "user_response": {
                "error": "Invalid user_uuid."
            }
        }

