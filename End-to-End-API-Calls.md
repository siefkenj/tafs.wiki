# TA View


## Get all surveys
Getting a list of surveys corresponding to TA.

`get_info.php?what=surveys&user_id=woods13`

## Editing survey
### Getting list of questions and survey package
Getting questions and survey data to be converted to survey instance

`get_info.php?what=surveys&user_id=woods13&survey_id=100`

### Modify survey
Change a selected question

`post_info.php?what=surveys&user_id=woods13&survey_id=100&level=section&action=add_or_update`

body
```
{
    ta_survey_choices:{
        section_id:1,
        choices: [1, 2, 3, 4, 5, 6]
    },
    name: "woods13"
}
```

### Launch Survey

`post_info.php?what=launch_survey&user_id=woods13&survey_id=100`

## View All Available Survey Results

`get_info.php?what=survey_results&user_id=butler84&target_ta=butler84`

## View Results for Specific Survey Instance

`get_info.php?what=survey_results&user_id=butler84&target_ta=butler84&survey_id=41`

# TA View

## Get utorid

`student_survey.php?what=get_auth_info`

## Get TA data for provided override token

`student_survey.php?what=get_ta&user_id=woods13&override_token=HLF43W`

## Get Survey Data

`student_survey.php?what=get_surveys&user_id=woods13&override_token=HLF43W`

## Submit Survey Responses

`student_survey.php?what=post_surveys&user_id=woods13&survey_instance_id=1`

body
```
{
    "survey_instance_id":1,
    "responses":[
        {
            "question_id":1,
            "response":"Response test"
        }
    ]
}
```