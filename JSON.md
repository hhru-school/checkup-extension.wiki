## Пользовательские запросы/ответы
* ### Получить задачу для решения
**Запрос:** `[GET] contest/task/{id}`

**Структура ответа:**

```
{
  "task_id": id, // идентификатор задачи
  "type": "T", // тип задачи ("js" | "html")
  "content": // условия задачи
     { }
}
```
* content для задачи на вёрстку:

```
{
  "description" : " ", // Текстовое описание задачи
  "screenshot" : "url" // Скриншот как картинка или как url на статический ресурс
}
```

* content для задачи на js:

```
{
  "description" : " " // Текстовое описание задачи
  // Далее поля, составляющие часть условия задачи
  "html" : "", // html-разметка для задания
  "css" : "", // css для задания
  "js" : ""  // js-код для задания
}
```

* ### Отправить задачу на проверку

* ### Прогнать открытые тесты

* ### Получить статус решения

* ### Получить полностью ранее отправленное решение

## Администраторские запросы/ответы

* ### Добавить новую задачу

* ### Редактировать существующую задачу


# Unordered
### User (`api(get): /user/{token}`)
```
{
    "success": true,
    "body": {
        "id": 1,
        "roleId": 1 (user, admin),
		"firstName": "Ivan",
		"lastName": "Ivanov",
    },
    "messages": {}
}
```
```
{
    "success": false,
    "body": {
        "id": 1,
        "roleId": 1,
		"firstName": "Ivan",
		"lastName": "Ivanov",
    },
    "messages": {
		"type": 1 
		"text":	"session is not active"
	}
}
```
### Tasks (`api(get): /tasks/{userId}`)
```
{
    "success": true,
    "body": [
    {
      "id": 1,
      "typeId": 0 (js, html),
      "title": "Интересная задача по JS",
      "description": "Задача на проверку базовых знаний JS, DOM API",
      "step": 0 (inprogress, check, result),
      "stepStatus": 0 (check, error),
      "active": true
    },
    {
      "id": 2,
      "typeId": 1,
      "title": "Интересная задача по HTML и CSS",
      "description": "Задача на проверку базовых знаний HTML и CSS",
      "step": 1,
      "stepStatus": 1,
      "active": true
    }
],
    "messages": {}
}
```

### Task (`api(get): /task/{id}&{userId}`)
```
{
    "success": true,
    "body": {
      "id": 1,
      "typeId": 0 (js, html),
      "contestId": 0 (2022, 2023),
      "title": "Интересная задача по JS",
      "description": "Задача на проверку базовых знаний JS, DOM API",
      "step": 0 (inprogress, check, result),
      "stepStatus": 0 (check, error),
      "active": true,
      "content": "",
      "htmlTemplate": "",
      "cssTemplate": "",	
      "jsTemplate": ""	
},
    "messages": {}
}
```

### Solution history (`api(get): /history/{taskId}&{userId}`)
```
{
    "success": true,
    "body": [
	{
		"id": 1,
		"taskId": 1,
		"statusId": 1, (check, success, fault)
		"title": "Solution #2",
		"date": "2022-05-22"
	},	
	{
		"id": 2,
		"taskId": 1,
		"statusId": 1,
		"title": "Solution #1",
		"date": "2022-05-22"
	},
	],
    "messages": {}
}
```

### Solution (`api(get): /solution/{id}&{taskId}&{userId}`)
```
{
    "success": true,
    "body": {
		"id": 1,
		"taskId": 1,
		"statusId": 1, (success, fault)
		"title": "Solution #2",
		"date": "2022-05-22",
		"htmlContent": "",
		"cssContent": "",
		"jsContent": "",
	},
    "messages": {}
}
```

### Send solution (`api(post): /solution/{taskId}&{userId}`)
**Payload:**
```
{
	"htmlContent": "",
	"cssContent": "",
	"jsContent": "",
}
```
**Response:**
```
{
    "success": true,
    "body": {
		"id": 1,
		"taskId": 1,
		"statusId": 1, (check, success, fault)
		"title": "Current solution",
		"date": "2022-05-22"
	},
    "messages": {}
}
```

### Results (`api(get): /results/{userId}`)
```
{
    "success": true,
    "body": [
	{
		"id": 1,
		"contest": {
			"id": 1,
			"title": "Испытание школы 2022"
			},
		"user": {
			"id": 1,
			"firstName": "Ivan",
			"lastName": "Ivanov"
		},
		"statusId": 1,
	}
	],
    "messages": {}
}
```
```
{
    "success": false,
    "body": {},
    "messages": {
		"type": 1 
		"text":	"not permission"
	}
}
```

### Result (`api(get): /result/{userId}`)
```
{
    "success": true,
    "body": [
	{
		"task": {...},
		"solution":{
			"id": 1,
			"taskId": 1,
			"statusId": 1, (success, fault)
			"title": "Last attempt",
			"date": "2022-05-22",
			"htmlContent": "",
			"cssContent": "",
			"jsContent": "",
			"screenshot": "",
			"test": ""			
		},
		"reference": {
			"id": 1,
			"taskId": 1,
			"htmlContent": "",
			"cssContent": "",
			"jsContent": "",
			"screenshot": "",
			"test": ""			
		}
	}
	],
    "messages": {}
}
```

### New task (`api(post): /task/{userId}`)
**Payload:**
```
{
	"typeId": 0 (js, html),
    "title": "Интересная задача по JS",
    "description": "Задача на проверку базовых знаний JS, DOM API",
	"contestId": 0 (2022, 2023),
	"content": "",
	"active": true,
	"htmlSolution": "",
	"cssSolution": "",
	"jsSolution": "",
	"htmlTemplate": "",
    "cssTemplate": "",	
    "jsTemplate": ""	
	"screenshot": file,
	"test": ""			
}
```
**Response:**
```
{
    "success": true,
    "body": {
		"id": 1
	},
    "messages": {}
}
```