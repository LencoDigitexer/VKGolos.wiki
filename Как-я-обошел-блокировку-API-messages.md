Как же я обошел блокировку api со стороны VK? 
Вот Api запрос на получение юзер-токена с правами messages.
> https://api.vk.com/oauth/token?grant_type=password&client_id=2274003&scope=messages&client_secret=hHbZxrka2uZ6jB1inYsH&username={0}&password={1}

Разберем его:

Что мы хотим получить(токен от пароля):
> grant_type=password

ID официального браузерного клиента:
> client_id=227400

Какие права мы хотим получить от нашего токена. Можно указать хоть все через запятую, которые указаны на странице (https://vk.com/dev/permissions):
>scope=messages

А вот самое главное - "секрет" официального клиента. Он все решает:
> client_secret=hHbZxrka2uZ6jB1inYsH

Ну и конечно нам нужно передать логин и пароль юзера:
> username=88005553535&password=mypass