
User authentication/authorization
Most endpoint require a current user to be logged in



# Avatar
## Gets all the avatars
### Request 
	Method:GET
	Url:/api/avatars
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“avatars”:{
	“id”:1,
	“user_id”:1,
	“background_id”:1,
	“hair_id”:1,
	“face_id”:1,
	“body_id”:1,
}}

## Get avatar with avatar id
### Request
	Method:GET
	Url:/api/avatars/:/avatarId
Headers:Content type: application/json
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“background_id”:1,
	“hair_id”:1,
	“face_id”:1,
	“body_id”:1,
}}
## Update avatar with avatar with avatar id
### Request
	Method:PUT
	Url:/api/avatars/:/avatarId
	Headers:Content type: application/json
	Body:{
	“user_id”:1,
	“background_id”:1,
	“hair_id”:1,
	“face_id”:1,
	“body_id”:1,
}}
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“background_id”:1,
	“hair_id”:1,
	“face_id”:1,
	“body_id”:1,
}}
## Delete an avatar
### Request
	Method:DELETE
	Url:/api/avatars/:/avatarId
Headers:Content type: application/json
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“background_id”:1,
	“hair_id”:1,
	“face_id”:1,
	“body_id”:1,
}}
# Backgrounds
## Get all backgrounds
### Request 
	Method:GET
	Url:/api/backgrounds
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“backgrounds”:{
	“id”:1,
	“url:”this is a url”
}}

## Get backgrounds with background id
### Request 
	Method:GET
	Url:/api/backgrounds/:/backgroundId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“backgrounds”:{
	“id”:1,
	“url:”this is a url”
}}
# Body
## Get all bodies
### Request 
	Method:GET
	Url:/api/bodies
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“bodies”:{
	“id”:1,
	“url:”this is a url”
}}

## Get bodies with body id
### Request 
	Method:GET
	Url:/api/bodies/:/bodyId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“bodies”:{
	“id”:1,
	“url:”this is a url”
}}
# Face
## Get all faces
### Request 
	Method:GET
	Url:/api/faces
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“faces”:{
	“id”:1,
	“url:”this is a url”
}}

## Get faces with face id
### Request 
	Method:GET
	Url:/api/faces/:/faceId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“faces”:{
	“id”:1,
	“url:”this is a url”
}}
# Hair
## Get all hairs
### Request 
	Method:GET
	Url:/api/faces
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“hairs”:{
	“id”:1,
	“url:”this is a url”
}}

## Get hair with hair id
### Request 
	Method:GET
	Url:/api/faces/:/faceId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“hairs”:{
	“id”:1,
	“url:”this is a url”
}}
# Daily
## Get dailies with user id
### Request 
	Method:GET
	Url:/api/dailes/:/userId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“dailies”:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“start_date”:”01/02/2024”,
	“days”:”Thu Sat”, 
	“checklist”:”breathe, run”,
	“streak”:2,
	“completed”:”false”
## Get dailies with daily id
### Request 
	Method:GET
	Url:/api/dailies/:/dailyId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“dailies”:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“start_date”:”01/02/2024”,
	“days”:”Thu Sat”, 
	“checklist”:”breathe, run”,
	“streak”:2,
	“completed”:”false”

## Create daily
### Request 
	Method:POST
	Url:/api/dailies/
	Body:{
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“start_date”:”01/02/2024”,
	“days”:”Thu Sat”, 
	“checklist”:”breathe, run”,
	“streak”:2,
	“Completed”:”false”
}
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“start_date”:”01/02/2024”,
	“days”:”Thu Sat”, 
	“checklist”:”breathe, run”,
	“streak”:2,
	“completed”:”false”
}
## Edit daily
### Request 
	Method:PUT
	Url:/api/dailies/:/dailyId
	Body:{
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“start_date”:”01/02/2024”,
	“days”:”Thu Sat”, 
	“checklist”:”breathe, run”,
	“streak”:2,
	“Completed”:”false”
}
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“start_date”:”01/02/2024”,
	“days”:”Thu Sat”, 
	“checklist”:”breathe, run”,
	“streak”:2,
	“completed”:”false”
}
## Delete a daily with daily id
### Request 
	Method:DELETE
	Url:/api/dailies/:/dailyId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“dailies”:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“start_date”:”01/02/2024”,
	“days”:”Thu Sat”, 
	“checklist”:”breathe, run”,
	“streak”:2,
	“completed”:”false”
}

# Habit
## Get habits with user id
### Request 
	Method:GET
	Url:/api/habits/:/userId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“habits”:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“positive”:”true”
	“streak”:2,
	“completed”:”false”
}
## Get habits with habit id
### Request 
	Method:GET
	Url:/api/habits/:/habitId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“habits”:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“positive”:”true”
	“streak”:2,
	“completed”:”false”
}
## Create habit
### Request 
	Method:POST
	Url:/api/habits/
	Body:{
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“positive”:”true”,
	“streak”:2,
	“Completed”:”false”
}
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“positive”:”false”
	“streak”:2,
	“completed”:”false”
}
## Edit habit
### Request 
	Method:PUT
	Url:/api/habit/:/habitId
	Body:{
		“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“positive”:”true”
	“streak”:2,
	“Completed”:”false”
}
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“start_date”:”01/02/2024”,
	“days”:”Thu Sat”, 
	“checklist”:”breathe, run”,
	“streak”:2,
	“completed”:”false”
}
## Delete a habit with habit id
### Request 
	Method:DELETE
	Url:/api/habits/:/habitId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“positive”:”true”
	“streak”:2,
	“completed”:”false”


# To Do
## Get to dos with user id
### Request 
	Method:GET
	Url:/api/to_dos/:/userId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“to_dos”:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“tags”:”tags here”,
			“due_date”:”01/02/24”,
			“checklist”:”this,is,checklist”
	“completed”:”false”
}
## Get to dos with to do id
### Request 
	Method:GET
	Url:/api/to_dos/:/habitId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{“to_dos”:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“tags”:”tags here”,
			“due_date”:”01/02/24”,
			“checklist”:”this,is,checklist”
	“completed”:”false”
}
## Create to_do
### Request 
	Method:POST
	Url:/api/to_dos/
	Body:{
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“tags”:”tags here”,
			“due_date”:”01/02/24”,
			“checklist”:”this,is,checklist”
	“completed”:”false”
}
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“duration”:3,
	“tags”:”tags here”,
	“positive”:”false”
	“streak”:2,
	“completed”:”false”
}
## Edit to do
### Request 
	Method:PUT
	Url:/api/to_dos/:/todosId
	Body:{
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“tags”:”tags here”,
			“due_date”:”01/02/24”,
			“checklist”:”this,is,checklist”
	“completed”:”false”
}
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“tags”:”tags here”,
			“due_date”:”01/02/24”,
			“checklist”:”this,is,checklist”
	“completed”:”false”
}
## Delete a to do with to do id
### Request 
	Method:DELETE
	Url:/api/to_dos/:/todoId
	Body:none
### Successful Response when there is a user logged in 
	Status Code:200
	Headers:Content type: application/json
	Body:{
	“id”:1,
	“user_id”:1,
	“title”:”this a title”,
	“notes”:”notes go here”,
	“difficulty”:2,
	“tags”:”tags here”,
			“due_date”:”01/02/24”,
			“checklist”:”this,is,checklist”
	“completed”:”false”
}
