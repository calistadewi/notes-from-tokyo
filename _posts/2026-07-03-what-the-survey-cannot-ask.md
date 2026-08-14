---
title: "What the Survey Cannot Ask"
date: 2026-07-03
number: 5
location: Tokyo
summary: "Indonesia and the ILO define informality differently. The gap between the two definitions turned out to carry the whole argument."
---

Reading the ICLS resolutions was not my idea. Dr. Ngawang Dendup and Dr. Raja Rajendra pointed me there in my second week, and I expected it to be background reading. I was wrong. I spent close to two weeks on what I had treated as a footnote, and it became the center of the brief.

<figure>
  <img src="{{ site.baseurl }}/assets/img/reading-icls.jpg" alt="Two weeks with the ICLS resolutions.">
  <figcaption>Two weeks with the ICLS resolutions.</figcaption>
</figure>

The ILO framework, codified by the 15th and 17th International Conferences of Labour Statisticians, separates two concepts. The informal sector is enterprise-based: unregistered or unincorporated enterprises below a size threshold. Informal employment is job-based: work without social protection, paid leave, or a written contract, regardless of whether the enterprise is formal.

<figure>
  <img src="{{ site.baseurl }}/assets/img/adbi-library.jpg" alt="The ADBI library.">
  <figcaption>The ADBI library.</figcaption>
</figure>

The second concept captures workers the first misses. Under the 17th ICLS resolution, contributing family workers count as informally employed by default unless they have explicit social security coverage through the enterprise. A woman working in her husband's food stall without a separate wage is therefore recognized as an informal worker.

Indonesia does it differently. BPS classifies workers by employment status in Sakernas, the national labor force survey, using seven categories, five of which count as informal: the self-employed without assistance, the self-employed with temporary or unpaid workers, casual workers in and outside agriculture, and unpaid family workers.

BPS is not being careless here. The limitation sits upstream of the classification: the variables needed to apply the ILO definition, meaning social security coverage, contract status, and enterprise registration, are either missing from the Sakernas questionnaire or collected inconsistently. BPS classifies by employment status because that is what the survey reliably captures.

<figure>
  <img src="{{ site.baseurl }}/assets/img/library-lounge.jpg" alt="Where I read most of the institutional history.">
  <figcaption>Where I read most of the institutional history.</figcaption>
</figure>

It still has a consequence. Applying the 17th ICLS standards to Sakernas microdata, as closely as the available variables allow, puts the informal share at around 76% in the post-pandemic period. The reconstruction itself was straightforward to run in R, which API 209 and API 210 had made second nature by then. The hard part was deciding which proxy variables were defensible.

<figure>
  <img src="{{ site.baseurl }}/assets/img/desk-charts.jpg" alt="Working through the Sakernas variables.">
  <figcaption>Working through the Sakernas variables.</figcaption>
</figure>

The survey and the enrollment system make the same assumption about what a worker looks like.

BPJS Ketenagakerjaan needs an individual with identifiable, independent earnings before it can enroll anyone. So does the survey's implicit picture of a worker. Both look for the same thing, and both miss the same people. The measurement gap and the coverage gap are one problem appearing twice.

I started calling this a hierarchy of visibility. At the top, formal wage workers, enrolled automatically by an employer. Below them, the visible informal: ojek drivers, market vendors, and e-commerce sellers, who earn identifiable income and are the target of current expansion policy. At the bottom, a group I did not yet have a name for.

<figure>
  <img src="{{ site.baseurl }}/assets/img/library-sofa.jpg" alt="A quieter corner of the library.">
  <figcaption>A quieter corner of the library.</figcaption>
</figure>
