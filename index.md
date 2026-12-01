---
title: Xmas lecture
---

# **Prof. David LEITNER** <br> **Predicting energy flow in proteins in terms of structural and dynamic features**

<!--{% include figure.html img="eye-catch-sample.png" alt="intro image here" caption="Symposium '27" width="75%" %}-->
{% include figure.html img="eye-catch-sample.png" alt="intro image here" caption="X'mas lecture '26" width="60%" %}

### **DATE: Monday, December 21, 2026**

### **TIME: 16:30~**

### **VENUE: Room# 506, Science Hall., Nagoya Univ.**

<!-- A minimal Jekyll theme for creating workshop websites.

*Add your workshop abstract here!* -->

<small> *Energy transport in biomolecules contributes to function in many ways, including mediating chemical reaction dynamics and enzyme catalysis. The flow of vibrational energy in proteins is influenced both by protein structure and structural fluctuations. Computational data for rates of energy transfer across non-covalent contacts and through the main chain of a G protein-coupled receptor (GPCR) and several mutants have been used to train machine learning (ML) models that account for specific structural and dynamic features. Two ML models, one including only structural features and a second including structural and dynamic properties, reveal that conformational fluctuations play a substantial role in energy transfer across non-covalent contacts. Nevertheless, a structural model with appropriately chosen physical features can predict rates of energy transfer about as well as models incorporating both structural and dynamic features due to correlations between structural fluctuations and structure. We see that energy flow in GPCRs and likely other proteins can be predicted quite well using relatively simple ML models trained with structural information.* </small>

<br>
#### **Co-organized by: Institute for Advanced Study, Nagoya University**
{% include figure.html img="591-354-max.png" alt="intro image here" caption="sponser" width="25%" %}

#### **Contact: Takahisa YAMATO**  
email: yamato[at]nagoya-u.jp (Please substitute "@" for "[at]")

<!-- Learn how to create a super quick easy website for a workshop by writing a few markdown files! 
Host it for free on GitHub with gh-pages, and share!
Fun! -->

<!-- *See also:* [workshop-template-b](https://evanwill.github.io/workshop-template-b/), Bootstrap version. -->

<div class="toc" markdown="1">
## Contents:

{% for lesson in site.pages %}
{% if lesson.nav == true %}- [{{ lesson.title }}]({{ lesson.url | relative_url }}){% endif %}
{% endfor %}
</div>

Hosted by [Computational Biophysics Lab (Y-group), Nagoya University](https://www.comp-biophys.com/), {{ site.pub_year }}.
 
> built using [Jekyll](https://jekyllrb.com/) and [GitHub Pages](https://pages.github.com/)
>
> images and content: cc-by-sa <a href="https://github.com/{{ site.github_username }}">{{ site.author }}</a> {{ site.pub_year}} (get [source code]({{ site.repo }})).
> Last build date: {{ site.time | date: "%Y-%m-%d" }}.
>
> <a href="http://creativecommons.org/licenses/by-sa/4.0/" rel="license"><img style="border-width: 0;" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" alt="Creative Commons License" /></a>
