---
layout: default
---

<head>
<style>
.profile-container {
 display: flex;
 flex-direction: row;
 flex-wrap: wrap;
 justify-content: center;
 align-items: center;
 gap: 15px 15px;
 max-width: 100%;
 margin-left: auto;
 margin-right: auto;
 margin-top: 20px;
 margin-bottom: 20px;
}
.extra {
 object-fit: cover;
 text-align: center;
 max-width: 20em;
 max-height: 24em;
}
.profile {
 width: 32em;
 height: 32em;
 object-fit: cover;
}

@media print, screen and (max-width: 720px) {
 .profile {
  width: 100%;
 }
}

</style>
</head>

<!-- Replace `example_student` with your name -->
<img src="{{ site.baseurl }}/assets/img/example_student.png" alt="Placeholder Image" class="center profile">

<!-- Replace `Example Student` with your name and include your start date-->
# **Example Student (2023 - present)**

<!-- Add your contact info if you'd like. This shows up under your name as: email | LinkedIn logo
     * email: your @wisc.edu email address
     * linkedin: the full URL of your LinkedIn profile
     Leave out email="..." or linkedin="..." to hide that item,
     or delete this whole line to show no contact info. -->
{% include contact.html email="example.student@wisc.edu" linkedin="https://www.linkedin.com/in/your-profile/" %}

<!-- Choose your title -- feel free to be professionally silly -->
**Role in the Cersonsky Lab**\
I am here until we add real people to the website.

<!-- Name at least one research topic amongst this list -->
**Things I'm excited about right now**\
finally having a face.

<!-- Ultimately, we'll use this section to
     include papers and talks, and contributions
     But for now put whatever you want -->
**Cool stuff I've done**\
I helped build this website.


<!-- If you have photos you would like to exhibit,
     save them as `/assets/member_images/your_name_photo_#.png`
     and replace example_student below -->

<div class="profile-container">
<div>
<img src="{{ site.baseurl }}/assets/img/example_student_1.png" class="extra"> 
</div>
<div>
<img src="{{ site.baseurl }}/assets/img/example_student_2.png" class="extra">
</div>
<div>
<img src="{{ site.baseurl }}/assets/img/example_student_3.png" class="extra">
</div>
</div>
