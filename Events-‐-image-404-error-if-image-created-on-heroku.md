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
