## Пользовательские запросы/ответы

### Информация о пользователе
**Запрос:** `[GET] /user/{token}`
```
{
    "id": 1,
    "roleId": 1 (user, admin),
	"firstName": "Ivan",
	"lastName": "Ivanov",
	"email": "iva@mail.ru",
}
```

### Список задач доступных пользователю для решения
**Запрос:** `[GET] /tasks`
```
[
    {
		"id": 1,
		"typeId": 0 (js, html),
		"title": "Интересная задача по JS",
		"description": "Задача на проверку базовых знаний JS, DOM API",
		"step": 0 (inprogress, check, result),
		"stepStatus": 0 (ok, error),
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
]
```

### Задача для решения
**Запрос:** `[GET] /task/{id}`
**Задача по JS:**
```
{
    "id": 1,
    "typeId": 0 (js, html),
    "contestId": 0 (2022, 2023),
    "title": "Интересная задача по JS",
    "description": "Задача на проверку базовых знаний JS, DOM API",
    "step": 0 (inprogress, check, result),
    "stepStatus": 0 (ok, error),
    "active": true,
    "content": "",
    "htmlTemplate": "",
    "cssTemplate": "",
    "jsTemplate": ""
}
```
**Задача по HTML:**
```
{
    "id": 1,
    "typeId": 1 (js, html),
    "contestId": 0 (2022, 2023),
    "title": "Интересная задача по JS",
    "description": "Задача на проверку базовых знаний JS, DOM API",
    "step": 0 (inprogress, check, result),
    "stepStatus": 0 (ok, error),
    "active": true,
    "content": "",
    "htmlTemplate": "",
    "cssTemplate": ""
}
```

### История решений отправленных на проверку
**Запрос:** `[GET] /solution/{taskId}`
```
[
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
]
```

### Решение к задаче
**Запрос:** `[GET] /solution/{id}&{taskId}`
```
{
	"id": 1,
	"taskId": 1,
	"statusId": 1, (success, fault)
	"title": "Solution #2",
	"date": "2022-05-22",
	"htmlContent": "",
	"cssContent": "",
	"jsContent": "",
}
```

### Отправить решение на проверку
**Запрос:** `[POST] /solution/{taskId}`
**Payload:**
```
{
	"taskId": 1,
	"htmlContent": "",
	"cssContent": "",
	"jsContent": "",
}
```
**Response:**
```
{
	"id": 1,
	"taskId": 1,
	"statusId": 1, (check, success, fault)
	"title": "Current solution",
	"date": "2022-05-22"
}
```

### Новая задача
**Запрос:** `[POST] /task`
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
	"jsTemplate": "",
	"test": [
		{
			"id": 1,
			"title": ""
			"content": ""
		}
	]			
}
```
**Response:**
```
{
	"id": 1
}
```

### Удалить задачу
**Запрос:** `[DELETE] /task/{id}`
```
{}
```

### Изменить задачу
**Запрос:** `[PUT] /task/{id}`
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
	"jsTemplate": "",
	"test": [
		{
			"id": 1,
			"title": ""
			"content": ""
		}
	]		
}
```
**Response:**
```
{}
```

***

### Пока не нужно
### Результаты прохождения заданий всеми пользователями
**Запрос:** `[GET] contest/results`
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

### Результаты по выбранному пользователю
**Запрос:** `[GET] contest/result/{userId}`
```
{
    "success": true,
    "body": [
	{
		"task": {
			"id": 1,
			"typeId": 0 (js, html),
			"contestId": 0 (2022, 2023),
			"title": "Интересная задача по JS",
			"description": "Задача на проверку базовых знаний JS, DOM API",
			"step": 0 (inprogress, check, result),
			"stepStatus": 0 (ok, error),
			"active": true,
			"content": "",
			"htmlTemplate": "",
			"cssTemplate": "",	
			"jsTemplate": ""	
		},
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