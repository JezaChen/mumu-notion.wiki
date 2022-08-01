## 创建数据库

使用`client.databases.create`方法即可创建数据库。具体的参数要求参见[官方文档](https://developers.notion.com/reference/post-page)。

- 字典参数风格：

```Python
rsp = client.databases.create({
    "parent": {
        "type": "page_id",
        "page_id": "your_page_id"
    },
    "title": [
        {
            "type": "text",
            "text": {
                "content": "Meal List",
                "link": None
            }
        }
    ],
    "properties": {
        "Name": {
            "title": {}
        },
    }
})
```

- 关键字参数风格：

```Python
rsp = client.databases.create(
    parent={
        "type": "page_id",
        "page_id": "your_page_id"
    },
    title=[
        {
            "type": "text",
            "text": {
                "content": "Meal List",
                "link": None
            }
        }
    ],
    properties={
        "Name": {
            "title": {}
        },
    }
)
```

## 获取数据库基本信息

通过使用`client.databases.retrieve`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/retrieve-a-database)。

```Python
rsp = client.databases.retrieve("your_database_id")
```

## 查询数据库

通过使用`client.databases.query`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/post-database-query)。

- 字典参数风格：

```Python
rsp = client.databases.query("your_database_id", {
    "filter": {
        "property": "Name",
        "title": {"equals": "Mango"}
    }
})
```

- 关键字参数风格：

```Python
rsp = client.databases.query("your_database_id", filter={
    "property": "Name",
    "title": {"equals": "Mango"}
})
```

## 更新数据库

通过使用`client.databases.update`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/update-a-database)。

- 字典参数风格：

```Python
rsp = client.databases.update("your_database_id", {
    "title": [
        {
            "text": {
                "content": "Today'\''s official_guides list"
            }
        }
    ],
    "description": [
        {
            "text": {
                "content": "Grocery list for just kale 🥬 (updated by mumu-notion!)"
            }
        }
    ],
    "properties": {
        "+1": None,
        "Photo": {
            "url": {}
        },
        "Store availability": {
            "multi_select": {
                "options": [
                    {
                        "name": "Duc Loi Market"
                    },
                    {
                        "name": "Rainbow Grocery"
                    },
                    {
                        "name": "Gus'\''s Community Market"
                    },
                    {
                        "name": "The Good Life Grocery",
                    },
                    {
                        "name": "Walmart",
                        "color": "gray"
                    }
                ]
            }
        }
    }
})
```

- 关键字参数风格：

```Python
rsp = client.databases.update(
    "your_database_id",
    title=[
        {
            "text": {
                "content": "Today'\''s official_guides list"
            }
        }
    ],
    description=[
        {
            "text": {
                "content": "Grocery list for just kale 🥬 (updated by mumu-notion!)"
            }
        }
    ],
    properties={
        "+1": None,
        "Photo": {
            "url": {}
        },
        "Store availability": {
            "multi_select": {
                "options": [
                    {
                        "name": "Duc Loi Market"
                    },
                    {
                        "name": "Rainbow Grocery"
                    },
                    {
                        "name": "Gus'\''s Community Market"
                    },
                    {
                        "name": "The Good Life Grocery",
                    },
                    {
                        "name": "Walmart",
                        "color": "gray"
                    }
                ]
            }
        }
    }
)
```