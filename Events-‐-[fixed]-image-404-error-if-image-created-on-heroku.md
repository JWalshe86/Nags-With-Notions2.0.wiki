Images add correctly when debug set to True locally but not when set to false
Images also do not display when an event is created on heroku and an event associated with it. 

From [reddit](https://www.reddit.com/r/django/comments/nhx1l7/after_deployment_of_my_django_web_app_on_heroku/) This appears to be the issue "___If the images are files uploaded through forms on the website, whether admin or the public front end, i.e. “Media” files, then you can’t host or serve them from Heroku. The file system is ephemeral and any files not in your repository will periodically disappear. You should probably use [django-storages](https://django-storages.readthedocs.io/en/latest/) and one of the services it supports to host and serve Media files."___

Will follow the Code Institute Boutique Ado [guide](https://learn.codeinstitute.net/courses/course-v1:CodeInstitute+EA101+2/courseware/eb05f06e62c64ac89823cc956fcd8191/40cc2543c48643fda09351da6fa90579/) to hosting on Amazon. 

Navigated to Amazon S3 bucket [page](https://eu-north-1.console.aws.amazon.com/s3/home?region=eu-north-1#)

* Created a new bucket and named it nags-with-notions2.0
* Unchecked block all public access
## Nags-With-Notions2.0 Bucket Created
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/e7304c54-6873-428c-bfff-fc1ba6d6034d)

### Properties
* Enabled static website hosting
* Default values used for index and error documents

### Permissions
* Pasted the following into the cors configuration:
```
[
  {
      "AllowedHeaders": [
          "Authorization"
      ],
      "AllowedMethods": [
          "GET"
      ],
      "AllowedOrigins": [
          "*"
      ],
      "ExposeHeaders": []
  }
]
```
* Clicked the policy section and clicked on policy generator
Selected `S3 Bucket Policy` as Policy Type & put `*` in Principal & selected 'get object' for Actions 
& copied the ARN from the properties tab and placed it in the policy doc. Clicked add statement & generate policy
* Copied this policy into the bucket policy editor & add a /* to the end of the resource key
 ```
{
  "Id": "Policy1719774887816",
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1719774859542",
      "Action": [
        "s3:GetObject"
      ],
      "Effect": "Allow",
      "Resource": "arn:aws:s3:::nags-with-notions2.0/*",
      "Principal": "*"
    }
  ]
}
```
Using ACLs enabled to allow public access* not sure on this point
This allows me to give 'list' and 'read' access to Everyone
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/38f26b1f-7a59-461e-bafa-6ce9d35f1a83)

![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/5d771af5-60e1-4853-8709-952f10eacdf7)

## Identity & Access Management
* Created a new user group
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/e95082a8-94dc-4eb1-be09-fe435d3270cf)
* Clicked policy & create policy
* Went to JSON tab & clicked import manage policy & selected the S3FullAccess policy & pasted the ARN into the resource value
```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": [
				"s3:*",
				"s3-object-lambda:*"
			],
			"Resource": [
			    "arn:aws:s3:::nags-with-notions2.0",
                            "arn:aws:s3:::nags-with-notions2.0/*"
			    ]
		}
	]
}
```
* Give name & description of NWN's in 'Review and Create'
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/122437ae-ba94-472d-a1cf-0f6cd804caa5)

### Attach policy to group

Attached NWN policy to NWN user group
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/9fd0d45b-edfd-4030-882c-c5665e1c65c1)

### Create User
**Says give programmatic access after creating the IAM user**
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/ef80ca92-eecd-4896-8257-78b19a4c0e9b)
* Added user to NWN group
🎉 User created
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/ab597211-d572-41a7-ab3c-d230b381c447)

Chose 'Application running outside AWS' when generating an access key for the user
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/b10ec458-1ee4-4771-8f3a-48a7f772d7e3)

* Created a secret access key & downloaded the .csv file
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/44a6439d-9170-4a3d-9c12-1e70b30eb6db)

## Connecting Django to S3

* Add 2 packages:
`pip install boto3`
`pip install django-storages`

* Add storages to installed apps 
Added these settings to settings.py
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/39192874-ddfc-4162-9b6f-84820172d8b6)
* Then went to heroku and inserted the real values into the projects config variables
* Also set a key called 'use_aws' so the settings file knows it's in the correct environment to use the aws settings
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/0727158f-1b62-4b94-ab56-6db1b5fc1ea0)
* Removed the disable collect static variable
Need to tell django where to get the static files for production with 
`AW3_S3_CUSTOM_DOMAIN = f'{AWS_STORAGE_BUCKET_NAME}.s3.amazonaws.com'`

**KEY TO THIS ISSUE**
In order to tell django to store files in the S3 bucket when using heroku a custom_storages.py file is created. 
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/b607ed54-2d43-4f7d-a1f3-a0a25c8833e8)

* Add settings so when in heroku, images are sought & stored in S3 instead of the localhost settings.
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/70d5d96a-20de-42ae-90ea-474b6ab08cbf)

Got this error
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/3c113b9c-6e54-407e-9f9e-54a26c69973f)
Then this error
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/6ef740db-45ed-44b5-a974-bc45bce12615)


Everyone has list and READ access
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/f52ebdff-cead-46ec-87f1-ee1f8f186adc)

From [stackoverflow_answer](https://stackoverflow.com/questions/59615713/trouble-downloading-s3-bucket-objects-through-boto3-error-403-headobject-forbi)
"Typically when you see a 403 on HeadObject despite having the s3:GetObject permission, it's because the s3:ListObjects permission wasn't provided for the bucket AND your key doesn't exist. It's a security measure to prevent exposing information about what objects are or aren't in your bucket. When you have both the s3:GetObject permission for the objects in a bucket, and the s3:ListObjects permission for the bucket itself, the response for a non-existent key is a 404 "no such key" response. If you only have s3:GetObject permission and request a non-existent object, the response is a 403 "access denied"."

![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/49c2f0e0-52ac-45f6-bd6b-78876cc952e5)


I had a typo in my heroku config vars. Now I get this error:
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/d3219319-416f-4995-8eac-28624c8787ee)

Deployment was successful but now getting bad request 400: 
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/97bc420f-b3d8-4670-b934-696593481211)

Set debug to true and got the following:
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/735237cf-2eba-4f1b-937c-73ca3ebf709d)

Following this [stackoverflow_answer](https://stackoverflow.com/questions/43529912/suspicious-operation-attempted-access-to-denied-while-loading-static-files) removing the leading slash fixed this error. 

Site rendering on heroku now:
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/130763f0-9228-462f-a89c-2ab0b9a02b9d)

Image not add when adding event on heroku
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/88b3bf8f-fe80-4090-ab0a-ef1bddf24bc9)

get 'site unsafe' when click on image
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/c4fb0247-c309-4bac-862d-f6587f6baf1d)

Image now renders
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/48b2119e-8a74-44c8-b9e1-aecb14bc52dc)

![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/fcf839bf-5b33-4953-9dab-837f699e8bdb)

No longer getting 'site unsafe' after saying 'allow' to the amazon site the first time. Images uploading correctly on heroku now when adding events
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/31858fc3-4e1e-40b9-a431-8c44bc15772b)





