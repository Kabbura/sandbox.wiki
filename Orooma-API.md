
# Session
## Login
#### POST: /api/user/session/v1/login
##### Request DTO
```json
{
	"email": String,
	"password": String,
	"device_id": (Optional) String,
	"app_code": int,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"access_token":  String,
		"is_profile_complete":  boolean,
		"profile": (Optional) {
			"first_name": (Optional) String,
			"middle_name": (Optional) String,
			"last_name": (Optional) String,
			"gender": (Optional) String,
			"date_of_birth": (Optional) String,
			"phone_number": (Optional) String,
			"other_phone_number": (Optional) String,
			"nationality": (Optional) String,
			"country_of_residence": (Optional) String,
			"city": (Optional) String,
			"area": (Optional) String,
			"employment_status": (Optional) String,
			"years_of_experience": (Optional) Integer,
			"profile_summary": (Optional) String,
			"martial_status": (Optional) String,
			"field_of_study": (Optional) [
				int,
			],
			"job_type": (Optional) [
				int,
			],
			"job_commitment": (Optional) [
				int,
			],
			"job_role": (Optional) [
				int,
			],
			"targeted_salary": (Optional) [
				int,
			],
			"has_car": (Optional) Boolean,
			"has_driving_license": (Optional) Boolean,
			"age_range": (Optional) Integer,
			"bio": (Optional) String,
			"email_verified": (Optional) Boolean,
			"cv_photo": (Optional) String,
		}
	}
}
```

-------
## Register
#### POST: /api/user/session/v1/register
##### Request DTO
```json
{
	"email":  String,
	"password":  String,
	"device_id":  String,
	"app_code":  int,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"access_token":  String,
	}
}
```

-------

---------


# Jobs
## Get jobs filters
#### GET: /api/user/jobs/v1/filter
##### Request DTO
```json
{
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"countries":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"cities":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"career_levels":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"job_roles":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"industries":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"min_yoe":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"salary_ranges":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"job_statuses":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"job_types":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"dates":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
	}
}
```

-------
## Get jobs
#### POST: /api/user/jobs/v1/jobs
##### Request DTO
```json
{
	"page_id":  int,
	"countries":  [
		String,
	],
	"cities":  [
		String,
	],
	"career_levels":  [
		String,
	],
	"job_roles":  [
		String,
	],
	"industries":  [
		String,
	],
	"min_yoe":  [
		String,
	],
	"salary_ranges":  [
		String,
	],
	"job_statuses":  [
		String,
	],
	"job_types":  [
		String,
	],
	"dates":  [
		String,
	],
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"jobs":  [
			{
				"id":  int,
				"added_on": (Optional) Long,
				"title":  String,
				"location":  String,
				"city":  String,
				"career_level": (Optional) String,
				"yoe":  String,
				"max_yoe": (Optional) String,
				"salary_range":  String,
				"salary_info": (Optional) String,
				"vacancies": (Optional) Integer,
				"employment_status": (Optional) String,
				"employment_type": (Optional) String,
				"education_level": (Optional) String,
				"job_role": (Optional) String,
				"industry": (Optional) String,
				"gender": (Optional) String,
				"issuer_id": (Optional) Integer,
				"company_name": (Optional) String,
				"closing_date": (Optional) Long,
				"company_pic": (Optional) String,
				"is_applied": (Optional) Boolean,
		}
		],
	}
}
```

-------
## Get job details
#### POST: /api/user/jobs/v1/details
##### Request DTO
```json
{
	"job_id": Integer,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"Details":  {
			"id":  int,
			"added_on": (Optional) Long,
			"title":  String,
			"location":  String,
			"city":  String,
			"career_level": (Optional) String,
			"yoe":  String,
			"max_yoe": (Optional) String,
			"salary_range":  String,
			"salary_info": (Optional) String,
			"vacancies": (Optional) Integer,
			"employment_status": (Optional) String,
			"employment_type": (Optional) String,
			"education_level": (Optional) String,
			"job_role": (Optional) String,
			"industry": (Optional) String,
			"gender": (Optional) String,
			"issuer_id": (Optional) Integer,
			"company_name": (Optional) String,
			"closing_date": (Optional) Long,
			"company_pic": (Optional) String,
			"is_applied": (Optional) Boolean,
		}
	}
}
```

-------
## Get description
#### POST: /api/user/jobs/v1/description
##### Request DTO
```json
{
	"job_id": Integer,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"description":  String,
	}
}
```

-------
## Apply
#### POST: /api/user/jobs/v1/apply
##### Request DTO
```json
{
	"id": Integer,
	"answers_list": (Optional) [
		{
			"question_id":  int,
			"answer":  String,
	}
	],
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"questions_list": (Optional) [
			{
				"question_id":  int,
				"question":  String,
		}
		],
	}
}
```

-------
## Apply V2
#### POST: /api/user/jobs/v2/apply
##### Request DTO
```json
{
	"id": Integer,
	"answers_list": (Optional) [
		{
			"question_id":  int,
			"answer_id":  int,
	}
	],
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"questions_list": (Optional) [
			{
				"question_id":  int,
				"question":  String,
				"answers":  [
					{
						"answer_id":  int,
						"answer":  String,
				}
				],
		}
		],
		"not_completed": (Optional) String,
	}
}
```

-------

---------


# Couses
## Get courses
#### POST: /api/user/courses/v1/courses
##### Request DTO
```json
{
	"page_id":  int,
	"categories":  [
		String,
	],
	"providers":  [
		String,
	],
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"courses":  [
			{
				"id":  int,
				"title":  String,
				"fees":  double,
				"picture":  String,
				"center_name":  String,
				"course_time":  String,
				"center_pic":  String,
				"description":  String,
				"address":  String,
				"phone":  String,
				"noh":  int,
				"instructor_photo_uri":  String,
				"instructor_bio":  String,
				"issuer_id":  int,
		}
		],
	}
}
```

-------
## Get courses filters
#### GET: /api/user/courses/v1/filter
##### Request DTO
```json
{
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"categories":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
		"providers":  {
			"name":  String,
			"options":  [
				{
					"id":  String,
					"name":  String,
					"count":  int,
			}
			],
		}
	}
}
```

-------
## Apply
#### POST: /api/user/courses/v1/apply
##### Request DTO
```json
{
	"id":  int,
}
```

##### Response DTO
```json
{
	"status": String,
	{
	}
}
```

-------
## Submit inquiry
#### POST: /api/user/courses/v1/inquiries/submit
##### Request DTO
```json
{
	"id":  int,
	"message":  String,
}
```

##### Response DTO
```json
{
	"status": String,
	{
	}
}
```

-------

---------


# Keywords
## Get keywords
#### POST: /api/user/keywords/v1/all
##### Request DTO
```json
{
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"keywords":  [
			String,
		],
	}
}
```

-------
## Update keywords
#### POST: /api/user/keywords/v1/update
##### Request DTO
```json
{
	"keywords":  [
		String,
	],
}
```

##### Response DTO
```json
{
	"status": String,
	{
	}
}
```

-------

---------


# Profile
## Percentage
#### POST: /api/user/profile/v1/percentage
##### Request DTO
```json
{
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"percentage":  int,
		"showCvButton":  boolean,
	}
}
```

-------
## update
#### POST: /api/user/profile/v1/update
##### Request DTO
```json
{
	"device_id": (Optional) String,
	"first_name": (Optional) String,
	"middle_name": (Optional) String,
	"last_name": (Optional) String,
	"gender": (Optional) String,
	"date_of_birth": (Optional) String,
	"phone_number": (Optional) String,
	"other_phone_number": (Optional) String,
	"nationality": (Optional) String,
	"country_of_residence": (Optional) String,
	"city": (Optional) String,
	"area": (Optional) String,
	"employment_status": (Optional) String,
	"years_of_experience": (Optional) Integer,
	"profile_summary": (Optional) String,
	"martial_status": (Optional) String,
	"field_of_study": (Optional) [
		int,
	],
	"job_type": (Optional) [
		int,
	],
	"job_commitment": (Optional) [
		int,
	],
	"job_role": (Optional) [
		int,
	],
	"targeted_salary": (Optional) [
		int,
	],
	"has_car": (Optional) Boolean,
	"has_driving_license": (Optional) Boolean,
	"age_range": (Optional) Integer,
	"email_verified": (Optional) Boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
	}
}
```

-------
## profile
#### POST: /api/user/profile/v1/profile
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"profile": (Optional) {
			"first_name": (Optional) String,
			"middle_name": (Optional) String,
			"last_name": (Optional) String,
			"gender": (Optional) String,
			"date_of_birth": (Optional) String,
			"phone_number": (Optional) String,
			"other_phone_number": (Optional) String,
			"nationality": (Optional) String,
			"country_of_residence": (Optional) String,
			"city": (Optional) String,
			"area": (Optional) String,
			"employment_status": (Optional) String,
			"years_of_experience": (Optional) Integer,
			"profile_summary": (Optional) String,
			"martial_status": (Optional) String,
			"field_of_study": (Optional) [
				int,
			],
			"job_type": (Optional) [
				int,
			],
			"job_commitment": (Optional) [
				int,
			],
			"job_role": (Optional) [
				int,
			],
			"targeted_salary": (Optional) [
				int,
			],
			"has_car": (Optional) Boolean,
			"has_driving_license": (Optional) Boolean,
			"age_range": (Optional) Integer,
			"bio": (Optional) String,
			"email_verified": (Optional) Boolean,
			"is_profile_complete":  boolean,
			"cv_photo": (Optional) String,
			"cv_url": (Optional) String,
		}
	}
}
```

-------
## education
#### POST: /api/user/profile/v1/education
##### Request DTO
```json
{
	"id": (Optional) Integer,
	"institution": String,
	"field_of_study": String,
	"degree_id": Integer,
	"grade_id": (Optional) Integer,
	"start_date": Integer,
	"end_date": Integer,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"id":  int,
	}
}
```

-------
## education
#### GET: /api/user/profile/v1/education
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"entries":  [
			{
				"id": (Optional) Integer,
				"institution":  String,
				"field_of_study":  String,
				"degree_id": (Optional) Integer,
				"grade_id": (Optional) Integer,
				"start_date": (Optional) Integer,
				"end_date": (Optional) Integer,
		}
		],
	}
}
```

-------
## no_work_experience
#### POST: /api/user/profile/v1/no_work_experience
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"isValid":  boolean,
	}
}
```

-------
## work_experience
#### POST: /api/user/profile/v1/work_experience
##### Request DTO
```json
{
	"id": (Optional) Integer,
	"company": String,
	"country": String,
	"career_level": Integer,
	"since_month": Integer,
	"since_year": Integer,
	"until_month": (Optional) Integer,
	"until_year": (Optional) Integer,
	"title": String,
	"role": Integer,
	"sub_role": Integer,
	"company_industry": Integer,
	"role_desc": String,
	"company_size": Integer,
	"currently_there": Boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"id":  int,
	}
}
```

-------
## work_experience
#### GET: /api/user/profile/v1/work_experience
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"entries":  [
			{
				"id":  int,
				"company":  String,
				"country":  String,
				"career_level":  int,
				"since_month":  int,
				"since_year":  int,
				"until_month": (Optional) Integer,
				"until_year": (Optional) Integer,
				"title": (Optional) String,
				"role":  int,
				"sub_role":  int,
				"company_industry":  int,
				"role_desc":  String,
				"company_size":  int,
				"currently_there":  boolean,
		}
		],
	}
}
```

-------
## course_experience
#### POST: /api/user/profile/v1/course_experience
##### Request DTO
```json
{
	"id": (Optional) Integer,
	"name": String,
	"institution": String,
	"date_finished": String,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"id":  int,
	}
}
```

-------
## course_experience
#### GET: /api/user/profile/v1/course_experience
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"entries":  [
			{
				"id": (Optional) Integer,
				"name":  String,
				"institution":  String,
				"date_finished": (Optional) String,
		}
		],
	}
}
```

-------
## language
#### POST: /api/user/profile/v1/language
##### Request DTO
```json
{
	"id": (Optional) Integer,
	"code": String,
	"proficiency": Integer,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"id":  int,
	}
}
```

-------
## language
#### GET: /api/user/profile/v1/language
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"entries":  [
			{
				"id": (Optional) Integer,
				"code":  String,
				"proficiency":  int,
		}
		],
	}
}
```

-------
## tool
#### POST: /api/user/profile/v1/tool
##### Request DTO
```json
{
	"id": (Optional) Integer,
	"name": String,
	"proficiency": int,
	"yoe": int,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"id":  int,
	}
}
```

-------
## tool
#### GET: /api/user/profile/v1/tool
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"entries":  [
			{
				"id": (Optional) Integer,
				"name":  String,
				"proficiency":  int,
				"yoe":  int,
		}
		],
	}
}
```

-------
## certificate
#### POST: /api/user/profile/v1/certificate
##### Request DTO
```json
{
	"id": (Optional) Integer,
	"name": String,
	"organization": String,
	"date_awarded": String,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"id":  int,
	}
}
```

-------
## certificate
#### GET: /api/user/profile/v1/certificate
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"entries":  [
			{
				"id": (Optional) Integer,
				"name":  String,
				"organization": (Optional) String,
				"date_awarded": (Optional) String,
		}
		],
	}
}
```

-------
## award
#### POST: /api/user/profile/v1/award
##### Request DTO
```json
{
	"id": (Optional) Integer,
	"title": String,
	"organization": String,
	"date_awarded": String,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"id":  int,
	}
}
```

-------
## award
#### GET: /api/user/profile/v1/award
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"entries":  [
			{
				"id": (Optional) Integer,
				"title":  String,
				"organization": (Optional) String,
				"date_awarded": (Optional) String,
		}
		],
	}
}
```

-------
## publication
#### POST: /api/user/profile/v1/publication
##### Request DTO
```json
{
	"id": (Optional) Integer,
	"name": String,
	"url": String,
	"description": String,
	"date_published": String,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"id":  int,
	}
}
```

-------
## publication
#### GET: /api/user/profile/v1/publication
##### Request DTO
```json
{
	"isValid":  boolean,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"entries":  [
			{
				"id": (Optional) Integer,
				"name": (Optional) String,
				"url": (Optional) String,
				"description": (Optional) String,
				"date_published": (Optional) String,
		}
		],
	}
}
```

-------
## view
#### POST: /api/user/profile/v1/view
##### Request DTO
```json
{
	"courseIid": (Optional) Integer,
	"jobId": (Optional) Integer,
	"blogId": (Optional) Integer,
	"opportunityId": (Optional) Integer,
}
```

##### Response DTO
```json
{
	"status": String,
	{
		"keywords":  [
			String,
		],
	}
}
```

-------
## delete
#### POST: /api/user/profile/v1/delete
##### Request DTO
```json
{
	"educationId": (Optional) Integer,
	"workExperienceId": (Optional) Integer,
	"courseExperienceId": (Optional) Integer,
	"languageId": (Optional) Integer,
	"toolId": (Optional) Integer,
	"certificateId": (Optional) Integer,
	"awardId": (Optional) Integer,
	"publicationId": (Optional) Integer,
}
```

##### Response DTO
```json
{
	"status": String,
	{
	}
}
```

-------
## cv photo
#### POST: /api/user/profile/v1/cv_photo
##### Request DTO
```json
{
}
```

##### Response DTO
```json
{
	"status": String,
	{
	}
}
```

-------
## upload
#### POST: /api/user/profile/v1/cv/upload
##### Request DTO
```json
{
}
```

##### Response DTO
```json
{
	"status": String,
	{
	}
}
```

