---
title: Contact
nav:
  order: 6
  tooltip: Email, address, and location
---

# {% include icon.html icon="fa-regular fa-envelope" %}Contact

We welcome inquiries from prospective students, collaborators, and anyone interested in our work. Whether you'd like to discuss a research question, explore a possible collaboration, or learn more about joining the group, please get in touch using the details below.

**Looking for a job? See our [open positions]({{ 'join/' | relative_url }})**.

Faculty of Medicine, Health and Life Science  
Swansea University Medical School  
Singleton Campus  
Swansea, SA2 8PP  
UK

{%
  include button.html
  type="email"
  text="Dr. Laura Galante<br/>  
  laura.galante@swansea.ac.uk"
  link="laura.galante@swansea.ac.uk"
%}
{%
  include button.html
  type="email"
  text="MilkINESS UK Study Team<br/>  
  milkinessuk@swansea.ac.uk"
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
  text="Swansea University<br/>View on Google Maps"
  target="_blank"
  tooltip="Our location on Google Maps for easy navigation>"
  link="https://maps.app.goo.gl/rdqzoXXCcDZ1ujUX6"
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
