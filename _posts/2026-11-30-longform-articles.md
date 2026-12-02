---
title: Digital garden of longform articles
tags: [recommendations, reading, article, blogs]
style: fill
color: secondary
description: A collection of articles I have really enjoyed, those that I want to keep going back to.
---

Divyansh introduced me to the idea of [digital gardens](https://www.technologyreview.com/2020/09/03/1007716/digital-gardens-let-you-cultivate-your-own-little-bit-of-the-internet/) -- a digital garden is your corner of the internet, a place for you to explore and write about what interests you, just because it interests you ([here](https://amandapinsker.com/reading), [here](https://notes.andymatuschak.org/About_these_notes) and [here](https://highlights.melanie-richards.com/) are some really creative digital gardens!). I fell in love with the idea immediately. While other bloggers have done wonderful things with this idea, I just wanted to create a digital garden of all the longform articles I've enjoyed and loved. I truly enjoy reading good writing, especially when the author is narrating a story. And when I read a great article on the web, I tend to bookmark it, send it to myself on email or share it with my friends. But ultimately, they end up being scattered across platforms. So, this blog is a collection of all the longform articles I've loved, those that I want to keep going back to. Let me know which one you liked best!

### Top 5 Recommendations

1. [_What is a Feminist Choice?_](https://herenowstudies.com/archive?slug=45&freePost=true) by Rega Jha on her blog, _here/now studies_. Wrestling with choice feminism and how to live when you fall short of your own principles. 
2. [_Looking for Alice_](https://www.henrikkarlsson.xyz/p/looking-for-alice) by Henrik Karlsson on his blog, _Escaping Flatand_. An incredibly personal article on how he found his partner, Joanna.
3. [_Roots of welfarist vs abolitionist animal rights_](https://sandcastlesblog.substack.com/p/roots-of-welfarist-abolitionist-animal-rights) by Aidan Kankyoku. A fascinating analysis of approaches in animal rights movement, which made me think about all other movements.  
4. [_The Origin of Research University_](https://asteriskmag.substack.com/p/the-origin-of-the-research-university) by Clara Collier - a truly fascinating, informative history of the current model of research universities.
5. [_Dating like a Savarna_](https://www.theswaddle.com/dating-like-a-savarna) by Ravikant Kisana. An incisive article on how caste moulds the dating landscape in India.

<div style="height: 1.5em;"></div>
-----------------
<div style="height: 1.5em;"></div>

### Explore the articles 

Hover over the nodes to find the articles that pique your interest and click on them to go to the site.

<div id="graph" style="width:100%; height:500px; border:1px solid #eee; border-radius:8px; overflow:hidden;"></div>

<script src="https://cdn.jsdelivr.net/npm/d3@7/dist/d3.min.js"></script>
<script>
  const container = document.getElementById("graph");
  const width = container.clientWidth;
  const height = container.clientHeight;

  fetch("{{ site.baseurl }}/files/articles.json")
    .then(r => r.json())
    .then(articles => {
      // Collect unique tags and assign each one a colour
      const tags = [...new Set(articles.flatMap(a => a.tags))];
      const color = d3.scaleOrdinal(d3.schemeTableau10).domain(tags);

      // One node per tag, one node per article
      const nodes = [
        ...tags.map(t => ({ id: "tag:" + t, type: "tag", label: t })),
        ...articles.map((a, i) => ({ id: "article:" + i, type: "article", label: a.title, url: a.url }))
      ];

      // One link from each article to each of its tags
      const links = articles.flatMap((a, i) =>
        a.tags.map(t => ({ source: "article:" + i, target: "tag:" + t }))
      );

      // Count how many articles link to each tag
      const linkCount = {};
      links.forEach(l => {
        linkCount[l.target] = (linkCount[l.target] || 0) + 1;
      });

      // Scale tag radius between 8 and 24 based on the largest count
      const maxCount = Math.max(1, ...Object.values(linkCount));
      const tagRadius = d3.scaleSqrt()
        .domain([1, maxCount])
        .range([7, 16]);

      const svg = d3.select(container).append("svg")
        .attr("width", "100%")
        .attr("height", "100%")
        .attr("viewBox", [0, 0, width, height]);

      const sim = d3.forceSimulation(nodes)
        .force("link", d3.forceLink(links).id(d => d.id).distance(45).strength(0.5))
        .force("charge", d3.forceManyBody().strength(d => d.type === "tag" ? -350 : -30))
        .force("x", d3.forceX(width / 2).strength(0.04))
        .force("y", d3.forceY(height / 2).strength(0.06))
        .force("collide", d3.forceCollide(d =>
          d.type === "tag" ? tagRadius(linkCount[d.id] || 1) + 8 : 8
        ))
        .alphaDecay(0.01);

      const link = svg.append("g")
        .attr("stroke", "#ccc")
        .attr("stroke-opacity", 0.5)
        .selectAll("line")
        .data(links)
        .join("line");

      const node = svg.append("g")
        .selectAll("g")
        .data(nodes)
        .join("g")
        .call(drag(sim))
        .on("mouseover", (event, d) => {
          if (d.type === "article") d3.select(event.currentTarget).select(".label").style("opacity", 1);
        })
        .on("mouseout", (event, d) => {
          if (d.type === "article") d3.select(event.currentTarget).select(".label").style("opacity", 0);
        })
        .on("click", (event, d) => {
          if (d.type === "article") window.open(d.url, "_blank", "noopener");
        });

      node.append("circle")
        .attr("r", d => d.type === "tag" ? tagRadius(linkCount[d.id] || 1) : 5)
        .attr("fill", d => d.type === "tag" ? color(d.label) : "#999")
        .attr("cursor", d => d.type === "article" ? "pointer" : "default");

      node.append("text")
        .attr("class", "label")
        .attr("fill", "currentColor")
        .attr("text-anchor", "middle")
        .attr("dy", d => d.type === "tag" ? -(tagRadius(linkCount[d.id] || 1) + 4) : -9)
        .attr("font-size", d => d.type === "tag" ? 13 : 11)
        .attr("font-weight", d => d.type === "tag" ? "bold" : "normal")
        .style("opacity", d => d.type === "tag" ? 1 : 0)
        .style("pointer-events", "none")
        .text(d => d.label);

      sim.on("tick", () => {
        // Keep nodes inside the visible area
        nodes.forEach(d => {
          d.x = Math.max(50, Math.min(width - 50, d.x));
          d.y = Math.max(30, Math.min(height - 20, d.y));
        });

        link
          .attr("x1", d => d.source.x)
          .attr("y1", d => d.source.y)
          .attr("x2", d => d.target.x)
          .attr("y2", d => d.target.y);

        node.attr("transform", d => `translate(${d.x},${d.y})`);
      });
    });

  // Lets the user drag nodes around, as in Obsidian
  function drag(sim) {
    return d3.drag()
      .on("start", (event, d) => {
        if (!event.active) sim.alphaTarget(0.3).restart();
        d.fx = d.x;
        d.fy = d.y;
      })
      .on("drag", (event, d) => {
        d.fx = event.x;
        d.fy = event.y;
      })
      .on("end", (event, d) => {
        if (!event.active) sim.alphaTarget(0);
        d.fx = null;
        d.fy = null;
      });
  }
</script>

<small> _This visualisation is inspired from Obsidian's interactive graph of notes. The code was created using Claude (Anthropic) in Dec 2026._ </small>

<div style="height: 1.5em;"></div>
-----------------
<div style="height: 1.5em;"></div>

### A list of articles, in order of when I read them - 

Last updated: 30-11-2026

##### 2026

* [_The Serviceberry_](https://emergencemagazine.org/essay/the-serviceberry/) by Robin Wall Kimmerer
  > _“Store my meat? I store my meat in the belly of my brother,” replied the hunter._
  
* [_Meera Nanda, Postcolonial Theory and Hindutva Fascism_](https://theambedkarianchronicle.in/review-and-criticism/meera-nanda-postcolonial-theory-hindutva-fascism) by Arati Kade and Iftikhar Hussain
* [_Michael Levin's profile_](https://nymag.com/intelligencer/article/biologist-michael-levin-minds.html) by Elizabeth Weil 
* [_Roots of welfarist vs abolitionist animal rights_](https://sandcastlesblog.substack.com/p/roots-of-welfarist-abolitionist-animal-rights) by Aidan Kankyoku
* [_Five rules of AI writing_](https://www.aipolicyperspectives.com/p/5-rules-of-ai-writing) by Tom Rachman
  > _"Human writings are an improved version of human beings. By escaping the confines of your skull, by pausing time, by revising what you’d blurt, you craft what you mean to mean."_

* [_What makes art great_](https://nabeelqu.co/what-makes-art-great) by Nabeel S. Qureshi
* [_'You must, in some sense, go mad with literature'_](https://scroll.in/article/1093041/you-must-in-some-sense-go-mad-with-literature-writer-vivek-shanbhag) an interview with Vivek Shanbhag
* [_Who Really Benefits from Welfare Transfers?_](https://www.theindiaforum.in/economy/who-really-benefits-welfare-transfers) by Dwaipayan Bhattacharya
  > _"Where the state compensates for capital’s failure to pay living wages, the real labharthis (beneficieries) of this political economy are not the recipients of freebies at all. They are the alliance of concentrated wealth and political power — a system of crony capitalism in which corporate accumulators and crafty demagogues converge to convert modest welfare into spectacles of benevolence, while quietly guarding a regime of hyper-accumulation amid deepening inequality."_

* [_We are all very anxious_](https://www.weareplanc.org/2014/04/we-are-all-very-anxious/) by We Are PlanC
* [_Indian Liberals Must Die_](https://www.nplusonemag.com/online-only/online-only/indian-liberals-must-die/) by Raghu Karnad
* [_There is always more we can do_](https://progressive.international/wire/2026-03-18-there-is-always-more-we-can-do-/en/) by Sally Rooney
* [_What is a Feminist Choice?_](https://herenowstudies.com/archive?slug=45&freePost=true) by Rega Jha
  > _"You should stay in that unease for a while—in that gorgeous, lush tension between yearning and knowing better; yearning despite knowing better. You should argue against your desires, interrogate them, hold them against the light, see what they have to say about their own origins. And should you give in, you should do so with honesty, with self-possession, with clarity of thought, with clarity of language. You are, there’s no question, strong enough to bear your own contradictions. You are, after all, a feminist woman."_

<!--
* [_Why don't Indians read for pleasure_](https://www.theculturecafe.in/p/why-dont-indians-read-for-pleasure) by Anurag Minus Verma 
  > _"Indians do read for pleasure, but they also read anxiously, strategically, and sometimes secretly. They read in languages that rarely enter metropolitan surveys. They read on cheap paper and cracked phone screens, often because income does not allow even the small pleasure of changing a new tempered glass."_
-->

* [_I keep making the mistake of going on hikes_](https://quirinebrouwer.substack.com/p/i-keep-making-the-mistake-of-going) by Quirine Brouwer
* [_My mind is open but my heart is closed_](https://vikramshah.substack.com/p/my-mind-is-open-but-my-heart-is-closed) by Vikram Shah
* [_The River Kills when Angry_](https://heat-death.ghost.io/the-river-kills-when-angry/) by Saul Elbien
  > _"There is a common belief in the river valleys of Peru that when the river is high and rain-swollen, it is angry. And it will not rest until it takes someone."_

##### 2025

* [_The Origin of Research University_](https://asteriskmag.substack.com/p/the-origin-of-the-research-university) by Clara Collier
  > _"Through a carefully constructed program of seminars and socratic dialogues, students would be encouraged to cultivate the faculty of scholarly reason which would guide them through the world as fully-realized individuals. The capacity to learn would serve students far beyond their university days. It was the same capacity that would allow them to discover new things about the world."_

* [_M M Kalburgi’s life and legacy in the crosshairs of history_](https://www.himalmag.com/politics/mm-kalburgi-assassinated-scholar-lingayat-hindu-nationalism-india) by Srikar Raghavan
* [_The Rage of Research_](https://ldeming.posthaven.com/the-rage-of-research) by Laura Deming
* [_Estranged: Ramadan 2025_](https://afnanhassab.substack.com/p/estranged-ramadan-2025) by Afnan Hassab E. Siddig 
  > _"So much of who I am is tied to the state of my home country, yet I hesitate to bring it up in conversation. War is a three-letter word that functions like a full stop. Once it is introduced into a conversation, it brings it to an end, leaving behind awkward silence and downcast eyes. So I try not to bring it up too often."_

* [_The Bandaya Literary Movement: Ebbs and Tides_](https://map.sahapedia.org/article/The-Bandaya-Literary-Movement:-Ebbs-and-Tides--Bandaya-in-Kannada-means-Rebel-or-Rebellion/10660) by Swati Simha
* [_The Case Against Travel_](https://www.newyorker.com/culture/the-weekend-essay/the-case-against-travel) by Agnes Callard
* [_For the Love of Jim and Pam_](https://www.news9live.com/art-culture/cinema/for-the-love-of-jim-and-pam-why-theres-no-disgrace-in-loving-for-a-living-154287) _: Why there's no disgrace in loving for a living_ by Rahul Desai
  > _"Either way, the stability of loving is routinely ruptured to pursue the restlessness of living."_

<!--
* [_Absurd Trolley Problems_](https://neal.fun/absurd-trolley-problems/) by Neal Agarwal (not an article - but really fun!)
-->
* [_Heirlooms_](https://medium.com/@behindthedesk/heirlooms-017753d86357) by Prakriti Singh

##### 2024 and before

* [_The art of Sleeping in Seminars_](https://physics.illinois.edu/calendar/seminars/the-art-of-sleeping-in-seminars) by V. Gates, Empty Kangaroo, M. Roachcock, and W.C. Gall.
  > _"5. If possible, choose a chair with padding. Plastic and metal chairs also fall noisely."_
  
* [_How to Stay Alive and Horny Under Authoritarianism_](https://buttondown.com/theswordandthesandwich/archive/how-to-stay-alive-and-horny-under-authoritarianism/) by Talia Levin
* [_Multiple Fractures_ ](https://www.telegraphindia.com/opinion/multiple-fractures-numerous-fault-lines-await-indias-new-government/cid/2023896) : _Numerous Fault Lines Await India's New Government_ by Ramchandra Guha
* [_Let My Country Awake_](https://shankarraman.in/2024/04/05/l/) by T.R. Shankar Raman
  > _"As far as I know, the family’s temple — that has for decades provided solace and adequate space for worship of Ram and Sita — had been built without any conflict or need to dispute with any other community."_

* [_How Caste Smells_ ](https://behanbox.com/2024/04/02/how-caste-smells-notes-from-a-south-asian-beauty-salon-in-london/) : _Notes From A South-Asian Beauty Salon in London_ by Nandita Dutta

<!--
* [_The Quality Control Interview for Big Classes_](http://bactra.org/weblog/2024/03/23/) by Cosma Rohilla Shalizi
* [_AWOL from Academics_](https://www.harvardmagazine.com/2024/03/university-people-the-undergraduate-balance) by Aden Barton
-->

* [_On limitations that hide your blindspot_](https://www.henrikkarlsson.xyz/p/limitatons) by Henrik Karlsson and Johanna Wiberg
  > _"But there was also a deeper mental shift for me. I transferred my loyalty away from the thing in front of me and toward what I could achieve."_

* [_The Future of Friendships in the Age of Opinions_](https://www.livemint.com/opinion/online-views/vexed-the-future-of-friendships-in-the-age-of-opinions-11706455303713.html) by Manu Joseph
* [_Economic Ornithology_](https://birdhistory.substack.com/p/economic-ornithology) by Robert Francis
* [_A National Evil_](https://www.lrb.co.uk/the-paper/v45/n23/jonah-goodman/a-national-evil) by Jonah Goodman
* [_Looking for Alice_](https://www.henrikkarlsson.xyz/p/looking-for-alice) by Henrik Karlsson
* [_Things I Wish I Could Tell Every Woman_](https://righttorestandexcel.substack.com/p/things-i-wish-i-could-tell-every?fbclid=PAAaaIx4MgoKBW7PrEGFbEkLb_4QWNp_2Q2Frzg7917r-JqnhWUTIdcdT9pXY) by Ankita Apurva
  > _"A man — any man, is a companion or a junction but never your identity or your destination. And no man who loves you will waste your time. Please don't while your years away. Very few girls get a 'second chance' of focusing on their existence, let alone a third or a fourth. Before you know it, your relatives will start bringing arranged marriage proposals of men seven years older to you—do not. Okay. Work hard. Very hard. Rest well. Very well. Not only because you want to escape abuse and be safe but also because you deserve to enjoy and be celebrated."_

<!--
* [_'A Certain Danger Lurks There'_](https://amp.theguardian.com/technology/2023/jul/25/joseph-weizenbaum-inventor-eliza-chatbot-turned-against-artificial-intelligence-ai) : _How the inventor of the first chatbot turned against AI_ by Ben Tarnoff
-->

* [_Trial by Fire_](https://enthucutlet.com/enthuoriginals/playing-with-fire/trial-by-fire/) by Meera Ganapathi
  > _"In fact, I believe that you can spot a seasoned cook by their tolerance to heat. They have fireproof fingers that hold searing iron pans without the trace of a wince. They can be identified with brown-black tattoos on their wrists and arms from years of being splashed by boiling oil and burnt by hot vessels."_

* [_Dating like a Savarna_](https://www.theswaddle.com/dating-like-a-savarna) by Ravikant Kisana
  > _"This English-filtering, becomes a tool of social ostracization (bordering on bullying) and is often the first line of attack and tool for excluding non-elite folks from elite social spaces. But language is not the only social barrier. Even if SC/ST/OBC people master English enough to blend in, they come to painfully realize that the Savarna dating landscape is a much more complex bubble. It is an art curation of cultural capital accrued over a life of intergenerational privilege."_

* [_Childhoods of Exceptional People_](https://escapingflatland.substack.com/p/childhoods) by Henrik Karlsson
* [_Platonic_](https://fiftytwo.in/story/platonic/) by Prachi Pinglay-Plumber
* [_My grandmother's indulgent recipes show how Indian women express their love_](https://www.theguardian.com/lifeandstyle/2023/feb/19/my-grandmothers-indulgent-recipes-show-how-indian-women-express-their-love) by Anindita Ghose
* [_Eye in the Sky_](https://www.darknlight.com/projects/eye-in-the-sky/) by Anisha Jayadevan

<!--
  > _"As I watched the Blue Tiger Moth caterpillar languidly moving up a plant in my husband’s ancestral house in Kasargod, I heard my mother-in-law in the kitchen, cooking breakfast for the rest of the family. Before my husband and I went in to help her, I wondered how women burdened with care-giving find the time and support to access public spaces and observe the wondrous strategies of butterflies to escape predation—when the predator named patriarchy is still very much at large."_

* [_Indira Gandhi_](http://shankarraman.in/2022/06/15/indira-gandhi-one-earth-one-environment-one-humanity/) : _One earth, One environment, One humanity_ by T.R. Shankar Raman
 * [_We need a multi-pronged approach to end child marriage_](https://indianexpress.com/article/opinion/columns/child-marriage-education-covid-pandemic-7639949/) by Uma Mahadevan Dasgupta
-->

* [_Studying the Antlion Taught Me How to be Human_](https://magazine.catapult.co/column/stories/ambika-kamath-studying-antlion-taught-me-how-to-be-human-behavioral-ecology-science-nature) by Ambika Kamath
  > _"I eventually came to understand that, as a behavioral ecologist, I was asking of the natural world the very questions I was too scared to ask of myself and those around me. I had so many questions about how to exist in this world, and it seemed impossible that a single organism could hold all the answers. Rather, I found that different creatures hold the keys to different doors, with each door leading away from a different difficult situation. After all, any living creature on this planet has an evolutionary history exactly as long as the evolutionary history of any other living creature, stretching billions of years between the moment when life began and right now."_

<!--
* [_The PhD Supply Chain Problem_](https://thesiswhisperer.com/2022/02/02/the-phd-supply-chain-problem/) by Inger Mewburn
* [_Learning the tricks of turmeric trade in Tamil Nadu_](https://ruralindiaonline.org/en/articles/learning-the-tricks-of-the-turmeric-trade-in-tn/) by Aparna Karthikeyan
-->

* [_Listen to Her_](https://shankarraman.in/2020/01/09/listen-to-her/) by T.R. Shankar Raman
* [_A short history of the India Coffee House_](https://www.firstpost.com/living/a-short-history-of-the-india-coffee-house-conversation-revolutionary-politics-and-a-different-way-to-do-business-9184321.html) by Karthik Venkatesh
* [_Stitching Hope_](https://www.hakaimagazine.com/features/stitching-hope/) by Kamala Thiagarajan
  > _"After the tragedy, people in her village were paralyzed with fear; many were reluctant to go out to fish. The doll-making workshop seemed like a godsend."_

* [_What Cancel Culture Is - and Isn't_](https://www.thebulwark.com/what-cancel-culture-is-and-isnt/) by Cathy Young
* [_Troops_](https://fiftytwo.in/story/troops/) by Monika Mondal
  > _"Monkeys and humans are fighting for space in Indian cities. Right now, it doesn’t look like a winnable war."_
* [_The Humanism of Siddalingaiah_](https://www.deccanherald.com/opinion/the-humanism-of-siddalingaiah-1004625.html) by Chandan Gowda


