---
layout: default
title: 2027 Denver Suscon
description: >
  The 2027 Denver Suscon, a registrant-only hook suspension event focused on education and community,
  October 15 to 18, 2027 at Void Studios in Denver.
---

<article>
    <h1 class="display-5">{{ page.title }}</h1>
    <p class="lead">
        Join us for the 2027 Denver Suscon, a registrant-only event focused on education and community.
    </p>

    {% include heading_block.html title="Event Details" icon="bi-list-ul" %}

    <p>
        The Denver Suspension Collective's Suscon returns to Void Studios for four days of classes,
        suspensions and community. Please note that this event is not open to the public and is for registrants only.
    </p>

    <ul class="list-group list-unstyled">
      <li class="my-2">
        <i class="bi bi-calendar3 pe-2"></i>
        <b>Dates:</b> October 15 &mdash; October 18, 2027
      </li>
      <li class="my-2">
        <i class="bi bi-pin-map-fill pe-2"></i>
        <b>Location:</b> <a href="https://www.voidstudios.net/">Void Studios</a>, 1790 S Bannock St, Denver, CO 80223
        (<a href="https://maps.app.goo.gl/Ncn2NiLosD1V7c2u9">map</a>)
      </li>
      <li class="my-2">
        <i class="bi bi-ticket-perforated pe-2"></i>
        <b>Registration Required:</b> <i>Coming Soon</i>
      </li>
    </ul>

    <div class="alert alert-info my-4 fw-medium" role="alert">
        <b><i class="bi bi-info-circle-fill"></i> More details coming soon.</b>
        Registration, pricing, the schedule and presenters will be posted here.
        Sign up for <a href="{{ site.email_signup_form }}" class="alert-link">our mailing list</a>
        to hear when registration opens, or <a href="{% link contact.md %}" class="alert-link">contact us</a> with any questions.
    </div>

    {% include heading_block.html title="Venue" icon="bi-building-fill" %}
    <p>
        We will be hosted again by <a href="https://www.voidstudios.net/">Void Studios</a>,
        a beautiful 7,500 sq. ft. creative production space in Denver, located at
        <a href="https://maps.app.goo.gl/Ncn2NiLosD1V7c2u9">1790 S Bannock St, Denver, CO 80223</a>.
    </p>
    <div>
      <img src="{{ 'void_studios.jpg' | img_url: 'venues' }}" class="img-fluid img-thumbnail" alt="Void Studios">
    </div>
</article>
