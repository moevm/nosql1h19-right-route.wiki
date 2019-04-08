# Описание нереляционной модели данных
## Графическое представление 
![](https://i.imgur.com/5CkHmtK.png)

## Подробное описание
БД содержит две коллекции "Nodes" и "Ways"
- Коллекция "nodes"
    - _id - уникальный идентификатор узла
    - loc - координаты узла
    - to - узлы-соседи
    - distances - расстояния до узлов-соседей
    - ways - пути, соединяющие узел с соседями
    - to_flag - флаг для обозначения всех найденных соседей
    - tg - теги узла
    - ky - ключи тегов узла

- Коллекция "ways"
    - _id - уникальный идентификатор пути
    - tg - теги пути
    - ky - ключи тегов пути
    - nd - id узлов, составляющих путь
    - loc - координаты составляющих узлов

## Оценка объема
- Коллекция "Nodes"
    - _id - тип Int64. **V = 8b**
    - loc - тип [double, double]. **V = 16b**
    - to - тип Array(Int64). V = 8 * *Nto* b, где *Nto* ~ 2, среднее количество соседей узла. **V = 16b**
    - distances - тип Array(Double). V = 8 * *Nto* b, где *Nto* ~ 2. **V = 16b**
    - ways - тип Array(Int64). V = 8 * *Nto* b, где *Nto* ~ 2. **V = 16b**
    - to_flag - тип Boolean. **V = 1b**
    - tg - тип Array([string, string]). V = 2 * *(Nk+Nv) * Ntg* b, где *Nk* ~ 7, средняя длина ключа тега, *Nv* ~ 12, средняя длина значения тега, *Ntg* ~ 2, среднее количество тегов узла. **V = 76b**
    - ky - тип Array(string). V = 2 * *Nk*, где *Nk* ~ 7. **V = 14b**

- Коллекция "Ways"
    - _id - тип Int64. **V = 8b**
    - tg - тип Array([string, string]). V = 2 * *(Nk+Nt)* b, где *Nk* ~ 9, средняя длина ключа тега, *Nt* ~ 9, средняя длина значения тега, *Ntg* ~ 2, среднее количество тегов дороги. **V = 72b**
    - ky - тип Array(string). V = 2 * *Nk* b, где *Nk* ~ 9. **V = 18b**
    - nd - тип Array(Int64). V = 8 * *Nn*, где *Nn* ~ 7, среднее число узлов в пути. **V = 56b**
    - loc - тип Array([double, double]). V = 16 * *Nn*, где *Nn* ~ 7. **V = 112b**

Средний объем узла **V = 163b**. Поскольку на практике лишь около 2% узлов имеют соседей (атрибуты to, distances, ways), и лишь около 5% имеют теги (атрибуты tg, ky), то V -> 24b.
Средний объем пути **V = 230b**.

## Запросы
- Запрос на добавление узлов
```python
db.nodes.insert_many([{
    '_id': id, 
    'tg': tags, 
    'ky': keys, 
    'loc': loc
}])
```
- Запрос на добавление путей
```python
db.ways.insert_many([{
    '_id': id, 
    'tg': tags,
    'ky': keys,
    'nd': nodes, 
    'loc': locs
}])
```
- Запрос на обновление данных об узле (добавление информации о соседях-узлах)
```python
db.nodes.update_one(
    {'_id': id_from}, 
    {
        '$push': 
            {
                'to': id_to, 
                'distances': length, 
                'ways': way_id 
            }
    }
)
```
- Запрос на обновление данных об узле (поле 'to_flag' для обозначения всех найденных узлов-соседей)
```python
db.nodes.update(
    {'_id': node},
    {
        '$set': {'to_flag': True}
    }
)
```
- Запрос для поиска узла по его id
```python
db.nodes.find_one({'_id': node})
```
- Запрос для поиска узла с id1, имеющего узел-сосед с id2
```python
db.nodes.find_one({
    '_id': id1,
    'to': id2
})
```
- Запрос для поиска пути, имеющего определенный тег и узел.
```python
db.ways.find({
    'tg': {'$in': tags}, 
    'nd': node_id
})
```
- Запрос для подсчета кол-ва путей с id не равным определенному, имеющих определенный тег и узел.
```python
db.ways.count_documents({
    '_id': {'$ne': id}, 
    'nd': node_id, 
    'tg': {'$in': tags}
})
```


# Аналогичная реляционная модель
## Графическое представление
![](https://i.imgur.com/iOesYa7.png)
## Описание и оценка объема
- Таблица "nodes"
    - **node_id** - уникальный идентификатор узла. Тип Int64. **V = 8b**
    - latitude - широта координаты узла. Тип Double. **V = 8b**
    - longitude - долгота координаты узла. Тип Double. **V = 8b**
    - to_flag - флаг для обозначения всех найденных соседей. **V = 1b**

- Таблица "nodes_tags"
    - **node_id** - уникальный идентификатор узла. Тип Int64. **V = 8b**
    - **k** - ключ тега узла. Тип String. V = 2 * *Nnk*, где *Nnk* ~ 7, средняя длина ключа тега. **V = 14b**
    - v - значение тега узла. Тип String. V = 2 * *Nnv*, где *Nnv* ~ 12, средняя длина значения тега. **V = 24b**

- Таблица "ways"
    - **way_id** - уникальный идентификатор пути. Тип Int64. **V = 8b**
    
- Таблица "ways_tags"
    - **way_id** - уникальный идентификатор пути. Тип Int64. **V = 8b**
    - **k** - ключ тега пути. Тип String. V = 2 * *Nwk*, где *Nwk* ~ 9, средняя длина ключа тега. **V = 18b**
    - v - значение тега пути. Тип String. V = 2 * *Nwv*, где *Nwv* ~ 9, средняя длина значения тега. **V = 18b**

- Таблица "way_nodes"
    - **way_id** - уникальный идентификатор пути. Тип Int64. **V = 8b**
    - **sequence_id** - порядковый номер узла в пути. Тип Int32. **V = 4b**
    - node_id - id узла. Тип Int64. **V = 8b**

- Таблица "neighbors"
    - **node_id** - уникальный идентификатор узла. Тип Int64. **V = 8b**
    - **neighbor_id** - id узла-соседа. Тип Int64. **V = 8b**
    - distance - расстояние между узлами. Тип Double. **V = 8b**
    - way_id - id пути, соединующая узлы. Тип Int64. **V = 8b**

Для одного узла потребуется, в среднем:
- одна запись в таблице "nodes" = 25b
- две записи в таблице "node_tags" = 92b
- две записи в таблице "neighbors" = 64b

Для одного пути потребуется, в среднем:
- одна запись в таблице "ways" = 8b
- две записи в таблице "way_tags" = 88b
- семь записей в таблице "way_nodes" = 140b

Средний объём узла **V = 180b**, Поскольку на практике лишь около 2% узлов имеют соседей (атрибуты to, distances, ways), и лишь около 5% имеют теги (атрибуты tg, ky), то V -> 25b.
Средний объем пути **V = 236b**.

## Запросы
- Запросы на добавление узлов
```sql
INSERT nodes(node_id, latitude, longitude)
	VALUES (node_id1, latitude1, longitude1), (node_id2, latitude2, longitude2);
INSERT nodes_tags(node_id, k, v)
	VALUES (node_id1, k1, v1), (node_id2, k2, v2);
```
- Запросы на добавление путей
```sql
INSERT ways(way_id)
	VALUES (way_id1), (way_id2);
INSERT way_tags(way_id, k, v)
	VALUES (way_id1, k1, v1), (way_id2, k2, v2);
INSERT way_nodes(way_id, sequence_id, node_id)
	VALUES (way_id1, sequence_id11, node_id11), (way_id1, sequence_id12, node_id12),
	       (way_id2, sequence_id21, node_id21), (way_id2, sequence_id22, node_id22);
```
- Запрос на добавление данных о соседе узла
```sql
INSERT neighbors(node_id, neighbor_id, distance, way_id)
	VALUES (node_id1, neighbors_id1, distance1, way)id1;
	
```
- Запрос на обновление данных об узле (поле 'to_flag' для обозначения всех найденных узлов-соседей)
```sql
UPDATE NODES SET to_flag = true WHERE node_id = id;
```
- Запрос для поиска узла по его id
```sql
SELECT * FROM NODES WHERE node_id = id;
```
- Запрос для поиска узла с id1, имеющего узел-сосед с id2
```sql
SELECT * FROM NODES WHERE node_id = id1 AND neighbor_id = id2;
```
- Запрос для поиска пути, имеющего определенный тег и узел.
```sql
SELECT * FROM WAYS 
LEFT JOIN way_tags 
ON way_id = way_tags.way_id 
WHERE way_id = id AND way_tag.v IN ("tag1", "tag2");
```
- Запрос для подсчета кол-ва путей с id не равным определенному, имеющих определенный тег и узел.
```sql
SELECT * FROM WAYS 
JOIN way_tags 
ON way_id = way_tags.way_id 
JOIN way_nodes 
ON way_id = way_nodes.way_id 
WHERE way_id != id AND v IN ("tag1", "tag2") AND node_id = n_id;
```

# Сравнение моделей
- SQL модель данных требует больше места. Поскольку в SQL нет поддержки массивов, потребуется хранить теги узлов, путей и составляющие узлы в отдельных таблицах, что добавляет значительные накладные расходы за счёт дублирования информации.
- В SQL модели требуется большее кол-во запросов для добавления записей об узлах и путях (в 2-3 раза), по сравнению с MongoDB.

	**Вывод:** SQL имеет большое дублирование информации, больший расход места и зачастую требует большее количество запросов, чем в MongoDB.