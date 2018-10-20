# Deploying Master Branch
The following is from the PDF of [Deployment Notes.pdf](https://github.com/apham42/WhatFits/blob/master/Deployment_Notes.pdf). 

Once the deadline has been reached we are not allowed to modify the master branch of our application. Some changes where needed to fully work on a production server.

## List of Modifications
The following files need to be modified (from master branch):

 - On Client
	 - Chat.vue (src/components/UserProfile/)
	 - Follows.vue (src/components/UserProfile/)
	 - User.js (src/store/modules/)
	 - Request.js (src/store/modules/)
	 - Index.js (src/router/)
	 - MainNavBar.vue (src/components/NavBar/)
 - On Server
	 -  Web.config (Whatfits/server/server/)

## The Modifications
 - **Chat.vue**

    - Line 59:
       - BEFORE:

          - ```javascript
            this.ws = new webSocket( 'ws://localhost/server/v1/chat/connect'+'?username=' + this.onlineUser)
            ```
        - AFTER:

           - ```javascript
             this.ws = new webSocket('wss://www.whatfits.social/server/v1/chat/connect'+'?username=' + this.onlineUser)
             ```
 - **Follows.vue**
    - Line 35:
       - BEFORE:

          - ```javascript
            url:'http://localhost/server/v1/follows/Addfollows',
            ```

          AFTER:

          - ```javascript
            url:'https://www.whatfits.social/server/v1/follows/Addfollows',
            ```
     - Line 64:
        - BEFORE:

           - ```javascript
              url: 'http://localhost/server/v1/follows/Deletefollows',
              ```

         - AFTER:

             - ```javascript
                url: 'https://www.whatfits.social/server/v1/follows/Deletefollows',
                ```
     - Line 94:
        - BEFORE:

           - ```javascript
              url: 'http://localhost/server/v1/follows/Isfollows',
              ```

         - AFTER:

             - ```javascript
                url: 'https://www.whatfits.social/server/v1/follows/Isfollows',
                ```
 - **IN STORE (src/store/modules/)**

    - **Request.js**
        - Line 3:
           - BEFORE:

              - ```javascript
                'Access-Control-Allow-Origin' :  'http://localhost:8080' ,
                ```

            - AFTER:

                - ```javascript
                   'Access-Control-Allow-Origin' :  'https://www.whatfits.social' ,
                   ```
         - Line 9:
            - BEFORE:

               - ```javascript
                  url:  'http://localhost/server/'
                  ```

             - AFTER:

                 - ```javascript
                    url:  'https://www.whatfits.social/server/'
                    ```
     - **User.js**

         - Line 8:
            - BEFORE:

               - ```javascript
                  profilepicture:  'http://localhost/images/profileImages/' ,
                  ```

             - AFTER:

                 - ```javascript
                    profilepicture:  'https://www.whatfits.social/images/profileImages/' ,
                    ```
 - **In ROUTER folder **
    - **Index.js**

       - Line 12:
          - Before:

             - ```javascript
                mode: 'history',
                ```

           - After:

               - ```javascript
                  //mode: 'history',
                  ```
 - **MainNavBar.vue**

    - Line 87: Allow to go back to your profile from mainnavbar
       - Before:

          - ```javascript
             this.$router.push('/profile')
             ```

        - After:

            - ```javascript
               this.$store.dispatch('actviewprofile',{ ViewProfile: this.$store.getters.getusername })
               location.reload ()
                this.$router.push('/profile' )
               ```
 - **In Server**

    - **Web.Config**

       - Before

         - ```xml
           <connectionStrings>
           <add name="WhatfitsDb" providerName="System.Data.SqlClient"
           connectionString="Data
           Source=tcp:webapp491a.database.windows.net,1433;Initial
           Catalog=WhatfitsDb;Persist Security Info=False;UserID=(See Key);Password=(See Key);MultipleActiveResultSets=False;Encryp
           t=True;TrustServerCertificate=False;Connection Timeout=30;"/>
           </connectionStrings>
           ```

       - After

         - ```xml
           <!-- SQL Connection String for Azure Database. -Rob -->
             < connectionStrings >
             		< add  name =  "WhatfitsDb"  providerName =  "System.Data.SqlClient"
             		connectionString =  "Data
             		Source=tcp:webapp491a.database.windows.net,1433;Initial
             		Catalog=WhatfitsDb;Persist Security Info=False;User
             		ID=(See Key);Password=(See Key);MultipleActiveResultSets=False;Encryp
             		t=True;TrustServerCertificate=False;Connection Timeout=30;" />
             </ connectionStrings >
           ```