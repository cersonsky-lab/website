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
<img src="{{ site.baseurl }}/assets/img/simon_hjaltason.jpg" alt="Placeholder Image" class="center profile">

<!-- Replace `Example Student` with your name and include your start date-->
# **Simon Hjaltason (2026 - present)**

<!-- Add your contact info if you'd like. This shows up under your name as: email | LinkedIn logo
     * email: shjaltason@wisc.edu
     * linkedin: www.linkedin.com/in/simon-hjaltason-a3a687262/
     Leave out email="..." or linkedin="..." to hide that item,
     or delete this whole line to show no contact info. -->
{% include contact.html email="shjaltason@wisc.edu" linkedin="https://www.linkedin.com/in/simon-hjaltason-a3a687262/" %}

<!-- Choose your title -- feel free to be professionally silly -->
**Role in the Cersonsky Lab**\
Graduate Student Researcher

<!-- Name at least one research topic amongst this list -->
**Things I'm excited about right now**\
Crystal structure prediction under external electric fields.

<!-- Ultimately, we'll use this section to
     include papers and talks, and contributions
     But for now put whatever you want -->
**Cool stuff I've done**\
My hobby is making yogurt.


<!-- If you have photos you would like to exhibit,
     save them as `/assets/member_images/your_name_photo_#.png`
     and replace example_student below -->

