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

<!--

<h1>Booklets</h1>

<p>Conference handbook (including abstracts): <a href="https://studentuef-my.sharepoint.com/:b:/g/personal/jgrohn_uef_fi/IQAlZWb1I6KUQYefFdz3CR1jAUSJyzJuzS2_O63xWPVe0Zo?e=0pIMXS">pdf-file</a><br>
Timetable for Nordan 2026: <a href="https://studentuef-my.sharepoint.com/:b:/g/personal/jgrohn_uef_fi/IQAM_E4alfHeSbXKdSAhaLyPAR8j9-74VW7Ot1eZeRIIO9M?e=t6o2vk">pdf-file</a></p>

<h1>Conference Program</h1>

<!--
<button onclick="location.href='#fri-section'" style="
            background-color: #FFDDD3;
            border: none;
            padding: 12px 24px;
            border-radius: 6px;
            font-size: 16px;
            cursor: pointer;
            transition: 0.2s ease;
        "
        onmouseover="this.style.backgroundColor='#d3e6e6'"
        onmouseout="this.style.backgroundColor='#FFDDD3'">
    Jump to Friday
</button> -->
<button onclick="location.href='#sat-section'"
style="
            background-color: #FFDDD3;
            border: none;
            padding: 12px 24px;
            border-radius: 6px;
            font-size: 16px;
            cursor: pointer;
            transition: 0.2s ease;
        "
        onmouseover="this.style.backgroundColor='#d3e6e6'"
        onmouseout="this.style.backgroundColor='#FFDDD3'">
    Jump to Saturday
</button>
<button onclick="location.href='#sun-section'"
style="
            background-color: #FFDDD3;
            border: none;
            padding: 12px 24px;
            border-radius: 6px;
            font-size: 16px;
            cursor: pointer;
            transition: 0.2s ease;
        "
        onmouseover="this.style.backgroundColor='#d3e6e6'"
        onmouseout="this.style.backgroundColor='#FFDDD3'">
    Jump to Sunday
</button>


<!-- ====== Embeddable Conference Program ====== -->
<div class="mathconf-wrap" role="region" aria-label="Conference Program">

 <div style="height:10px;"></div>

 <h2 id="fri-section">Friday, May 22</h2>

  <!--
    <div class="mathconf-meta" aria-label="Event Details">
      <span class="mathconf-pill" aria-label="Venue">Auditorium M101,
      Metria building</span>
    </div>
    -->


  <div class="mathconf-schedule">

    <section class="mathconf-slot mathconf-eating" aria-labelledby="lunch-title">
  <div class="mathconf-time">20:00 –</div>
  <h3 id="coffee-title">Welcome dinner</h3>
  <p>Dinner is served at the Scandic Joensuu Hotel.</p>
  </section>
  </div>
  
 <div style="height:30px;"></div>
  

    <h2 id="sat-section">Saturday, May 23</h2>

  <!--
    <div class="mathconf-meta" aria-label="Event Details">
      <span class="mathconf-pill" aria-label="Venue">Auditorium M101,
      Metria building</span>
    </div>
    -->


  <div class="mathconf-schedule">

    <!-- Opening (highlighted) -->
    <section class="mathconf-slot mathconf-break" aria-labelledby="opening-title">
      <div class="mathconf-time">09:00 – 09:10</div>
      <h3 id="opening-title">Welcome words</h3>
      <!-- <p>Welcome words and practical information.</p> -->
    </section>

    <!-- Talk 1 -->
    <section class="mathconf-slot" aria-labelledby="t1-title">
      <div class="mathconf-time">09:10 – 09:50</div>
      <!--<h3>Talk 1</h3>-->
      <h2 id="t1-title">Br&uuml;ck's conjecture via linear complex DE:s <a href="https://nordan-conference.github.io/program/slides/Ilpo_Beamer.pdf">(pdf-file)</a>
	  </h2>
      <div class="mathconf-speaker">
        <span class="name">Ilpo Laine</span>
        <span class="affil">University of Eastern Finland (Finland)</span>
      </div>
      <div class="mathconf-divider"></div>
      <div class="mathconf-abstract">
	  <p>
        <u>Abstract.</u> Br&uuml;ck's conjecture is as follows:</p>
<p>
<strong>Conjecture. </strong><em>
Let $f$ be a non-constant entire function with hyper-order $\rho_{2}(f) \not\in \mathbb{N}\cup \{\infty\}$. If $f$ and $f'$ share a finite value $\alpha$ CM, resp. a suitable meromorphic function $\alpha$, then there exists $ c \in \mathbb{C}\setminus\{0\}$ such that
$$
\frac{f'-\alpha}{f-\alpha}=c.
$$
</em>
</p>
<p>
The conjecture holds in a number of special situations as described in a survey paper by Lahiri. In this talk, we show a fairly general situation, where this conjecture fails. Joint work with A. El Farissi, R. Dida, M. A. Zemirni.</p>

      </div>
    </section>

    <!-- Coffee Break (highlighted) -->
    <section class="mathconf-slot mathconf-eating" aria-labelledby="coffee-title">
      <div class="mathconf-time">09:50 – 10:20</div>
      <h3 id="coffee-title">Coffee Break</h3>
      <!-- <p>Refreshments served in the back of the lecture room
    M101.</p> -->
    </section>

    <!-- Talk 2 -->
    <section class="mathconf-slot" aria-labelledby="t2-title">
      <div class="mathconf-time">10:20 – 11:00</div>
      <h2 id="t2-title">Hörmander's existence theory for the
Cauchy-Riemann equations
in one complex variable
with applications to classical problems in
complex approximation theory</h2>
      <div class="mathconf-speaker">
        <span class="name">Ragnar Sigurðsson</span>
        <span class="affil">University of Iceland (Iceland)</span>
      </div>
      <div class="mathconf-divider"></div>
      <div class="mathconf-abstract">
        <u>Abstract.</u> Hörmander's existence theory for the solution of the Cauchy-Riemann
equations is a standard tool in several complex variables for
constructing holomorphic functions and differential forms of various 
$L^2$ classes.  The purpose of this talk is 
to show that Hörmander's theory is in particular a strong tool for 
constructing holomorphic functions of one complex variable.  
We do this by proving a version of the Runge theorem where we
estimate degree of approximating polynomials  and  
the order of the poles of the approximating rational 
function in terms of the prescribed error.  
Furthermore, we are able to construct an approximating 
rational function, which satisfies a Newton type interpolation 
conditions at finitely many points.   
      </div>
      </section>

       <!-- Talk 3 -->
    <section class="mathconf-slot" aria-labelledby="t3-title">
      <div class="mathconf-time">11:10 – 11:50</div>
      <h2 id="t3-title">Extremal Polynomials and Complex Continua</h2>
      <div class="mathconf-speaker">
        <span class="name">Jacob Stordal Christiansen</span>
        <span class="affil">Lund University (Sweden)</span>
      </div>
      <div class="mathconf-divider"></div>
      <div class="mathconf-abstract">
        <p><u>Abstract.</u> The \(n\)-th Chebyshev polynomial of a compact set in the complex plane minimizes the supremum norm on that set. While it is a classical result that the \(n\)-th root of this minimum norm converges to the set's logarithmic capacity, finer asymptotic behavior is captured by "Widom factors"&#8212;the ratio of the Chebyshev norm to the \(n\)-th power of the capacity.</p>

<p>
This talk explores the interplay between the geometry of a complex continuum and the behavior of these factors. Moving beyond the well-developed theory of real subsets, we will first establish a natural baseline: which complex sets share the asymptotic behavior of the unit disk, where Widom factors converge to 1?</p>

<p>
We then turn to the extremes. While Widom factors remain uniformly bounded for sets with smooth boundaries, it is a major open problem whether there exists <i>any</i> complex continuum where they become unbounded. We will discuss the ongoing search for such a set, examining theoretical lower bounds and the specific fractal geometries that might finally force indefinite growth.
	</p>
      </div>
      </section>

      <!-- Lunch Break (highlighted) -->
    <section class="mathconf-slot mathconf-eating" aria-labelledby="lunch-title">
      <div class="mathconf-time">11:50 – 14:00</div>
      <h3 id="coffee-title">Lunch Break</h3>
      <p>Lunch is served at the Scandic Joensuu Hotel.</p>
    </section>

         <!-- Talk 4 -->
    <section class="mathconf-slot" aria-labelledby="t4-title">
      <div class="mathconf-time">14:00 – 14:40</div>
      <h2 id="t4-title">Tame families of Stein manifolds <a href="https://nordan-conference.github.io/program/slides/Edda_NordanPresentation.pdf">(pdf-file)</a></h2>
      <div class="mathconf-speaker">
	<span class="name">Álfheiður Edda Sigurðardóttir</span>
	<span class="affil">Chalmers University of Technology (Sweden)<br>
	University of Gothenburg (Sweden)</span>
      </div>
      <div class="mathconf-divider"></div>
      <div class="mathconf-abstract">
        <u>Abstract.</u> We study families of manifolds with a fixed smooth structure but continuously varying complex structures and ask when classical results in complex analysis hold uniformly across the family. We introduce a notion of tameness and show that tameness characterizes when the Oka–Weil approximation theorem behaves continuously with the parameter, as well as global solutions to the Cauchy-Riemann problem. This is joint work with Franc Forstnerič.
      </div>
      </section>

    <section class="mathconf-slot mathconf-break" aria-labelledby="lunch-title">
      <div class="mathconf-time">15:00 – 20:00</div>
      <h3 id="coffee-title">Excursion to Koli National Park</h3>
      <p style="line-height: 130%;">Bus transportation from the Metria building to Koli National Park takes approximately one hour. The return trip will bring participants directly to the Scandic Joensuu Hotel.</p>
      </section>

         <!-- Excursion (highlighted) -->
    <section class="mathconf-slot mathconf-eating" aria-labelledby="lunch-title">
      <div class="mathconf-time">20:00 - </div>
      <h3 id="coffee-title">Dinner</h3>
      <p>Dinner is served at the Scandic Joensuu Hotel.</p>
      </section>
</div>

 <div style="height:30px;"></div>

        <h2 id="sun-section">Sunday, May 24</h2>

<!--
    <div class="mathconf-meta" aria-label="Event Details">
      <span class="mathconf-pill" aria-label="Venue">Auditorium M101,
      Metria building</span>
    </div>
    -->


  <div class="mathconf-schedule">

    <!-- Opening (highlighted) -->
    <section class="mathconf-slot mathconf-break" aria-labelledby="opening-title">
      <div class="mathconf-time">09:00 – 09:10</div>
      <h3 id="opening-title">Practical info</h3>
      <!-- <p>Welcome words and practical information.</p> -->
    </section>

    <!-- Talk 5 -->
    <section class="mathconf-slot" aria-labelledby="t5-title">
      <div class="mathconf-time">09:10 – 09:50</div>
      <!--<h3>Talk 5</h3>-->
      <h2 id="t1-title">On a random Dirichlet series and integral means spectra</h2>
      <div class="mathconf-speaker">
        <span class="name">Eero Saksman</span>
        <span class="affil">University of Helsinki (Finland)</span>
      </div>
      <div class="mathconf-divider"></div>
      <div class="mathconf-abstract">
        <u>Abstract.</u> We consider a random Dirichlet series that has some interesting properties with regards to integral means spectrum problems in univalent mapping. The talk is based on collaboration with Bertrand Duplantier (Universite Paris-Saclay, CEA, CRNS) and Veronique Gayrard (Aix Marseille Univ.).
      </div>
    </section>

    <!-- Coffee Break (highlighted) -->
    <section class="mathconf-slot mathconf-eating" aria-labelledby="coffee-title">
      <div class="mathconf-time">09:50 – 10:20</div>
      <h3 id="coffee-title">Coffee Break</h3>
      <!-- <p>Refreshments served in the back of the lecture room
    M101.</p> -->
    </section>

    <!-- Talk 6 -->
    <section class="mathconf-slot" aria-labelledby="t6-title">
      <div class="mathconf-time">10:20 – 11:00</div>
      <h2 id="t6-title">Analytic representation of Buchsbaum-Rim multiplicities</h2>
      <div class="mathconf-speaker">
        <span class="name">Elizabeth Wulcan</span>
        <span class="affil">Chalmers University of Technology (Sweden)</span>
      </div>
      <div class="mathconf-divider"></div>
      <div class="mathconf-abstract">
	  <p>
        <u>Abstract.</u> Given an ideal \(\mathcal J_x\subset \mathcal O_x\)
generated by a tuple \(f\) of holomorphic
functions at \(x\in \mathbb{C}^n\) with common zero set \(\{x\}\), 
the classical King's formula asserts that the Lelong number at \(x\) of the Monge-Ampère product \((dd^c \log
|f|^2)^n\) is the Hilbert-Samuel multiplicity of \(\mathcal J_x\). 
</p>

<p>
I will discuss a joint work in progress with Mats Andersson, Richard
Lärkäng, and Rahim Nkunzimana where we generalize this result to
modules. Given a submodule \(\mathcal K_x\subset \mathcal O_x^s\) such that \(\mathcal
O_x^s/\mathcal K_x\) has support at \(x\), we prove that
the so-called Buchsbaum-Rim multiplicity of \(\mathcal K_x\) can be represented as the
Lelong number of a current constructed in terms of Monge-Ampère
products of generators of \(\mathcal K_x\). 
	</p>
      </div>
      </section>

       <!-- Talk 7 -->
    <section class="mathconf-slot" aria-labelledby="t7-title">
      <div class="mathconf-time">11:10 – 11:50</div>
      <h2 id="t7-title">Complete monotonicity and the Gamma function</h2>
      <div class="mathconf-speaker">
        <span class="name">Henrik Laurberg Pedersen</span>
        <span class="affil">University of Copenhagen (Denmark)</span>
      </div>
      <div class="mathconf-divider"></div>
      <div class="mathconf-abstract">
        <p><u>Abstract.</u> Euler's gamma function appears naturally in many areas of mathematics and monotonicity properties of functions related to the gamma function have attracted the attention of several authors.</p>

<p>In this talk some examples (e.g. for ratios of gamma functions) will be presented in the framework of the completely monotonic functions.</p>
      </div>
      </section>

      <!-- Lunch Break (highlighted) -->
    <section class="mathconf-slot mathconf-eating" aria-labelledby="lunch-title">
      <div class="mathconf-time">11:50 – 14:00</div>
      <h3 id="coffee-title">Lunch Break</h3>
      <p>Lunch is served at the Scandic Joensuu Hotel.</p>
    </section>

         <!-- Talk 8 -->
    <section class="mathconf-slot" aria-labelledby="t8-title">
      <div class="mathconf-time">14:00 – 14:40</div>
      <h2 id="t8-title">Images and preimages of polynomial selfmaps</h2>
      <div class="mathconf-speaker">
	<span class="name">Tuyen Trung Truong</span>
	<span class="affil">University of Oslo (Norway)</span>
      </div>
      <div class="mathconf-divider"></div>
      <div class="mathconf-abstract">
	  <p>
        <u>Abstract.</u> Properties of images and preimages of a polynomial selfmap $P:K^n\rightarrow K^n$, here $K$ is $\mathbb{R}$ or $\mathbb{C}$, are useful for many questions in analysis and algebra. In this talk I will present 2 main results: </p>
<p>
- Result 1: For any algebraic subvariety $Z\subset \mathbb{C}^N$ of codimension at least $2$, there is a subvariety $W\subset \mathbb{C}^N$ birational to $Z$ and a surjective  algebraic map $F:\mathbb{C}^N\rightarrow \mathbb{C}^N\backslash W$. This makes Chevalley's theorem more explicit. This is joint work with Viktor Balch Barth.
</p>
<p>
- Result 2: There are linear algebra criteria to check if a polynomial map $P$ is proper/non-proper.  
</p>
      </div>
      </section>

  </div>



  </div>

-->



    .participant-list {
        max-width: 800px;
        padding: 0;
        list-style: none;
        background: #f9f9f9;
        border-radius: 10px;
        overflow: hidden;
        box-shadow: 0 2px 6px rgba(0,0,0,0.08);
    }    
   

  .participant {
        display: grid;
        grid-template-columns: 2fr 3fr; /* two columns */
        gap: 10px;
        padding: 12px 18px;
        border-bottom: 1px solid #ececec;
        transition: background 0.2s ease;
    }
   
     

    .participant:last-child {
        border-bottom: none;
    }

    .participant:hover {
        background: #f0f6ff;
    }

    .name {
        font-weight: 600;
    }

    .affiliations {
        margin: 0;
        padding: 0;              /* remove indent */
        list-style: none;        /* remove bullets */
        color: #555;
    }

    .affiliations li {
        font-size: 0.9em;
        margin-bottom: 2px;
    }

</style>


The list of registered participants for Nordan 2026 (updated on Mar 31, 2026):

<ul class="participant-list">

<li class="participant">
  <span class="name">Alexandru Aleman</span>
  <ul class="affiliations">
    <li>Lund University (Sweden)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Anand Chavan</span>
  <ul class="affiliations">
    <li>Jagiellonian University (Poland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Jacob Stordal Christiansen</span>
  <ul class="affiliations">
    <li>Lund University (Sweden)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Rafał Czyż</span>
  <ul class="affiliations">
    <li>Jagiellonian University (Poland)</li>
  </ul>
  </li>
  
  <li class="participant">
  <span class="name">Setareh Eskandari</span>
  <ul class="affiliations">
    <li>Umeå University (Sweden)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">João Fontinha</span>
  <ul class="affiliations">
    <li>University of Lisbon (Portugal)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Janne Gröhn</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Eggert Karl Hafsteinsson</span>
  <ul class="affiliations">
    <li>Menntaskólinn í Reykjavík (Iceland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Juho Halonen</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Suprokash Hazra</span>
  <ul class="affiliations">
    <li>Mid Sweden University (Sweden)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Janne Heittokangas</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Björn Ivarsson</span>
  <ul class="affiliations">
    <li>Aalto University (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Risto Korhonen</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Marta Kosek</span>
  <ul class="affiliations">
    <li>Jagiellonian University (Poland)</li>
  </ul>
  </li>


  <li class="participant">
  <span class="name">Mika Koskenoja</span>
  <ul class="affiliations">
    <li>University of Helsinki (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Maarit Kärnä</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>


  <li class="participant">
  <span class="name">Michał Kudra</span>
  <ul class="affiliations">
    <li>Jagiellonian University (Poland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Ilpo Laine</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Aleksandra Le</span>
  <ul class="affiliations">
    <li>Lund University (Sweden)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Nan Li</span>
  <ul class="affiliations">
    <li>Qilu Normal University (China)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Andreas Lind</span>
  <ul class="affiliations">
    <li>Mid Sweden University (Sweden)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Wenlong Liu</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>


 <li class="participant">
  <span class="name">Annemarie Luger</span>
  <ul class="affiliations">
    <li>Stockholm University (Sweden)</li>
  </ul>
  </li>
  

<li class="participant">
  <span class="name">Benedikt Magnússon</span>
  <ul class="affiliations">
    <li>Science Institute, University of Iceland (Iceland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Mikko Malinen</span>
  <ul class="affiliations">
    <li>Malinen Research (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Benjamin Marim de Moura</span>
  <ul class="affiliations">
    <li>Mid Sweden University (Sweden)</li>
  </ul>
  </li>
  
  <li class="participant">
  <span class="name">Mitja Nedic</span>
  <ul class="affiliations">
    <li>Jönköping University (Sweden)</li>
  </ul>
  </li>

   <li class="participant">
  <span class="name">Wills Nguyen</span>
  <ul class="affiliations">
    <li>Institute of Mathematics, Physics and Mechanics (Slovenia)</li>
   <li>University of Ljubljana (Slovenia)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Henrik Laurberg Pedersen</span>
  <ul class="affiliations">
    <li>University of Copenhagen (Denmark)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Atte Pennanen</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Antti Perälä</span>
  <ul class="affiliations">
    <li>Umeå University (Sweden)</li>
  </ul>
  </li>

<li class="participant">
  <span class="name">Alexander Rashkovskii</span>
  <ul class="affiliations">
    <li>University of Stavanger (Norway)</li>
  </ul>
  </li>
  
  <li class="participant">
  <span class="name">Tyson Ritter</span>
  <ul class="affiliations">
    <li>University of Stavanger (Norway)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Jouni Rättyä</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>

<li class="participant">
  <span class="name">Eero Saksman</span>
  <ul class="affiliations">
    <li>University of Helsinki (Finland)</li>
  </ul>
  </li>


  <li class="participant">
  <span class="name">Håkan Samuelsson Kalm</span>
  <ul class="affiliations">
    <li>Chalmers University of Technology (Sweden)</li>
   <li>University of Gothenburg (Sweden)</li>
  </ul>
  </li>

<li class="participant">
  <span class="name">Álfheiður Edda Sigurðardóttir</span>
  <ul class="affiliations">
   <li>Chalmers University of Technology (Sweden)</li>
   <li>University of Gothenburg (Sweden)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Ragnar Sigurðsson</span>
  <ul class="affiliations">
   <li>University of Iceland (Iceland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Bergur Snorrason</span>
  <ul class="affiliations">
   <li>Landsbankinn (Iceland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Przemysław Sprus</span>
  <ul class="affiliations">
    <li>Jagiellonian University (Poland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Margaret Stawiska-Friedland</span>
  <ul class="affiliations">
    <li>AMS/Mathematical Reviews (USA)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Johannes Testorf</span>
  <ul class="affiliations">
    <li>Norwegian University of Science and Technology (Norway)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Tuyen Trung Truong</span>
  <ul class="affiliations">
    <li>University of Oslo (Norway)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Beno Učakar</span>
  <ul class="affiliations">
    <li>University of Ljubljana (Slovenia)</li>
    <li>University of Barcelona (Spain)</li>
    <li>Institute of Mathematics, Physics and Mechanics (Slovenia)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Jani Virtanen</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Siyu Wang</span>
  <ul class="affiliations">
    <li>Fudan University (China)</li>
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Frank Wikström</span>
  <ul class="affiliations">
    <li>Lund University (Sweden)</li>
  </ul>
  </li>

  <!--
  <li class="participant">
  <span class="name">Fanglei Wu</span>
  <ul class="affiliations">
    <li>University of Eastern Finland (Finland)</li>
  </ul>
  </li>
  -->

  <li class="participant">
  <span class="name">Elizabeth Wulcan</span>
  <ul class="affiliations">
    <li>Chalmers University of Technology (Sweden)</li>
  </ul>
  </li>

<li class="participant">
  <span class="name">Fani Xerakia</span>
  <ul class="affiliations">
    <li>University of Vienna (Austria)</li>
  </ul>
  </li>

  <li class="participant">
  <span class="name">Mingchen Xia</span>
  <ul class="affiliations">
    <li>University of Science and Technology of China (China)</li>
  </ul>
  </li>

</ul>

