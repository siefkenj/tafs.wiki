# GET 

## Getting Survey Data 
### Ways to call:
* `student_survey.php?what=get_surveys&user_id=<user_id>&override_token=<override_token>`

Returns survey question data. If an override token is provided, the survey data returned will be for the survey with the specified override token.


## Getting TA Information for the Survey Instance
### Ways to call:
* `student_survey.php?what=get_ta&user_id=<user_id>&override_token=<override_token>`

Returns a package containing the TA information for the specified survey instance. Within the package, the TA's:
1. user_id
2. Name
3. Photo

are included.


# POST

## Returning Survey Responses

Submit student's response for survey.
### Ways to call:
* `student_survey.php?what=get_surveys&user_id=<user_id>&survey_instance_id=<survey_instance_id>`

#### The body of the request:

```
{
    survey_instance_id:int,
    responses:[
        {
            question_id:int,
            response:string
        },
        {
            question_id:int,
            response:string
        }
    ]
}
```

If it is a 500 or 404 error:
```
{ 
    TYPE:"error", 
    data: "<error_message>" 
} 
```

If the "POST" is successful:
```
{ 
   TYPE: "success"
}
```
