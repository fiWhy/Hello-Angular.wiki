# Main menu in header
To work with header menu, you need to make changes in [menu service](https://github.com/fiWhy/Hello-Angular/tree/master/app/core/services/menu). Head menu loop expects to receive an array with like in the next structure: 
[
                {
                    "title": 'Dashboard',
                    "icon": 'icon-dashboard',
                    "state": 'admin.dashboard',
                    "link": '/dashboard'
                },
                {
                    "title": 'Drops',
                    "icon": 'icon-long-arrow-down',
                    "nextLevel": [
                        {
                            "title": 'Login',
                            "icon": 'icon-dashboard',
                            "state": 'admin.login',
                            "link": '/login',
                        }
                    ]
                }
            ]

You can use this service to load another menu data.
Just change [menu.service.js](https://github.com/fiWhy/Hello-Angular/blob/master/app/core/services/menu/menu.service.js) and [menu.resource.js](https://github.com/fiWhy/Hello-Angular/blob/master/app/core/services/menu/resource/menu.resource.js) files.