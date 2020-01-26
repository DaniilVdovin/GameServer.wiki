Oke now i show how use server API in you'r Unity project

First step declare variable CtServer   
```cs
private CtServer server;
```

Two step. Initialization variable server on _9000_ Port and additional **event listener** 
```cs
server = new CtServer(ip, 9000);

server.OnChangeUser += Server_OnChangeUser;
server.OnError += Server_OnError;
server.OnNewRoom += Server_OnNewRoom;

private void Server_OnNewRoom(object sender, EventArgs e){}

private void Server_OnError(object sender, string e){}

private void Server_OnChangeUser(object sender, EventArgs e){}

```

Need SingUp or LogIn, for example:
```cs
void SingUp(string name, string email, string password, string leng);
/*
 *string name = User Name (min 4 symbol)
 *string email = User Email (@gmail.com and other)
 *string password = User Password (min 6 symbol)
 *string leng = Code countries (For example ru, us and other) 
 *
 */

public void LogIn(string email, string password);
/*
 *string email = User Email (@gmail.com and other)
 *string password = User Password (min 6 symbol)
 */
```
If user wanna sing up but they have account on the server, user well be auto log in on the server.

After Log In or Sing Up, `MainServer` Send to client data about User

If user Log in or Sing Up you can find open or create new room. If user wanna exit just call `Logout();`
```cs
public void Logout();
```
`Logout();` don't have argument because used internal variable `CurrentUser` 

If user wanna create Quick Match Just need call `CreateRoom()`
```cs
public void CreateRoom()
```
`CreateRoom()`don't have argument because used internal variable `CurrentUser`. After create room or join `MainServer` send data about room in internal variable `CurrentRoom`, You can get all info about Current Room.

Perfect we get data about current user from  `MainServer` and get simple data about current room. Now we need get room rules.

Rules have all data about room and players:
|Type | Default Value| Description |
