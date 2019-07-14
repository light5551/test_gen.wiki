# Методы, которые можно использовать из VkAPI, bla bla bla bla bla bla aaaaaaaaaaaaaaaaaaaaaaaaaaaa
![](https://tproger.ru/wp-content/uploads/2016/05/vkapi.png)
## Current User
Когда надо получить главного юзера
```java
VKUser user = VkApi.getCurrentUser();//static method
```
**НО** есть одно маленькое ограничение. Перед первым получением currentuser'a надо указать что за юзер, вот так:
```java
VkApi.updateCurrentUser(<user_id>); //static method
```
Для получения id,firstname,.... можно:
```java
int id = VkApi.getCurrentUser().id;//аналогично и с другими полями VKUser
```
## Когда на вход подается url вместо id
Так как весь функционал написан для id, поэтому придется высчитать id по url главной страницы человека!
```java
VkApi vk = new VkApi();
int id = vk.getIdByUrl(**SOME URL**);
```
## Что если не хочется каждый раз создавать экземпляр VkApi
Возможное решение:
```java
Class SomeClass
{
    private VkApi vk;
    ...
    public SomeClass(){
       vk = new VkApi();
    }
    ...
}
```
## Получение списка общих друзей
Для получения списка потребуется 2 id, реализация:
```java
var friendsAnnaSergey = vk.getCommonFriends(VkAPI.getCurrentUser().userId, 141845542);
```
## Получение списка друзей
```java
private static final String[] requestArgs = {\"photo_50\", \"education\"};
private static final String orderFriends = \"name\";
...
ArrayList<VKUser> list = vk.getFriends(VkAPI.getCurrentUser().userId, orderFriends, requestArgs);   
```
## VKUser
Поля:
- int userId
- String firstName
- String lastName
- String urlImage_50