# Цели проекта  
Реализовать простую тикетную систему, познакомиться с технологиями используемыми в проекте.
1. Технологии набора Spring Boot
2. Работа с БД, очереди, протоколами
3. Знакомства и работа с инструментарием в проекте
4. Получить первое представление о БП 
5. Освоить стиль разработки в проекте
   
# Создать скелет приложения для системы задач (тикетов)

## Описание задачи
Инструменты для выполнения задач

Системные требования:
* ОС: Linux ядро не ниже 6.5.0 (Ubuntu 22 или аналогичные), Gnome (GTK 3+) или KDE (QT 5+), система инициализации systemd
* Используемые языки разработки: Java 21 (OpenJDK), shell (bash, sh)
* Сборщик проекта: maven 3.6 и выше
* Контейнеризация: docker
* Контроль версий: git, используем github

Среда разработки:
* IDE Idea Community Edition (или EE) - разработка, отладка.
* DBeaver - работа с БД.
* DrawIO - проектирования структур.
* Postman - запросы JSON, GRPC.

Используемый фреймворк
*  Spring Boot: последняя версия. Допустимо использование start.spring.io

Параметры проекта:
*  Group: my.pet
*  Artifact: ticket 
*  Name: ticket
*  Description: Ticket system 
*  Package name: my.pet.ticket
*  Packaging: jar

Создать скелет приложения.

Изучить правила именования слоев и структур (спросить у лида).

Продумать/выбрать структуру проекта (в зависимости от проекта можно архитектура проекта будет разной)
* DDD (https://habr.com/ru/companies/dododev/articles/489352/)
* Многослойная архитектура  (https://systems.education/layered-architecture, https://habr.com/ru/articles/667922/)
* трехслойная архитектура (устарела если использовать в чистом виде)
* гексагональная архитектура (https://habr.com/ru/articles/267125/ , https://habr.com/ru/companies/timeweb/articles/771338/)

Определить нужны ли такие слои и структуры как (спросить у  [@onixred](https://github.com/onixred). о правилах которые есть на проекте)
* DTO
* domain
* entity

Состав скелета
1. Работа с БД  (использовать бесплатную БД https://www.elephantsql.com/ или https://www.freesqldatabase.com/), 
2. Слой репозиторий для работы с БД (создать задачу (ticket), удалить задачу, получить по id? Получить все задачи)
    *  Слой с бизнес логикой  
    *  Конфигурация (настройка приложения)
3. Compose файл  для поднятия БД локально (https://habr.com/ru/articles/578744/, https://www.youtube.com/watch?v=2vwwwA4AEyk, https://timeweb.cloud/tutorials/postgresql/postgresql-docker-setup),  


# Добавить библиотеку логирования 
## Описание задачи
1. Для логов использовать logback
2. Добавить обертку (реализацию работы с логами через обертку смотреть код)
<details>
  <summary>Интерфейсы для обертки</summary>

```java

public class Log {

public static void DEBUG(String message, Detail... details);

public static void DEBUG(String message, Event event, Detail... details);

public static void INFO(String message, Detail... details);

public static void INFO(String message, Event event, Detail... details);

public static void WARN(String message, Detail... details);

public static void WARN(String message, Event event, Detail... details);

public static void WARN(String message, Event event, Throwable causae, Detail... details);

public static void ERROR(String message, Detail... details);

public static void ERROR(String message, Event event, Detail... details);

public static void ERROR(String message, Event event, Throwable causae, Detail... details);
}


public interface Event {
String getErrorCode();
String getDescription();
}


public interface Detail {
ObjectNode toDetails() 
}
```
</details>

# Добавить библиотеку чтения конфигурации
## Описание задачи
Реализовать чтение конфигураций с ETCD:
1. Добавить библиотеку io.etcd.jetcd-core  https://github.com/etcd-io/jetcd
2. Добавить обертку для работы с чтением конфигурации (смотреть код)
2. Реализовать чтение параметров 
    1. подключения к БД в момент старта приложения
    2. вынести все параметры в ETCD
3. Реализовать чтение обновляемого параметра при работе приложения (реализовать подписку на параметр).

<details>
  <summary>Класс для обертки ETCD</summary>


```java

public class ETCD {
public static void init(EtcdProperty);
public static void Status getStatus();
public static void void readEtcd(Class<T> clazz, String etcdKey, T defaultValue, Consumer<T> setter) throws EtcdException;
public static void void readEtcd(Class<T> clazz, String etcdKey, T defaultValue, Consumer<T> setter, Boolean isShow) throws EtcdException;
public static void void readEtcd(Class<T> clazz, String etcdKey, T defaultValue, Consumer<T> setter, Boolean isShow, WatchParams watchParams) throws EtcdException;
public static void boolean testKey(String etcdKey);
 
}

class EtcdProperty {
private String endpoints;
private String requestTimeout;
private String dialKeepAliveTime;
private String dialKeepAliveTimeout;
private String dialTimeout;
private String keysPrefix;
private String componentName;
private String dc;
private String instanceName;
}

class WatchParams {
TypeWatch type;
Supplier<T> getter;
Consumer<T> actionWatch
}


enum TypeWatch {
WATCH,
WATCH_WITHOUT_SETTER;
} 
```


</details>


# Добавить работу с GRPC (как клиент) **блокер задача эмулятор**
## Описание задачи
1. Провести анализ и определить формат запроса и ответа для получения дополнительной информации по тикету (например информация по балансу)
2. Сформировать proto файл (из пункта выше) 
3. Использовать полученный метод для запроса к серверу (сделать слой клиент)
4. Использовать слой клиент для получения баланса по Клиенту  

# Добавить проверку входных данных по GRPC 
## Описание задачи
1. Изучить вопрос валидации GRPC и выбрать подход проверки
2. Добавить проверку входных данных по GRPC

# Добавить обработчик ошибок для GRPC (как сервера)
## Описание задачи
1. Сделать обработчик исключений  https://habr.com/ru/articles/767130/  https://habr.com/ru/companies/otus/articles/730740/
2. Привести исключения к общему виду (возможно использовать базовое исключение)
3. Все ошибки нужно обработать и выдать нормальную ошибку. (сырые исключения не должны проходить)


# Добавить обработчик ошибок для GRPC (как клиента)
## Описание задачи
1. Сделать повторный вызов если вызов был не успешный (для идемпотентных методов, учесть что есть инфраструктуры ошибки, а есть логические) https://www.baeldung.com/spring-retry
2. для не идемпотентных обсудить работу логики выхода из ситуации


# Добавить работу с безопасностью (Spring Security, Spring ACL)
## Описание задачи
1. Подключить Spring Security
2. Продумать ролевую модель с 2 ролями.
3. Настроить post и pre фильтрацию данных на основе настроенных ролей.
4. Настроить отображение колонок для ролей на основе ACL используя имя колонки в качестве ID.

# Добавить работу с Spring JPA/JDBC
## Описание задачи
1. На основе спроектированной структуры создать таблички (можно использовать систему миграции или в ручную DBeaver).
2. Создать сущности.
3. Создать репозитории.
4. Заложить DTO для отдачи наружу
5. Реализовать методы поиска и создания (findAll, save), используем Pagination, Specification для фильтрации и пагинации

# Добавить ActiveMQ 
## Описание задачи
1. Активируем образ docker с поддержкой ActiveMQ
2. Включаем в проект работу c очередью (spring-boot-starter-activemq) https://www.baeldung.com/spring-remoting-jms https://docs.spring.io/spring-boot/docs/2.0.x/reference/html/boot-features-messaging.html
3. Программно при инициализации создаём очереди.
4. Реализуем отправку сообщения в очередь (producer)
5. Организуем чтения сообщения из очереди и отображение в логе (см. настройку логгирования проекта)  без аннотации  JmsListener https://stackoverflow.com/questions/60762328/spring-jmslistener-start-stop-while-application-is-running https://www.fatalerrors.org/a/adding-consumers-dynamically-by-activemq.html

# Добавить БЛ добавить статусы тикета и логику переходов
## Описание задачи
1. Подключить в проект движок бизнес процесса camunda (camunda-bpm-spring-boot-starter-webapp) - [Настройка проекта](https://docs.camunda.org/get-started/spring-boot/project-setup/)
2. Изучить документацию, получив представление о БП. 
3. Подключить использование БД Postgresql для хранение состояний.
4. Реализовать простой Бизнес процесс из 3 состояний: Новое -> В работе  -> Завершено с использованием camunda

# Добавить Тесты 
## Описание задачи
1. Добавить библиотеку junit 5 + mockito
2. Настроить сборку с запуском тестов  
3. Реализовать unit тесты для бизнес логики  

# Добавить Тесты архитектуры
## Описание задачи
1. Добавить библиотеку archunit
2.  Прочитать 
    1. https://habr.com/ru/articles/527750/
    2. https://habr.com/ru/articles/527618/
    3. https://www.archunit.org/userguide/html/000_Index.html
3. Настроить сборку с запуском тестов  
4. Реализовать unit archunit тесты для проверки
    1. Проверки зависимостей пакетов
    2. Проверки зависимостей класса
    3. Проверки содержания классов и пакетов
    4. Проверки наследования
    5. Проверка аннотаций
    6. Проверка уровней
    7. Проверки цикла 


# Добавить mock второго сервиса для обмена сообщениями по  GRPC/ActiveMQ 
## Описание задачи
Создать эмулятор второго сервиса 
Эмулятор - простой сервис с заглушками и минимальной логикой
Список задач
* Создать скелет сервиса (смотреть первую задачу)
* Добавить слушатель очереди ActiveMQ сообщений
* Реализовать отправку сообщений ActiveMQ (кейс когда эмулятор принял сообщение и должен ответить) 

# Добавить работу с GRPC как сервер API приложения в эмулятор
## Описание задачи
1. Провести анализ и продумать схему версионирования API
2. Спроектировать proto файл для запроса баланса клиента
3. Использовать полученный метод для формирование ответа
4. сервер GRPC (эмулятор должен поднимать точку входа и делать имитацию ответов)
    * Для ответов можно использовать  com.google.protobuf.protobuf-java-util - библиотека конвертации из json файла в grpc структуру. (способ удобен тем что в ресурсах можно хранить файлы с уже заготовленными ответами)


# Настроить сборку проекта
## Описание задачи
Список задач
*  Оптимизировать количество зависимостей в проекте: 
    * проверить наличие конфликтов библиотек
    * cгруппировать зависимости в единичном стиле (например по технологиям или алфавиту)
* Добавить в сборку проверку code style (Хорошая статейка https://habr.com/ru/companies/krista/articles/469963/)
    * рассмотреть плагин maven-checkstyle-plugin
    * посмотреть плагин CheckStyle-IDEA
    * посмотреть  SonarQube (sonarlint)
* Добавить параметры покрытия 
    * указать нижнюю планку  
    * настроить плагин так чтобы при снижении количества тестов проект падал при сборке

# Добавить CI процесс, сборку и тест проекта
## Описание задачи

TODO добавить описание 
