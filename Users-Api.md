**Create User**
_________________________________________
***Request***

Endpoint `/users`

Method `POST`

Parameters
```
{
  users: {
    email: ab@cd.com
    password: password
  }
}
```
***Response***
```
{ 
  status: 'success'
  data: {
    email: ab@cd.com
  }
}
```