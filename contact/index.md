---
title: Contact
nav:
  order: 6
  tooltip: Email, address, and location
---

# {% include icon.html icon="fa-regular fa-envelope" %}Contact

We welcome inquiries from prospective students, collaborators, and anyone interested in our work. Whether you'd like to discuss a research question, explore a possible collaboration, or learn more about joining the group, please get in touch using the details below.

Faculty of Medicine, Health and Life Science,
Swansea University Medical School, 
Singleton campus
Swansea, 
SA2 8PP
UK

{%
  include button.html
  type="email"
  text="Dr. Laura Galante"
  link="laura.galante@swansea.ac.uk"
%}
{%
  include button.html
  type="email"
  text="MilkINESS UK Study Team"
  link="MilkINESSUK@swansea.ac.uk"
%}
{% comment %}
{%
  include button.html
  type="phone"
  text="(555) 867-5309"
  link="+1-555-867-5309"
%}
{% endcomment %}
{%
  include button.html
  type="address"
  tooltip="Our location on Google Maps for easy navigation"
  link="https://www.google.it/maps/place/Swansea+Medicine/@51.6083468,-3.9834003,20.67z/data=!3m1!5s0x486e8b31ae178171:0x34a3b442458ea69e!4m6!3m5!1s0x486e8b31c0991041:0x9f6a8e0d34d9cc40!8m2!3d51.6083781!4d-3.9831889!16s%2Fm%2F0465j4k?hl=it&authuser=0&entry=ttu&g_ep=EgoyMDI2MTIxNi4wIKXMDSoASAFQAw%3D%3D"
%}

{% comment %}
{% include section.html %}

{% capture col1 %}

{%
  include figure.html
  image="images/photo.jpg"
  caption="Lorem ipsum"
%}

{% endcapture %}

{% capture col2 %}

{%
  include figure.html
  image="images/photo.jpg"
  caption="Lorem ipsum"
%}

{% endcapture %}

{% include cols.html col1=col1 col2=col2 %}

{% include section.html dark=true %}

{% capture col1 %}
Lorem ipsum dolor sit amet  
consectetur adipiscing elit  
sed do eiusmod tempor
{% endcapture %}

{% capture col2 %}
Lorem ipsum dolor sit amet  
consectetur adipiscing elit  
sed do eiusmod tempor
{% endcapture %}

{% capture col3 %}
Lorem ipsum dolor sit amet  
consectetur adipiscing elit  
sed do eiusmod tempor
{% endcapture %}

{% include cols.html col1=col1 col2=col2 col3=col3 %}

{% endcomment %}
