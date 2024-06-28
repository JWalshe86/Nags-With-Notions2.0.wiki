Testing took place on [deployed heroku site](https://nags-with-notions-f8a098968cba.herokuapp.com/)

**Only superusers should be able to add an event**

### Non logged in user
Expect: As a 'not-logged-in' user, I should not be able to add an event.
Test:
Insert the following url while not logged in. 
```
https://nags-with-notions-f8a098968cba.herokuapp.com/events/add_event
```
Outcome. As expected, user brought to login page
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/532f1149-4d4a-4f59-af4e-96e3a6559daa)

### Logged in user
Expect: As a logged in user, I cannot add an event. 
Test:
Insert the following url while logged in a standard user. 
```
https://nags-with-notions-f8a098968cba.herokuapp.com/events/add_event
```
Outcome: As expected a standard user could not add an event. 
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/6ada1ee3-e8fd-423f-bbbe-449f29d6af0b)

### Logged in Superuser
Expect: As a logged in super user, I can add an event.
Test:
Insert the following url while logged in a super user. Username='admin' Password='password'
```
https://nags-with-notions-f8a098968cba.herokuapp.com/events/add_event
```
Outcome: As expected the add event option is present
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/fb3e7741-6085-49e6-870c-8e6ece84c27a)


Event Successfully Added
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/234ff00f-1d51-46c2-bf36-b6de9f5780f4)






