1. [enterprise1cfiles] Добавить наследника класса AbstractTechlogEvent в пакет onec.techlog.data.events.

a. В добавленном наследнике добавить специфичные поля. Создать конструктор без параметров, который вызовет родительский конструктор с нужным значением EventType.

b. Реализовать статическую функцию:

`public static TechlogEventType classType() { return TechlogEventType.<type>;}`

2. [enterprise1cfiles] Добавить маппер в пакет onec.techlog.mapper.mappers, наследовать от AbstractTechlogEventFieldMapper. Реализовать статическую функцию:

`public static TechlogEventType classType() { return TechlogEventType.<type>;}`

3. [TechlogLoader] Добавить в пакет techlogloader.clickhouse.repos репозиторий для соответствующего события наследовав от AbstractTechlogEventClickhouseRepository.

a. В конструкторе вызвать родительский конструктор, добавив к имени таблицы постфикс, соответствующий событию.

b. Переопределить initFieldDefinitions (не забыв вызвать super). Добавить нужные определения полей.

c. Переопределить batchUpdateFillSpecificFields. Заполнить параметры prepared statement соответствующими полями.