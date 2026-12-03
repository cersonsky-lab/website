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
<img src="{{ site.baseurl }}/assets/img/ethan_deutsch.png" alt="Placeholder Image" class="center profile">

<!-- Replace `Example Student` with your name and include your start date-->
# **Ethan Deutsch (2024 - present)**
Co-Advised with [Victor Zavala](https://zavalab.engr.wisc.edu/)

{% include contact.html email="egdeutsch@wisc.edu" linkedin="https://www.linkedin.com/in/ethan-deutsch-157984162/" %}

<!-- Choose your title -- feel free to be professionally silly -->
**Role in the Cersonsky Lab**\
Graduate Student Researcher

<!-- Name at least one research topic amongst this list -->
<p style="margin-bottom: 0"><strong>Things I'm excited about right now</strong></p>
<ul style="margin-top: 0">
<li>Using topological data analysis to characterize molecular dynamics simulations
     <ul style="margin-top: 0; margin-bottom: 0;">
     <li>Specifically, persistent homology applied to simulated glass formers</li>
     </ul></li>
<li>Physics-embedded sheaf complexes for better informed phenomena representation</li>
</ul>

<!-- Ultimately, we'll use this section to
     include papers and talks, and contributions
     But for now put whatever you want -->
**Cool stuff I've done**\
Weightlifting and spending time outdoors! Still learning and growing.

<!-- If you have photos you would like to exhibit,
     save them as `/assets/member_images/your_name_photo_#.png`
     and replace example_student below -->

<div class="profile-container">
<div>
<img src="{{ site.baseurl }}/assets/img/ethan_deutsch_1.png" class="extra"> 
</div>
<div>
<img src="{{ site.baseurl }}/assets/img/ethan_deutsch_3.jpeg" title="You're not gonna believe it" class="extra"> 
</div>
<div>
<img src="{{ site.baseurl }}/assets/img/ethan_deutsch_2.GIF" class="extra">
</div>
</div>

<div class="profile-container">
<div>
<img src="{{ site.baseurl }}/assets/img/ethan_deutsch_glass_4.gif" title="Kob-Andersen binary Lennard Jones glass former" class="extra">
</div>
<div>
<img src="{{ site.baseurl }}/assets/img/ethan_deutsch_toporain_5.png" class="extra">
</div>
</div>
