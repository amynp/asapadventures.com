---
layout: front-page-template
bannerImage: /http://photos-2.asapadventures.com/blogs/2023philippinesjapan/2024-01-01/PXL_20240101_033533360.jpg_compressed.JPEG
title: Hong Kong and Japan 2026/2027
subHeading: Our first group trip in a while. 
skipfeed: true
---

<div class="text-uppercase adventure-list experience">
  {% for day in site.blog-2026-hongkong-japan reversed %}
    <div class="col-md-6 col-sm-6 animated fadeInUp" data-wow-delay="0.1s" data-wow-duration="1s">
      <a href="{{day.url | prepend: site.baseurl}}">
        <img src="{{ day.bannerImage }}"  alt="" class="img-responsive">
        <div class="overlay-lnk text-uppercase text-center">
          <i class="icon icon-streetsign"></i>
          <h5>{{ day.title }}</h5>
          <h6>{{ day.subHeading }}</h6>
        </div>
      </a>
    </div>
  {% endfor %}
</div>
