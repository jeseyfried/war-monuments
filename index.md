---
title: WWI Monuments
author: Jonathan Seyfried
layout: scrollstory
date: 2026-09-19
thumbnail: images/port-sunlight-memorial.png
summary: WWI monuments perform gender
header-image: images/www-site-header.png
header-title: WWI Monuments Perform Gender
header-eyebrow: 
header-divider: ✦ ✦ ✦
header-subtitle: AI Generated Composite Models Compared to Gender Nonconforming Outliers
header-caption: WWI memorial at Port Sunlight. Photo by Rodhullandemu on <a href="https://commons.wikimedia.org/wiki/File:Port_Sunlight_War_Memorial_2020.jpg">Wikimedia Commons</a>
header-position: 0px
toc-section: piano
autoscroll: true

geo: 
placename: 
tags:
  - overall
---

{% include nav/scrollspy-toc.html %}

# This website is my notepad  

This website was created by [Jonathan Seyfried](https://jonathanseyfried.net/), PhD Candidate in History at the University of New Mexico. I'm researching how 3D object creation, using generative AI, might bring new insights to the question of gender performance in the WWI monuments built in Germany and England in the years after World War I.

## Parsing Generative AI Output

I research methods for developing guidelines for using emerging technologies. As of November 2026, generative AI provides so much information in response to queries that making effective use of information deluge has become a significant challenge. Scholars who build websites typically present them as refined products, but the website format can easily function as a notepad. This website demonstrates the utility of building a private website to assist in the research process. Instead of leaving the generative AI output in an online application or downloading it as a PDF, I downloaded the response in Markdown for instant tranferability to a website. [Xanthan](https://xanthan-web.github.io/) provides an easy and free platform to host the website. 

This page contains my own writing and the other pages on the site hold the output from generative AI.

## Imagining 3D as the New 2D

In the 1930s, the use of 35mm slide carousels became widely adopted by university faculty in their teaching. After almost a century of incorporating images into lectures, we now have the opportunity to introduce 3D objects. With the decrease in price of 3D printers to the range of $200-$400, 3D printed objects are now easy to produce for teaching and research. Perhaps within the next decade, instructors will regularly bring a totebag full of 3D printed objects to each class meeting. 

## Model from a 3D-Scanned Memorial

One way to generate a 3D model of a war memorial is to use a handheld scanner to create a 3D-printable file. The below model comes from the 3D scan of a memorial in Middelheim, Belgium. The scan missed much of the detail. 

{% assign images =
"/images/middelheim-scan.png,
images/middelheim-color.jpg" | split: ','
%}

{% assign captions =
"The result of a 3D scan|
A photo of the memorial|
" | split: '|'
%}

{% include images/carousel.html
  id="carousel-composites"
  width="80%"
  class="center"
  images=images
  captions=captions
%}


## Critical Fabrication

This website demonstrates how generative AI can bring new insights into the study of gender in WWI monuments. This semester, Dr. Melissa Bokovoy is teaching a History graduate seminar titled *Gender, War, and Memory.* The seminar explores the connections between memory studies, gender studies, and history. George Mosse, Daniel Sherman, and Jay Winter have analyzed the historical circumstances that led to the building of the many commemorative structures in the 1920s.[^msw] Gender norms played a major role in the design of the monuments, which overwhelmingly incorporated traditional symbols of masculinity.

[^msw]:George L. Mosse, *Fallen Soldiers: Reshaping the Memory of the World Wars* (Oxford University Press, 1990);Daniel J. Sherman, “Monuments, Mourning and Masculinity in France after World War I,” *Gender & History* 8, no. 1 (1996): 82–107; Jay Winter, *Sites of Memory, Sites of Mourning: The Great War in European Cultural History* (Cambridge University Press, 1995).

I used generative AI, specifically Claude, to analyze images of these monuments and produce a composite image of WWI memorials in Germany and England. The prompts I gave to Claude Fable 5.1 appear at the top of the [Germany](/war-monuments/german) and [England](war-monuments/english) sections of this website. For each of these two countries, I asked Claude to provide a composite 3D model of the gendered aspects of the thousands of WWI memorials. Exactly how many images Claude consulted to form the composite image is not verifiable due to restrictions Anthropic places on visibility of the model's operation (known as the 'black box' problem). However, I required justification from Claude, based on actual monuments, for the choices it made for each element/motif for both the [German composite model](https://jeseyfried.github.io/war-monuments/german#recurring-motifs-in-1920s-german-memorials) and the [English composite model](https://jeseyfried.github.io/war-monuments/english#feature-by-feature).

{% assign images =
"/images/england-sentinel_memorial_preview.png,
images/kriegerdenkmal_1920s_views.png" | split: ','
%}

{% assign captions =
"Image of 3D model generated by Claude.ai as a composite of English WWI memorials|
Image of 3D model generated by Claude.ai as a composite of German WWI memorials|
" | split: '|'
%}


{% include images/carousel.html
  id="carousel-composites"
  width="80%"
  class="center"
  images=images
  captions=captions
%}

## Gender Nonconforming Outliers of WWI Monuments

In the aftermath of WWI, people in England and Germany built thousands of WWI memorials, commemorating the soldiers who died from towns across each country. Out of a desire to demonstrate honor and respect for the fallen, those who designed the memorials wanted to conform to national trends. Jonathan Trigg has examined the mechanisms by which conformity and uniformity pervaded the design of the monuments in English memorials, especially in the information  distributed by the government's Bureau of Reference and the Victoria & Albert Museum.[^trigg] In this way, the statues and memorials display a high level of uniformity, reflecting a great deal of tradition and asceticism. The memorials represented war, as an activity coded as quintessentially masculine, through idealized bodies of male soldiers, symbols of Christianity, and pastoral ornamentation. But there were exceptions.

[^trigg]:Jonathan Trigg, “Memory and Memorial: A Study of Official and Military Commemoration of the Dead, and Family and Community Memory in Essex and East London,” *Journal of Conflict Archaeology* 3, no. 1 (2007): 295–315, at 297.

{% include scrollybox/bg.html
  height="90vh"
  image-path="/images/four-printed-models.png"
  above-box-space="40vh"
  below-box-space="40vh"
  box-content="
  By comparing them to a composite model, the radical characteristics of gender nonconforming WWI monuments become more visible and comprehensible. Generative AI played a role in this process too, as a webapp titled Meshy.ai transformed photos of the monuments into 3D printable files.
  "
%}



### Port Sunlight WWI Memorial

This monument, located in Liverpool, features many sculpted figures on its central column and in scenes around its periphery. Women rarely appear on WWI memorials, and when they do, their bodies pose in supplication or reverence to the efforts of the men. 

{% include images/juxtapose.html
  image1="/images/portsunlight-2.png"
  image2="/images/port-sunlight-meshy-2.png"
  caption="Meshy generated a 3D-printable model from this single photo."
%}

### Bar-le-Duc WWI Memorial

{% include images/figure-wrap.html
  image-path="/images/bar-le-duc-actual.png"
  caption="[Google Street View](https://maps.app.goo.gl/s7fd4PFN7XphYCB36) photo of the WWI memorial in Bar-le-Duc. Photo by Dominique Salé."
  alt-text="Google Street View photo of the WWI memorial in Bar-le-Duc."
  image-position="right"
  image-width="45%"
  text="Although French monuments lie outside the scope of this research project, the work done by Daniel Sherman on gender in WWI memorials made this statue in Bar-le-Duc an important contexual piece to include."
%}

This statue, which features an idealized female figure at its apex, raised the ire of many of the prominent townspeople. They objected to the placement of a female form in a dominant position over the male soldiers.[^ds]

[^ds]:Daniel J. Sherman, “Monuments, Mourning and Masculinity in France after World War I,” *Gender & History* 8, no. 1 (1996): 82–107, at 95-97.


### Péronne Memorial

This memorial shows a woman in anger, with a clenched fist. WWI memorials hardly ever showed anger or any extreme emotion. Unfortunately, the 3D model generated by Meshy failed to preserve the clenched fist or the angry expression of the figure.

{% include images/juxtapose.html
  image1="/images/peronne-photo.png"
  image2="/images/peronne-meshy.png"
  caption="Meshy generated a 3D-printable model from this single photo."
%}


The woman in this memorial contrasts with the usual supplication or solemnity seen in the other rare depictions of female figures. This particular memorial has been noted as exceptional in the scholarship on WWI commemoration.[^peronne]

[^peronne]:Daniel J. Sherman, “Monuments, Mourning and Masculinity in France after World War I,” *Gender & History* 8, no. 1 (1996): 82–107, at 101; Jay Winter, *Sites of Memory, Sites of Mourning: The Great War in European Cultural History* (Cambridge University Press, 1995), 94.


### Käthe Kollwitz

[Käthe Kollwitz](https://www.kaethe-kollwitz.berlin/en/kaethe-kollwitz/biography/), already a prominent artist in Germany at the time of WWI, lost her son, Peter, in the early months of the war. At first, Kollwitz framed the loss of her son as a sacrifice for a noble cause, but as the years went on after WWI her interpretation of the loss changed. Kollwitz's diary entries show that as she became disillusioned with the war's purpose she realized that 'in order to mourn this real death, she had to accept the loss of the cultural icons of the war.'[^rs] 

[^rs]:Regina Schulte, “Käthe Kollwitz’s Sacrifice,” *History Workshop Journal* 41 (1996): 193–221, at 216.
 

{% include images/jumbotron.html
  image-path="/images/kollwitz-actual-2.png"
  height="50vh"
  box-align="left"
  title=""
  text="In the long process during the 1920s of envisioning her own memorial sculpture for WWI, Kollwitz eventually decided to refuse the traditional representation of the soldier's body. Instead, in the work she finished in 1932, she sculpted two figures, representing herself and her husband. Peter's body was absent."
  background-position="center right"
%}


In its refusal to represent the male body of the soldier, Kollwitz's sculpture defies the traditional gendered representation of WWI memorials. The composite images generated by Claude present a stark contrast, in both form and content, to *Grieving Parents*. The curves and wrinkles in *Grieving Parents* oppose the strict geometry seen in the composite models. 

{% assign images =
"/images/kollwitz-actual-2.png,
/images/kollwitz-mother-meshy-prompt.png,
images/kollowitz-father-meshy-prompt.png" | split: ','
%}

{% assign captions =
"Photos of the sculpture are easy to find through Google Image Search|
Adobe Express was used to remove the background of the four photos|
Meshy failed to create a base for the father sculpture so one was added during print preparation|
" | split: '|'
%}

{% include images/carousel.html
  id="carousel-kollwitz"
  width="80%"
  class="center"
  images=images
  captions=captions
%}
