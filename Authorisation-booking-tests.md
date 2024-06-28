Testing took place on [deployed heroku site](https://nags-with-notions-f8a098968cba.herokuapp.com/)

**Only logged users should be able to add a booking**

### Non logged in user
Expect: As a 'not-logged-in' user, I should not be able to add a booking.
Test:
Insert the following url while not logged in. 
```
https://nags-with-notions-f8a098968cba.herokuapp.com/create_booking/
```
Outcome. As expected, user brought to login page.
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/b446b536-ff6b-4752-8139-6179b1654f9d)

### Logged in user
Expect: As a logged-in' user, I should be able to add a booking.
Test:
Insert the following url while logged in as a standard user. 
```
https://nags-with-notions-f8a098968cba.herokuapp.com/create_booking/
```
Outcome. As expected, logged in user can add a booking

![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/a2a3394a-501b-4fdc-b75a-db1ea717a24c)
