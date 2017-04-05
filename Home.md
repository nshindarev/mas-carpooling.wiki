# MAS Carpooling wiki

## Спецификации

### Аргументы командной строки агента

* старт
* финиш

Опциональные параметры:
* вместимость машины
* стоимость проезда одного километра

### Сервис карпулинга в Yellow Pages

* тип: `carpooling`
* имя: `JADE-carpooling`
* свойства: 
  * `route`: маршрут

### Парсер графа из файла
* расширение файла: `.gml`
* как задавать город:`mas-carpooling-appl/src/main/resources/small_city.gml`
* конструктор по умолчанию строит город из файла `small_city.gml`
* возможный параметр конструктора: путь к файлу от папки `mas-carpooling`
* как пользоваться:
``` java
    Parser parser = new Parser();
    Graph<String, DefaultWeightedEdge> city = parser.getCity();
```