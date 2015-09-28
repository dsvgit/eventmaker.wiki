Для реализации слоя использован Hibernate. Добавлен класс SessionFactory, из которого мы получаем сессии - через которые осуществляется доступ к БД.

[src/eventmaker/repository](https://github.com/dsvgit/eventmaker/tree/master/app/EventMaker/src/eventmaker/repository)

Для моделей домена написаны аннотации.

Так же создан конфигурационный файл с описанием правил - [hibernate.cfg.xml](https://github.com/dsvgit/eventmaker/blob/master/app/EventMaker/src/config/hibernate.cfg.xml).

Непосредственно работа с БД осуществляется посредством классов-репозиториев, которые реализуют соответствующие интерфейсы. Для них был выделен базовый класс, в котором реализуется общая функциональность.
[src/eventmaker/repository/shared](https://github.com/dsvgit/eventmaker/tree/master/app/EventMaker/src/eventmaker/repository/shared)

Пример работы с БД с использованием hibernate:
```
        Session session = sessFact.openSession();
        org.hibernate.Transaction tr = session.beginTransaction();
        List<Company> list = session
                .createCriteria(getDomainClass())
                .add(Restrictions.eq("organizer.id", user.getIdentifier()))
                .list();
        tr.commit();
        session.close();
        
        return list;
```

Пример модели с аннотациями:
```
@javax.persistence.Entity
@Table(name = "registration")
public class Registration extends Entity {
    
    @Id
    @GeneratedValue
    @Column(name="id")
    private Integer id;
    
    @ManyToOne
    @JoinColumn(name = "event_id")
    private Event event;
    
    @Enumerated(EnumType.ORDINAL)
    private ApproveState approveState;
    
    @Enumerated(EnumType.ORDINAL)
    private PaymentState paymentState;
    
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
...
```

Кроме того, для получения практических навыков один из репозиториев был реализован в без использования hibernate. А с помощью стандартного DAO объекта. Ниже приведен код интерфейса, который нужно было реализовать:

```
public interface IRepository<T extends Entity> {
    T get(final Object identifier) throws RepositoryException;
    List<T> getList() throws RepositoryException;
    void remove(final T entity) throws RepositoryException;
    void store(final T entity) throws RepositoryException;
    void storeBatch(T... entities) throws RepositoryException;
}

public interface ICompanyRepository extends IRepository<Company> {
    public List<Company> getListCurrent(User user);
}
```

Сам код реализации DAO объекта можно посмотреть здесь - [src/eventmaker/dao](https://github.com/dsvgit/eventmaker/tree/master/app/EventMaker/src/eventmaker/dao)

CompanyDAO и ConnectionFactory покрыты тестами:
![https://github.com/dsvgit/eventmaker/blob/master/docs/images/da_tests.PNG](https://github.com/dsvgit/eventmaker/blob/master/docs/images/da_tests.PNG)

[test/eventmaker/dao](https://github.com/dsvgit/eventmaker/tree/master/app/EventMaker/test/eventmaker/dao)