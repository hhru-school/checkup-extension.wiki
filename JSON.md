## Пользовательские запросы/ответы

### Список задач доступных пользователю для решения
**Запрос:** `[GET] /problems/info`
```
[
    {
		"id": 1,
		"type": "[type]" (js, html),
		"title": "Интересная задача по JS",
		"description": "Задача на проверку базовых знаний JS, DOM API",
		"step": 0 (inprogress, check, result),
		"stepStatus": 0 (ok, error),
		"active": true
    },
    {
		"id": 2,
		"typeId": "[type]",
		"title": "Интересная задача по HTML и CSS",
		"description": "Задача на проверку базовых знаний HTML и CSS",
		"step": 1,
		"stepStatus": 1,
		"active": true
    }
]
```

### Задача для решения
**Запрос:** `[GET] /problems/{id}`
**Задача по JS:**
```
{
    "id": 1,
    "type": 0 (js, html),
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
    "type": 1 (js, html),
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
**Запрос:** `[GET] /solutions/{problemId}`
```
[
	{
		"id": 1,
		"status": "[status]", (check, success, fault)
		"title": "Solution #2",
		"date": "2022-05-22"
	},	
	{
		"id": 2,
		"status": "[status]",
		"title": "Solution #1",
		"date": "2022-05-22"
	},
]
```

### Решение к задаче
**Запрос:** `[GET] /solutions/{solution_id}`
```
{
	"id": 1,
	"status": "[status]", (success, fault)
	"title": "Solution #2",
	"date": "2022-05-22",
	"htmlContent": "",
	"cssContent": "",
	"jsContent": "",
}
```

### Отправить решение на проверку
**Запрос:** `[POST] /solutions/`
**Payload:**
```
{
	"problemId": 1,
	"htmlContent": "",
	"cssContent": "",
	"jsContent": "",
}
```
**Response:**
```
{
	"id": 1,
	"problemId": 1,
	"status": "[status]", (check, success, fault)
	"title": "Solution #[number]",
	"date": "2022-05-22"
}
```

### Новая задача
**Запрос:** `[POST] /problems`
**Payload:**
```
{
	"type": "[type]" (js, html),
	"title": "Интересная задача по JS",
	"description": "Задача на проверку базовых знаний JS, DOM API",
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

### Изменить задачу
**Запрос:** `[PUT] /problems/{id}`
**Payload:**
```
{
	"type": "[type]" (js, html),
	"title": "Интересная задача по JS",
	"description": "Задача на проверку базовых знаний JS, DOM API",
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