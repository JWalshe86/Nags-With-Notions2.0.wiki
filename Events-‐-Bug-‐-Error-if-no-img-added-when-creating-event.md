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