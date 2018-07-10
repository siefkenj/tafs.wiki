# GET 

## Getting Survey Data 
### Ways to call:
* `student_survey.php?what=get_surveys&user_id=<user_id>&survey_instance_id=<survey_instance_id>`
* `student_survey.php?what=get_surveys&user_id=<user_id>&override_token=<override_token>`

Returns survey question data. If an override token is provided, the survey data returned will be for the survey with the specified override token.

# POST

## Returning Survey Responses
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

Submit student's response for survey.