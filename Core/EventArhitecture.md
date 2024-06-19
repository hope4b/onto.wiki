# Архитектура событий
## Требования 
1. Реализовать возможность конфигурируемой подписки независимых модулей на события для их последующей обработки 
2. На одно и то же событие может быть подписано несколько модулей-обработчиков

## Домен "Общие элементы" (Core)


## Домен "Диаграмма"
### Представление объекта (Representation)

#### Объект изменен
Событие: **OBJECT_UPDATED**

Используется: 

* [сокет /create/representation_with_new_node](https://github.com/hope4b/onto/wiki/%D1%81%D0%BE%D0%BA%D0%B5%D1%82%D1%8B#send-9)
* [сокет /update/node_of_representation_new](https://github.com/hope4b/onto/wiki/%D1%81%D0%BE%D0%BA%D0%B5%D1%82%D1%8B#send-10)

**API**
`  
id: string
name: string
comment: string
type: "ENTITY||NOTE"
size: {
x: number
y: number
}
color: {
color: string
}
catalogCode: {
code: string
}
coordinates: {
x: number
y: number
}
showComment: boolean
nodeId: string`

**Логика**
Модуль обеспечивающий обработку события получив на вход событие сформированные сокетами публикующими событие

1. для представлений у которых type = "NOTE" к объектам у которых нет связей с другими узлами ищет в пространстве в котором было создано представление объект с установленным шаблоном (есть связь INSTANCE_OF к узлу MetaEntity) и именем полностью равном api.name при сравнении в верхнем регистре. 
2. Если такой узел найден, то подготовить и опубликовать событие [updated/representation ](https://github.com/hope4b/onto/wiki/%D1%81%D0%BE%D0%BA%D0%B5%D1%82%D1%8B#message-10) 
где сформировав нужный объект и дополнительно установить идентификатор найденного объекта:
* api.nodeId - идентификатор найденного объекта
3. Созданный раннее объект с типом NOTE удалить