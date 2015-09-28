Для слоя представления частично используется паттерн MVC.

Слой сервисов - [src/eventmaker/service](https://github.com/dsvgit/eventmaker/tree/master/app/EventMaker/src/eventmaker/service)

Представления делятся по назначению, для каждого типа сущности реализуются CRUD операции, и операции логики.
Слой представления взаимодействует только со слоем сервисов и не использует прямого доступа к слою доступа к данным и логики.
Слой сервисов в свою очередь пользуется только слоем логики.

Таким образом в дальнейшем интерфейс можно реализовать не только посредством Swig, но и используя, например web-интерфейс. А так же реализовать полноценный REST API.

Описание работы приложения.
При открытии приложения пользователю предлагается войти в систему. При этом он может зайти как пользователь так и как администратор, если имеет соответствующие права. За этот выбор отвечает галочка "Admin interface"

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/login.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/login.PNG)

Далее пользователь может создавать свои компании, в рамках которых будут организованы события.

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/create_company.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/create_company.PNG)

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/created_company.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/created_company.PNG)

Далее можно создать событие в рамках компании.

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/create_event.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/create_event.PNG)

После того, как событие события созданы приглашать туда пользователей системы. Клик "Add user".

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/registrations.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/registrations.PNG)

Пользователь видит куда его пригласили, либо куда он сам подал заявку.

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/where_i_go.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/where_i_go.PNG)

Он может оплатить событие и одобрить участие.

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/where_i_go_2.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/where_i_go_2.PNG)

Пользователь может искать событие и подавать заявку на участие.

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/find_events.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/find_events.PNG)

После оплаты пользователем, этот факт должен подтвердить админ системы, а затем организатор события.
Администратор заходит в систему с установленной галочкой "Admin interface" и может подтвердить оплату.

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/admin_confirmation.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/admin_confirmation.PNG)

После организатор может подтвердить оплату в кликнув по кнопке Approve payment. Статус оплаты перейдет в PAID.

![https://github.com/dsvgit/eventmaker/blob/master/docs/images/organizer_approve.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/organizer_approve.PNG)

Более подробно логика работы описана в функциональных требованиях. В рамках проекта реализована не вся логика, только основная.

[Демонстрационное видео](https://github.com/dsvgit/eventmaker/blob/master/docs/video/bandicam%202015-09-28%2015-00-31-225.avi)