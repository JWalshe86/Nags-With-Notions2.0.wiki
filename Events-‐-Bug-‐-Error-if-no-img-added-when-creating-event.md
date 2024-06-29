If an event is created with no img chosen the following error displays:
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/20c0d58b-16a5-46ff-aa0f-86dea4381f0b)
This [code](https://github.com/JWalshe86/McPlantsNavan/blob/main/plants/templates/plants/add_plant.html) appears to address this
```
<div class="row">
            <div class="col-12 col-md-6">
                <form method="POST" action="{% url 'add_plant' %}" class="form mb-2" enctype="multipart/form-data">
                    {% csrf_token %}
		    {% for field in form %}
		        {% if field.name != 'image' %}
                    {{ field | as_crispy_field }}
		        {% else %}
			   {{ field }}
			{% endif %}
		    {% endfor %}
                    <div class="text-right">
                        <a class="btn btn-outline-black rounded-0" href="{% url 'plants' %}">Cancel</a>
                        <button class="btn btn-black rounded-0" type="submit">Add Plant</button>
                    </div>
                </form>
            </div>            
        </div>
```

Same error
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/3226b203-ffe8-4105-b927-c9a2d903e57e)

May need this [code](https://github.com/JWalshe86/McPlantsNavan/blob/main/plants/templates/plants/event_detail.html) in event_detail.html
```
<div class="container bg-white">
	<div class="row">
		<div class="col-12 col-md-6 col-lg-4 offset-lg-2">
			<div class="image-container my-5">
				<h1> {{ event.name }} </h1>
				<p> {{ event.start_date }}
				{% if event.image %}
				<a href="{{ plant.image.url }}" target="_blank">
					<img
						class="card-img-top img-fluid"
						src="{{ event.image.url }}"
						alt="{{ event.name }}"
					/>
				</a>
				{% else %}
				<a href="">
					<img
						class="card-img-top img-fluid"
						src="{{ MEDIA_URL }}noimage.png"
						alt="{{ event.name }}"
					/>
				</a>
				{% endif %}
		        <p>{{ event.description }}</p>
			</div>
		</div>
```
The issue appears to have been using 'event.image.url' instead of 'event.image_url' as it's defined in models.py. Changing this appears to have resolved this error. 
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/394e0c9d-a615-42e2-a540-5b30b7559939)
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/04df4b95-8700-464b-a950-4abf8b83f7e9)
Need a 'no-img' image.

Noimage not being found due to id of event on url
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/324554ec-b9b4-4cd8-acf3-554f5f5d1f91)

Added a noimg found to the media dir & changed src='media/noimage.png' in the event_details.html if no image block
![image](https://github.com/JWalshe86/Nags-With-Notions2.0/assets/139468339/f833f5bf-fcfc-4217-a84b-99a063e4f472)
