## How-tos: 和数据库相关

### 创建数据库

使用`client.databases.create`方法即可创建数据库。具体的参数要求参见[官方文档](https://developers.notion.com/reference/create-a-database)。

- 字典参数风格

```Python
client.databases.create({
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

- 关键字参数风格

```Python
client.databases.create(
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

### 获取数据库基本信息

通过使用`client.databases.retrieve`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/retrieve-a-database)。

```Python
client.databases.retrieve("your_database_id")
```

### 查询数据库

通过使用`client.databases.query`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/post-database-query)。

- 字典参数风格

```Python
client.databases.query("your_database_id", {
    "filter": {
        "property": "Name",
        "title": {"equals": "Mango"}
    }
})
```

- 关键字参数风格

```Python
client.databases.query("your_database_id", filter={
    "property": "Name",
    "title": {"equals": "Mango"}
})
```

### 更新数据库

通过使用`client.databases.update`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/update-a-database)。

- 字典参数风格

```Python
client.databases.update("your_database_id", {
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

- 关键字参数风格

```Python
client.databases.update(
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

## How-tos: 和页面相关

### 创建页面

通过使用`client.pages.create`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/post-page)。

- 字典参数风格

```Python
client.pages.create({
    "cover": {
        "type": "external",
        "external": {
            "url": "https://upload.wikimedia.org/wikipedia/commons/6/62/Tuscankale.jpg"
        }
    },
    "icon": {
        "type": "emoji",
        "emoji": "🥬"
    },
    "parent": {
        "type": "page_id",  # The default parent is page
        "page_id": ""  # Need to fill
    },
    "properties": {
        "title": [
            {
                "text": {
                    "content": "Tuscan kale"
                }
            }
        ]
    },
    "children": [
        {
            "object": "block",
            "heading_2": {
                "rich_text": [
                    {
                        "text": {
                            "content": "Lacinato kale"
                        }
                    }
                ]
            }
        },
        {
            "object": "block",
            "paragraph": {
                "rich_text": [
                    {
                        "text": {
                            "content": "Lacinato kale is a variety of kale with a long tradition in Italian cuisine, especially that of Tuscany. It is also known as Tuscan kale, Italian kale, dinosaur kale, kale, flat back kale, palm tree kale, or black Tuscan palm.",
                            "link": {
                                "url": "https://en.wikipedia.org/wiki/Lacinato_kale"
                            }
                        },
                        "href": "https://en.wikipedia.org/wiki/Lacinato_kale"
                    }
                ],
                "color": "default"
            }
        }
    ]
})
```

- 关键字参数风格

```Python
client.pages.create(
    cover={
        "type": "external",
        "external": {
            "url": "https://upload.wikimedia.org/wikipedia/commons/6/62/Tuscankale.jpg"
        }
    },
    icon={
        "type": "emoji",
        "emoji": "🥬"
    },
    parent={
        "type": "page_id",  # The default parent is page
        "page_id": ""  # Need to fill
    },
    properties={
        "title": [
            {
                "text": {
                    "content": "Tuscan kale"
                }
            }
        ]
    },
    children=[
        {
            "object": "block",
            "heading_2": {
                "rich_text": [
                    {
                        "text": {
                            "content": "Lacinato kale"
                        }
                    }
                ]
            }
        },
        {
            "object": "block",
            "paragraph": {
                "rich_text": [
                    {
                        "text": {
                            "content": "Lacinato kale is a variety of kale with a long tradition in Italian cuisine, especially that of Tuscany. It is also known as Tuscan kale, Italian kale, dinosaur kale, kale, flat back kale, palm tree kale, or black Tuscan palm.",
                            "link": {
                                "url": "https://en.wikipedia.org/wiki/Lacinato_kale"
                            }
                        },
                        "href": "https://en.wikipedia.org/wiki/Lacinato_kale"
                    }
                ],
                "color": "default"
            }
        }
    ]
)
```

### 获取页面基本信息

通过使用`client.pages.retrieve`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/retrieve-a-page)。

```python
client.pages.retrieve("your_page_id")
```

### 更新页面基本信息

通过使用`client.pages.update`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/patch-page)。

- 字典参数风格

```python
client.pages.update("your_page_id", {
    "properties": {
        "title": [
            {
                "text": {
                    "content": "A new title created by PyNotion!"
                }
            }
        ]
    }
})
```

- 关键字参数风格

```python
client.pages.update(
    "your_page_id",
    properties={
        "title": [
            {
                "text": {
                    "content": "A new title created by PyNotion!"
                }
            }
        ]
    }
)
```

## How-tos: 和块相关

### 获取一个块的基本信息

通过使用`client.blocks.retrieve`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/retrieve-a-block)。

```python
client.blocks.retrieve("your_block_id")
```

### 更新块

通过使用`client.blocks.update`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/update-a-block)。

- 字典参数风格

```python
client.blocks.update("your_block_id", {
    "heading_2": {
        "rich_text": [
            {
                "text": {
                    "content": "Lacinato kale (Updated by mumu-notion!)"
                },
                "annotations": {
                    "color": "green"
                }
            }
        ]
    }
})
```

- 关键字参数风格

```python
client.blocks.update(
    "your_block_id",
    heading_2={
        "rich_text": [
            {
                "text": {
                    "content": "Lacinato kale (Updated by mumu-notion!)"
                },
                "annotations": {
                    "color": "green"
                }
            }
        ]
    }
)
```

### 获取一个块的子块集合

通过使用`client.blocks.children.list`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/get-block-children)。

```python
client.blocks.children.list("your_block_id")
```

### 追加子块

通过使用`client.blocks.children.append`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/patch-block-children)。

- 字典参数风格

```python
client.blocks.children.append("your_block_id", {
    "children": [
        {
            "heading_2": {
                "rich_text": [
                    {
                        "text": {
                            "content": "Lacinato kale"
                        }
                    }
                ]
            }
        },
        {
            "paragraph": {
                "rich_text": [
                    {
                        "text": {
                            "content": "Lacinato kale is a variety of kale with a long tradition in Italian cuisine, especially that of Tuscany. It is also known as Tuscan kale, Italian kale, dinosaur kale, kale, flat back kale, palm tree kale, or black Tuscan palm.",
                            "link": {
                                "url": "https://en.wikipedia.org/wiki/Lacinato_kale"
                            }
                        }
                    }
                ]
            }
        }
    ]
})
```

- 关键字参数风格

```python
client.blocks.children.append(
    "your_block_id",
    children=[
        {
            "heading_2": {
                "rich_text": [
                    {
                        "text": {
                            "content": "Lacinato kale"
                        }
                    }
                ]
            }
        },
        {
            "paragraph": {
                "rich_text": [
                    {
                        "text": {
                            "content": "Lacinato kale is a variety of kale with a long tradition in Italian cuisine, especially that of Tuscany. It is also known as Tuscan kale, Italian kale, dinosaur kale, kale, flat back kale, palm tree kale, or black Tuscan palm.",
                            "link": {
                                "url": "https://en.wikipedia.org/wiki/Lacinato_kale"
                            }
                        }
                    }
                ]
            }
        }
    ]
)
```

### 删除一个块

通过使用`client.blocks.delete`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/delete-a-block)。

```python
client.blocks.delete("your_block_id")
```

## How-tos: 和评论相关

### 获取评论信息

通过使用`client.comments.list`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/retrieve-a-comment)。

- 字典参数风格

```python
client.comments.list({"block_id": "your_block_or_page_id"})
```

- 关键字参数风格

```python
client.comments.list(block_id="your_block_or_page_id")
```

### 在页面中创建一个评论

通过使用`client.comments.create`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/update-a-block)。

- 字典参数风格

```python
client.comments.create({
    "parent": {
        "page_id": "your_page_id"
    },
    "rich_text": [
        {
            "text": {
                "content": "Hello world"
            }
        }
    ]
})
```

- 关键字参数风格

```python
client.comments.create(
    parent={
        "page_id": "your_page_id"
    },
    rich_text=[
        {
            "text": {
                "content": "Hello world"
            }
        }
    ]
)
```

## How-tos: 和用户相关

### 获取一个用户的基本信息

通过使用`client.users.retrieve`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/get-user)。

```python
client.users.retrieve("user_id")
```

### 列出所有用户

通过使用`client.users.list`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/get-users)。

- 不提供参数

```python
client.users.list()
```

- 字典参数风格

```python
client.users.list({
    "page_size": 100
})
```

- 关键字参数风格

```python
client.users.list(page_size=100)
```

### 获取token对应的bot用户信息

通过使用`client.users.me`方法。具体的参数要求参见[官方文档](https://developers.notion.com/reference/get-self)。

```python
client.users.me()
```