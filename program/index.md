---
layout: default
---



<style>
  .mathconf-wrap {
    --ink: #111;
    --muted: #555;
    --bg: #fff;
    --card: #fff;
    --border: #ddd;
    --break-bg: #f2f2f2; /* light gray for breaks */
    --eating-bg: #E3F1F1; /* light blue for eating */

    max-width: 800px;
    margin: 0;
    padding: 0px;
<!--
    font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji"; -->
    color: var(--ink);
    background: transparent;
    line-height: 1;
  }

  .mathconf-wrap header {
    text-align: center;
    padding: 24px 16px 8px;
  }
  .mathconf-wrap header h1 {
    margin: 0 0 6px;
    font-size: clamp(1.6rem, 2.6vw, 2.2rem);
    font-weight: 700;
  }
  .mathconf-wrap header p {
    margin: 4px 0;
    color: var(--muted);
  }

  .mathconf-meta {
    display: inline-flex;
    gap: 10px;
    flex-wrap: wrap;
    justify-content: center;
    margin-top: 8px;
    color: var(--muted);
  }
  .mathconf-pill {
    border: 1px solid var(--border);
    padding: 4px 10px;
    border-radius: 999px;
    background: #fff;
  }

  .mathconf-schedule {
    margin-top: 22px;
    display: grid;
    gap: 14px;
  }

  .mathconf-slot {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 8px;
  }

  /* Break highlighting */
  .mathconf-break {
    background: var(--break-bg);
}

 /* Eating highlighting */
  .mathconf-eating {
    background: var(--eating-bg);
  }

  .mathconf-time {
    font-weight: 700;
    margin-bottom: 6px;
    font-variant-numeric: tabular-nums;
  }
  .mathconf-slot h2 {
    margin: 6px 0;
    font-size: 1.15rem;
  }
  .mathconf-slot h3 {
    margin: 6px 0 4px;
    font-size: 1rem;
  }

  .mathconf-speaker {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 12px;
    align-items: baseline;
  }
  .mathconf-speaker .name {
    font-weight: 500;
  }
  .mathconf-speaker .affil {
    color: var(--muted);
    font-style: italic;
  }

  .mathconf-divider {
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--border), transparent);
    margin: 12px 0;
  }

  .mathconf-abstract {
    margin-top: 8px;
    padding: 10px 12px;
	padding-left: 20px;
    text-align: justify;
    <!--border-left: 3px solid #000;-->
    background: #fafafa;
    border-radius: 8px;
	line-height: 130%;
	font-weight: 400;
  }

  
</style>

<h1>Posters</h1>

<p>All participants are invited to present their work in the form of posters. Posters will remain accessible for viewing throughout the conference. </p><br>

<h1>Speakers</h1>

The list of confirmed speakers for Nordan 2027:

<ul class="speaker-list">

<li class="speaker">
  <span class="name">Xu Wang</span>
  	<ul class="affiliations">
      <li>Norwegian University of Science and Technology (Norway)</li>
	</ul>
  </li>

<li class="speaker">
  <span class="name">Rolf Andreasson</span>
  	<ul class="affiliations">
      <li>Chalmers University of Technology (Sweden)</li>
	</ul>
  </li>
  
<li class="speaker">
  <span class="name">Ludvig Svensson</span>
  	<ul class="affiliations">
      <li>Chalmers University of Technology (Sweden)</li>
	</ul>
  </li>
  
  <li class="speaker">
  <span class="name">Han Peters</span>
  	<ul class="affiliations">
      <li>University of Amsterdam (Netherlands)</li>
  </ul>
  </li>
  
  <li class="speaker">
  <span class="name">Jakob Hultgren</span>
	<ul class="affiliations">
      <li>Umeå University (Sweden)</li>
  </ul>
  </li>
  
  <li class="speaker">
  <span class="name">Frank Kutzschebauch</span>
	<ul class="affiliations">
      <li>University of Bern (Switzerland)</li>
  </ul>
  </li>
  
  <li class="speaker">
  <span class="name">Frank Wikström</span>
	<ul class="affiliations">
      <li>Lund University (Sweden)</li>
  </ul>
  </li>
  
  <li class="speaker">
  <span class="name">Chinh H. Lu</span>
	<ul class="affiliations">
      <li>Institut Universitaire de France & Univ Angers (France)</li>
  </ul>
  </li>
  
  <li class="speaker">
  <span class="name">Risto Korhonen</span>
	<ul class="affiliations">
      <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>
  
  <li class="speaker">
  <span class="name">Oleksandr Rashkovskiy</span>
	<ul class="affiliations">
      <li>University of Stavanger (Norway)</li>
    </ul>
  </li>
  
</ul>
