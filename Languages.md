# Inject languages in your modules
You can see example in [login module](https://github.com/fiWhy/Hello-Angular/tree/master/app/modules/login).
As you could see, you need to create config and languages folders, then create <your-module-name>.config.js file in config dir. 
Example of config file you could see in [login.config.js](https://github.com/fiWhy/Hello-Angular/blob/master/app/modules/login/config/login.config.js).
All languages files in login modules was called <languages-short-name>.json and placed in languages dir. Translations must be placed in json format.

Global language setting you could change in [config.js](https://github.com/fiWhy/Hello-Angular/blob/master/app/core/config/config.js) file.
Language initialization placed in [app.service.js](https://github.com/fiWhy/Hello-Angular/blob/master/app/core/services/app/app.service.js) file.