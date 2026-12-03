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
<img src="{{ site.baseurl }}/assets/img/charles_carroll.png" alt="Placeholder Image" class="center profile">

<!-- Replace `Example Student` with your name and include your start date-->
# **Charles Carroll (2023 - present)**

{% include contact.html email="chcarroll@wisc.edu" linkedin="https://www.linkedin.com/in/charles-h-carroll/" %}

<!-- Choose your title -- feel free to be professionally silly -->
**Role in the Cersonsky Lab**\
Graduate Student Researcher.

<!-- Name at least one research topic amongst this list -->
**Things I'm excited about right now**
* Representations in soft matter and in statistical mechanics. 
* Interplay between single molecule properties and condensed phases. 
* Watching turkeys.

<!-- Ultimately, we'll use this section to
     include papers and talks, and contributions
     But for now put whatever you want -->
**Cool stuff I've done**
* Simulations of an anisotropic organic glass and a charged polymer blend.
* Climbed a mountain.
* Sailed a dinghy.


<!-- If you have photos you would like to exhibit,
     save them as `/assets/member_images/your_name_photo_#.png`
     and replace example_student below -->

<div class="profile-container">
<div>
<img src="{{ site.baseurl }}/assets/img/charles_carroll_1.png" class="extra"> 
</div>
<div>
<img src="{{ site.baseurl }}/assets/img/charles_carroll_2.png" class="extra">
</div>
<div>
<img src="{{ site.baseurl }}/assets/img/charles_carroll_3.png" class="extra">
</div>
<div>
<img src="{{ site.baseurl }}/assets/img/charles_carroll_4.png" class="extra">
</div>
</div>


