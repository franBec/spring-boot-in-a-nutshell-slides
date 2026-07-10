---
# Theme & Brand Colors
# Dark bg: #05080C  |  Text: #FEFEFE  |  Accent: #00F86C  |  Muted: #E7E8E8
theme: default
background: false
colorSchema: dark
fonts:
  sans: Manrope
  weights: '400,500,700,800'
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: slide-left
title: Spring Boot in a Nutshell
mdc: true
---

<img src="/images/spring-boot-logo.svg" class="h-28 mx-auto mb-6" alt="Spring Boot"/>

# **Spring Boot** in a Nutshell

**Franco Exequiel Becvort** (aka Pollito &lt;🐤/&gt;) · Developer at Devsu

---
layout: default
class: text-left
---

# Meet **Franco**

<div class="flex items-center gap-8">
  <img src="./images/profile.png" class="h-60 w-60 rounded-full object-cover border-2 border-[#00F86C]/40 flex-shrink-0" alt="Franco Exequiel Becvort"/>
  <div class="text-2xl space-y-4">
    <div>Does a little bit of everything at the AI Innovation Hub</div>
    <div>Aura farming certifications</div>
    <div>On my personal PC, I use NixOS btw ❄️</div>
  </div>
</div>

---
layout: default
class: text-left
---

<div class="grid grid-cols-2 gap-6 mt-3">

<div>

<v-clicks class="text-6xl font-bold leading-relaxed">

- Man
- I
- Love
- <span class="accent">Java</span>

</v-clicks>

</div>

<div v-if="$slidev.nav.clicks >= 4" class="flex justify-center items-center">
  <img src="./images/java.jpg" class="h-80 object-contain" alt="Java mascot"/>
</div>

</div>

---
layout: default
class: text-center
---

<img src="./images/i like java.png" class="h-full w-full object-contain"/>

---
layout: default
class: text-center
---

<div class="flex flex-col justify-center h-full gap-6 text-2xl leading-relaxed">

<div class="mt-8 text-center text-sm italic opacity-70">
  This Devsu lab should've been named "Pollito love letter to Java Spring Boot"
</div>

- If you're considering learning Spring Boot, I hope this presentation motivates you — drop any questions you may have in the chat
- If you already know Java, feel free to nerd along, correct me in the chat, and we can have a conversation at the end

<div class="text-4xl font-bold mt-4 text-[#00F86C]">
  Let's get started 🚀
</div>

</div>

---
layout: default
class: text-center
---

# What is **Spring Boot**?

<v-click>

<div class="text-2xl mt-12 leading-relaxed">
  Spring Boot is a convention-over-configuration extension for the Spring Java platform intended to help minimize configuration concerns while creating Spring-based applications
  <div class="text-sm opacity-50 mt-2">source: https://en.wikipedia.org/wiki/Spring_Boot</div>
</div>

</v-click>

<v-click>

<div class="flex justify-center mt-10">
  <img src="./images/confused-meme.jpg" class="h-56 object-contain" alt="Confused guy"/>
</div>

</v-click>

---
layout: default
class: text-center
---

# What is **Spring Boot**?

<v-click>

<div class="text-2xl mt-12 leading-relaxed">
  It's (one of) the right ways to build enterprise Java applications
  <div class="text-sm opacity-50 mt-2">source: me, Pollito</div>
</div>

<div class="flex justify-center mt-10">
  <img src="./images/thats-why-hes-the-goat-goat-2434015958.gif" class="h-56 object-contain" alt="the goat"/>
</div>

</v-click>

---
layout: default
class: text-center
---

# Back in the **90s**

<div class="flex justify-center my-4">
  <img src="./images/bojack.jpg" class="h-90 object-contain rounded" alt="Bojack"/>
</div>

<div class="text-xl opacity-80">
  I was in a very famous TV show
</div>

---
layout: default
class: text-center
---

# **Java** was never meant to become an enterprise language

<div class="text-xl opacity-80 mb-4">
  It was a side project of Sun Microsystems
</div>
<div class="text-sm opacity-50">
  A company so successful in the early 90s that it could afford to let researchers do weird side projects
</div>

<v-click>
<div class="flex justify-center items-center my-4 gap-8">
  <img src="./images/SVG_Brand_sun_microsystems-3324715966.webp" class="h-40 object-contain" alt="Sun Microsystems"/>
  <img src="./images/Set-top box.jpg" class="h-40 object-contain rounded" alt="Set-top box"/>
</div>

<div class="text-xl opacity-80">
  Java (Oak at the time) was a programming language for interactive television set-top boxes
</div>
</v-click>
<v-click>
<div class="text-sm opacity-50">
  And no one cared about it
</div>
</v-click>

---
layout: default
class: text-center
---

<div class="flex justify-center my-4">
  <img src="./images/put_it_somewhere_else.jpg" class="h-120 object-contain rounded" alt="put it somewhere else"/>
</div>

---
layout: default
class: text-left
---

# Hmm... this **internet** thing looks like it's gonna become an interactive thing

These dudes at Sun Microsystems in 1994

<div class="grid grid-cols-3 gap-6 mt-3">

<div class="flex flex-col items-center">
  <img src="./images/John_Gage.jpg" class="h-24 object-contain rounded" alt="John Gage"/>
  <p class="text-xs opacity-50 mt-1 text-center">John Gage — Director of Science Office, Sun Microsystems</p>
</div>

<div class="flex flex-col items-center">
  <img src="./images/James_Gosling_2008.jpg" class="h-24 object-contain rounded" alt="James Gosling"/>
  <p class="text-xs opacity-50 mt-1 text-center">James Gosling — Creator of Java</p>
</div>

<div class="flex flex-col items-center">
  <img src="./images/Bill_Joy_at_World_Economic_Forum_(Davos),_2003-01_(cropped).jpg" class="h-24 object-contain rounded" alt="Bill Joy"/>
  <p class="text-xs opacity-50 mt-1 text-center">Bill Joy — Co-founder & Chief Scientist, Sun Microsystems</p>
</div>

<div class="flex flex-col items-center">
  <img src="./images/images-not-found-4012228725.png" class="h-24 object-contain rounded" alt="Patrick Naughton"/>
  <p class="text-xs opacity-50 mt-1 text-center">Patrick Naughton — Initiated the Java Project</p>
</div>

<div class="flex flex-col items-center">
  <img src="./images/images-not-found-4012228725.png" class="h-24 object-contain rounded" alt="Wayne Rosing"/>
  <p class="text-xs opacity-50 mt-1 text-center">Wayne Rosing - Head of Sun Microsystems Laboratories (later VP of Engineering at Google)</p>
</div>

<div class="flex flex-col items-center">
  <img src="./images/Eric_Schmidt_at_the_37th_G8_Summit_in_Deauville_037_(cropped).jpg" class="h-24 object-contain rounded" alt="Eric Schmidt"/>
  <p class="text-xs opacity-50 mt-1 text-center">Eric Schmidt - Chief Technology Officer at Sun Microsystems (later CEO of Google)</p>
</div>

</div>

---
layout: default
class: text-left
---

# **Java** in the web browser

<div class="flex justify-center mt-3">
  <img src="./images/netscape2-1756512391.png" class="h-70 object-contain" alt="Netscape"/>
</div>

<div class="mt-3 space-y-1 opacity-80">
  <p>In 1995, <strong>Netscape</strong> licensed Java and shipped it in Navigator 2.0, the major web browser at the time.</p>
  <p>Eventually, Internet Explorer would too — but with a crippled version that would lead to lawsuits.</p>
</div>

---
layout: default
class: text-left
---

# IBM **weaponized** Java

<div class="flex justify-center mt-3">
  <img src="./images/ibm_PNG19658-92875673.png" class="h-60 object-contain" alt="IBM logo"/>
</div>

<div class="mt-4 space-y-2 opacity-80">
  <p>IBM saw Java on Netscape and thought: <em>"what if this ran on the server instead?"</em></p>
  <p>Java was their strategic weapon against Microsoft's Windows + Office + IIS + SQL Server stack, which was eating the enterprise alive.</p>
  <p>IBM could keep selling AIX servers, DB2, and consulting services, all bundled around a cross-platform Java ecosystem that didn't need Windows.</p>
</div>

---

<div class="flex justify-center my-3">
  <img src="./images/for-the-better-right.jpg" class="h-120 object-contain" alt="For the better right"/>
</div>

---
layout: default
class: text-left
clicks: 1
---

# The DX was so bad, a guy wrote a **book** about it

<div class="grid grid-cols-[auto_1fr] gap-6 mt-3 items-start">

<div>
  <img src="./images/Expert+One-on-One+J2EE+Design+and+Development-3581247975.jpg" class="h-96 object-contain rounded" alt="Expert One-on-One J2EE book"/>
</div>

<div v-if="$slidev.nav.clicks < 1">

"I wrote this book for architects and developers who have grown increasingly frustrated with traditional approaches to J2EE design, especially EJB. It shows what you can do right now to implement cleaner, more productive alternatives to EJB and move to the next era of web applications"

~ Rod Johnson, 2002
</div>

<div v-else class="h-96 flex items-center justify-center">
  <img src="./images/you could make a religion out of this meme.png" class="h-80 object-contain" alt="you could make a religion out of this meme"/>
</div>

</div>

---
layout: default
class: text-center
---

<div class="text-xl h-full flex flex-col justify-center items-center gap-8">
  <span>A very brief history of the <span class="font-bold text-[#00F86C]">Java</span> ecosystem...</span>
  <img v-click src="./images/alvaro.jpg" class="h-40 w-40 rounded-full object-cover border-2 border-[#00F86C]/40 flex-shrink-0" alt="Alvaro Lopez"/>
</div>

---
layout: default
class: text-center
---

<div class="flex justify-center my-4">
  <img src="./images/evolution.png" class="h-110 object-contain rounded" alt="Evolution"/>
</div>

---
layout: default
class: text-left
---

# From Application Servers to Cloud-Native Applications

<div class="text-xl opacity-80 mb-4 text-center">
  <span class="font-bold text-[#00F86C]">Write once, run everywhere.</span>  
</div>

<table class="brand-table mt-6">
  <thead>
    <tr>
      <th>Era</th>
      <th>Industry Trend</th>
      <th>Dominant Technologies</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2000-2005</td>
      <td>Enterprise Application Servers</td>
      <td>Servlets, JSP, EJB, Struts, JSF, Spring</td>
    </tr>
    <tr>
      <td>2005-2010</td>
      <td>Lightweight Frameworks</td>
      <td>Spring MVC, Hibernate, Struts 2, Tapestry, Wicket, JBoss Seam</td>
    </tr>
    <tr>
      <td>2010-2015</td>
      <td>Developer Productivity</td>
      <td>Play, Grails, Dropwizard, Vaadin</td>
    </tr>
    <tr>
      <td>2015-2020</td>
      <td>Microservices</td>
      <td>Spring Boot, Vert.x, Micronaut, Javalin</td>
    </tr>
    <tr>
      <td>2020-Today</td>
      <td>Cloud-Native & Serverless</td>
      <td>Spring Boot, Quarkus, Micronaut, Vert.x</td>
    </tr>
  </tbody>
</table>

---
layout: default
class: text-center
---

<div class="flex justify-center my-4">
  <img src="./images/war_vs_jar.png" class="h-110 object-contain rounded" alt="Application Server vs Embedded Web Server"/>
</div>

---
layout: default
class: text-center
---

# Cloud ready

<div class="text-xl opacity-80 mb-4">
  Applications include their own runtime and are deployed as self-contained units.
</div>

<div class="flex justify-center my-4">
  <img src="./images/cloud_ready.png" class="h-90 object-contain rounded" alt="Cloud ready"/>
</div>

---
layout: default
class: text-center
---

# The **Spring** framework

<div class="flex justify-center my-2">
  <img src="./images/spring-logo.svg" class="h-80 object-contain" alt="Spring logo"/>
</div>

<div class="mt-3">

The framework serving your code

<div class="text-sm opacity-60 mt-1">Open-sourced in 2003 · 1.0 released in 2004</div>

</div>

---
layout: default
class: text-left
---

# Spring was still a bit **mid** though

<div class="flex flex-col gap-6 mt-10 max-w-2xl">

<v-clicks>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">01</div>
  <div>
    <div class="text-2xl font-bold">XML hell</div>
    <div class="text-sm opacity-60">hundreds of lines of configuration before a single line of business code</div>
  </div>
</div>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">02</div>
  <div>
    <div class="text-2xl font-bold">Boilerplate code</div>
    <div class="text-sm opacity-60">the same wiring, written again and again in every project</div>
  </div>
</div>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">03</div>
  <div>
    <div class="text-2xl font-bold">Slow project setup</div>
    <div class="text-sm opacity-60">days of plumbing before "hello world"</div>
  </div>
</div>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">04</div>
  <div>
    <div class="text-2xl font-bold">Steep learning curve</div>
    <div class="text-sm opacity-60">you learn the framework before you get to the business problem</div>
  </div>
</div>

</v-clicks>

</div>

---
layout: default
class: text-center
---

# **Spring Boot**

<div class="flex justify-center my-4">
  <img src="./images/philwebb.png" class="h-80 object-contain rounded" alt="Phil Webb"/>
</div>

<div class="text-xl opacity-80">
  "Make Spring feel like it's getting out of your way."
</div>

<div class="mt-6 text-lg">
  <p class="italic opacity-70">Phil Webb, 2013</p>
</div>

---
layout: default
class: text-left
---

# **Spring Boot** fixes all four

<div class="flex flex-col gap-6 mt-10 max-w-3xl">

<v-clicks>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">01</div>
  <div>
    <div class="text-xl"><span class="line-through opacity-50">XML hell</span> → <span class="font-bold text-[#00F86C]">convention over configuration</span></div>
    <div class="text-sm opacity-60">annotations and sensible defaults — zero XML to write</div>
  </div>
</div>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">02</div>
  <div>
    <div class="text-xl"><span class="line-through opacity-50">Boilerplate code</span> → <span class="font-bold text-[#00F86C]">starters & auto-configuration</span></div>
    <div class="text-sm opacity-60">one dependency pulls in the whole stack — Boot wires the beans from what's on your classpath</div>
  </div>
</div>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">03</div>
  <div>
    <div class="text-xl"><span class="line-through opacity-50">Slow project setup</span> → <span class="font-bold text-[#00F86C]">start.spring.io + embedded server</span></div>
    <div class="text-sm opacity-60">generate a project in minutes — Tomcat ships inside the jar, nothing to install</div>
  </div>
</div>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">04</div>
  <div>
    <div class="text-xl"><span class="line-through opacity-50">Steep learning curve</span> → <span class="font-bold text-[#00F86C]">opinionated defaults</span></div>
    <div class="text-sm opacity-60">write business logic on day one — learn the machinery only when you actually need it</div>
  </div>
</div>

</v-clicks>

</div>

---
layout: default
class: text-center
---

# What is **Spring Boot**? (again)

<div class="text-xl mt-4 leading-relaxed opacity-90 max-w-3xl mx-auto">
  Spring Boot is a convention-over-configuration extension for the Spring Java platform intended to help minimize configuration concerns while creating Spring-based applications
  <div class="text-sm opacity-50 mt-2">source: still Wikipedia — it just makes sense now</div>
</div>

<div class="flex flex-col gap-4 mt-8 max-w-3xl mx-auto text-left">

<v-clicks>

<div class="text-lg"><span class="accent font-bold">"convention over configuration"</span> — sensible defaults instead of XML hell</div>

<div class="text-lg"><span class="accent font-bold">"extension for the Spring Java platform"</span> — it <em>is</em> Spring, the framework born from that 2002 book, just with batteries included</div>

<div class="text-lg"><span class="accent font-bold">"minimize configuration concerns"</span> — starters and auto-configuration write the wiring so you don't</div>

<div class="text-lg"><span class="accent font-bold">"creating Spring-based applications"</span> — you start at the business logic, not at the plumbing</div>

</v-clicks>

</div>

---
layout: default
class: text-center
---

# What Spring Boot is **good at**

<div class="text-xl opacity-70">
  Long-running server workloads — the JVM warms up, and the mature ecosystem does the heavy lifting
</div>

<div class="flex flex-col gap-7 mt-8 max-w-2xl mx-auto text-left">

<v-clicks>

<div>
  <div class="text-3xl font-bold"><span class="text-[#00F86C]">✓</span> REST APIs</div>
  <div class="text-sm opacity-60 mt-1">controllers, validation, JSON — the bread and butter, out of the box</div>
</div>

<div>
  <div class="text-3xl font-bold"><span class="text-[#00F86C]">✓</span> Data processing</div>
  <div class="text-sm opacity-60 mt-1">real-time or batch — Spring Batch and schedulers included</div>
</div>

<div>
  <div class="text-3xl font-bold"><span class="text-[#00F86C]">✓</span> Event-driven architecture</div>
  <div class="text-sm opacity-60 mt-1">Kafka, RabbitMQ and friends are first-class citizens</div>
</div>

<div>
  <div class="text-3xl font-bold"><span class="text-[#00F86C]">✓</span> Microservices and monolithic apps</div>
  <div class="text-sm opacity-60 mt-1">the same framework scales from a single jar to a whole fleet</div>
</div>

</v-clicks>

</div>

---
layout: default
class: text-center
---

# Where Spring Boot is **NOT** the correct choice

<div class="text-xl opacity-70">
  Small, short-lived, or non-Java workloads — the framework's weight never gets a chance to pay for itself
</div>

<div class="flex flex-col gap-6 mt-8 max-w-2xl mx-auto text-left">

<v-clicks>

<div>
  <div class="text-3xl font-bold"><span class="opacity-50">✗</span> Embedded and IoT systems</div>
  <div class="text-sm opacity-60 mt-1">the JVM is too heavy where memory is measured in megabytes</div>
</div>

<div>
  <div class="text-3xl font-bold"><span class="opacity-50">✗</span> Cold-start sensitive serverless workloads</div>
  <div class="text-sm opacity-60 mt-1">seconds of JVM startup when a function should answer in milliseconds</div>
</div>

<div>
  <div class="text-3xl font-bold"><span class="opacity-50">✗</span> Static sites and cron scripts</div>
  <div class="text-sm opacity-60 mt-1">you don't need a bean container for three HTML pages or a 20-line job</div>
</div>

<div>
  <div class="text-3xl font-bold"><span class="opacity-50">✗</span> Non-JVM teams and ecosystems</div>
  <div class="text-sm opacity-60 mt-1">fighting your team's expertise costs more than any framework saves</div>
</div>

</v-clicks>

</div>

---
layout: default
class: text-center
---

# How to build **Spring Boot** applications in 2026?

<div class="flex flex-col gap-10 mt-16 max-w-md mx-auto text-left">

<v-clicks>

<div>
  <div class="flex items-center gap-6">
    <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">01</div>
    <div class="text-4xl font-bold">Use an initializer</div>
  </div>
  <div class="flex flex-col gap-2 mt-4 ml-19 text-xl">
    <a href="https://start.spring.io/" target="_blank" rel="noopener">Spring Initializr</a>
    <a href="https://bootify.io/" target="_blank" rel="noopener">Bootify</a>
    <a href="https://start.jhipster.tech/generate-application" target="_blank" rel="noopener">JHipster</a>
  </div>
</div>

<div class="flex items-center gap-6">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">02</div>
  <div class="text-4xl font-bold">Have fun</div>
</div>

</v-clicks>

</div>

---
layout: default
class: text-left
---

# Must-have **dependencies** for your new project

<table class="brand-table mt-6">
  <thead>
    <tr>
      <th>Dependency</th>
      <th>Category</th>
      <th>Why you need it</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Lombok <span class="opacity-50">(Java projects only)</span></td>
      <td>Developer tools</td>
      <td>Reduces repetitive code — getters, setters and builders become simple annotations</td>
    </tr>
    <tr>
      <td>Spring Boot Actuator</td>
      <td>Ops / monitoring</td>
      <td>Health checks, metrics and management endpoints for your app, for free</td>
    </tr>
    <tr>
      <td>Spring Boot DevTools</td>
      <td>Developer tools</td>
      <td>Speeds up development — auto-restarts, LiveReload, debug-friendly config</td>
    </tr>
    <tr>
      <td>Spring Configuration Processor</td>
      <td>Developer tools</td>
      <td>Code completion for your custom application.properties / yml settings</td>
    </tr>
    <tr>
      <td>Spring Web</td>
      <td>Web</td>
      <td>Build REST APIs with Spring MVC + the embedded Tomcat server</td>
    </tr>
  </tbody>
</table>

<div class="text-sm opacity-60 mt-6">
  Honorable mentions: <strong>Spring Boot OpenTelemetry</strong> — traces and metrics from your app with zero code, and <strong>Spring Modulith</strong> — structure for monoliths that want to stay sane
</div>

---
layout: default
class: text-center
---

# but Pollito, Spring Boot looks **infinite**, where do I start?

<div class="flex justify-center my-4">
  <img src="./images/meme-7e85e1970f1b2ae65f0ecf478400730e.jpg" class="h-90 object-contain" alt="Meme"/>
</div>

---
layout: default
class: text-left
---

# but Pollito, Spring Boot looks **infinite**, where do I start?

<div class="flex flex-col gap-8 mt-12 max-w-2xl mx-auto">

<v-clicks>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">01</div>
  <div>
    <div class="text-2xl font-bold">Don't try to understand everything</div>
    <div class="text-sm opacity-60 mt-1">the ecosystem is huge — nobody holds all of it in their head, not even the maintainers</div>
  </div>
</div>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">02</div>
  <div>
    <div class="text-2xl font-bold">Start small</div>
    <div class="text-sm opacity-60 mt-1">one GET endpoint, three layers: controller → service → repository</div>
  </div>
</div>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">03</div>
  <div>
    <div class="text-2xl font-bold">Get confused, ask questions</div>
    <div class="text-sm opacity-60 mt-1">why is the main class empty? what is a bean? where did all the <code>new</code> go?</div>
  </div>
</div>

</v-clicks>

</div>

---
layout: default
class: text-left
---

# but Pollito, Spring Boot looks **infinite**, where do I start?

<div class="flex flex-col gap-10 mt-14 max-w-2xl mx-auto">

<v-clicks>

<div>
  <div class="flex items-center gap-5">
    <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">04</div>
    <div>
      <div class="text-2xl font-bold">Search for learning resources</div>
      <div class="text-sm opacity-60 mt-1">codebases to read, channels to watch, guidelines to follow</div>
    </div>
  </div>
  <div class="flex flex-col gap-2 mt-4 ml-18 text-lg">
    <a href="https://github.com/spring-petclinic/" target="_blank" rel="noopener">the Spring PetClinic sample application</a>
    <a href="https://www.youtube.com/@amigoscode" target="_blank" rel="noopener">Amigoscode on YouTube</a>
    <a href="https://springboot.pollito.tech/" target="_blank" rel="noopener">springboot.pollito.tech — my opinionated guideline (me, cough cough)</a>
  </div>
</div>

<div class="flex items-center gap-5">
  <div class="w-13 h-13 rounded border-2 border-[#00F86C]/60 text-[#00F86C] flex items-center justify-center text-xl font-bold flex-shrink-0">05</div>
  <div>
    <div class="text-2xl font-bold">Be surrounded by talent <span class="font-normal opacity-60 text-lg">(optional but recommended)</span></div>
    <div class="text-sm opacity-60 mt-1">Code reviews from people more experienced than you are some of the fastest teachers you'll ever have</div>
  </div>
</div>

</v-clicks>

</div>

---
layout: default
class: text-center
---

# Spring Boot-like **alternatives**

<img src="/images/spider-man-pointing-meme.jpg" class="mx-auto" style="max-height: 70vh;" alt="Spider-Man pointing meme" />

---
layout: default
class: text-left
---

<div class="h-full w-full flex items-center">

<table class="brand-table">
  <thead>
    <tr>
      <th>Framework</th>
      <th>Language</th>
      <th>Server engine</th>
      <th>Selling point</th>
      <th>Used by</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="/images/spring-boot-logo.svg" alt="Spring Boot"/></td>
      <td>Java, Kotlin, Groovy</td>
      <td>Apache Tomcat (Netty if reactive)</td>
      <td>The industry default — batteries included, huge ecosystem, and AI knows it <em>very</em> well</td>
      <td>Netflix, and basically every bank</td>
    </tr>
    <tr>
      <td><img src="/images/play-logo.svg" alt="Play Framework"/></td>
      <td>Scala first, Java too</td>
      <td>Pekko HTTP (formerly Akka HTTP)</td>
      <td>Reactive and non-blocking by default — handles heavy concurrent traffic on cheap resources</td>
      <td>LinkedIn, Coursera</td>
    </tr>
    <tr>
      <td><img src="/images/ktor-logo.svg" alt="Ktor"/></td>
      <td>Kotlin</td>
      <td>Netty, or CIO (pure-Kotlin coroutine engine)</td>
      <td>Featherweight — coroutines handle thousands of tasks without thousands of threads</td>
      <td>JetBrains (they built it)</td>
    </tr>
    <tr>
      <td><img src="/images/grails-logo.svg" alt="Grails"/></td>
      <td>Groovy</td>
      <td>Tomcat (it's Spring Boot underneath)</td>
      <td>Rails-style rapid development — convention over configuration cranked to the max, GORM for data</td>
      <td>Sky, Netflix's old cloud tools</td>
    </tr>
    <tr>
      <td><img src="/images/micronaut.png" alt="Micronaut"/></td>
      <td>Java, Kotlin, Groovy</td>
      <td>Netty</td>
      <td>Compile-time DI — wiring mistakes fail the build, apps start in milliseconds</td>
      <td>Oracle Cloud</td>
    </tr>
    <tr>
      <td><img src="/images/quarkus-logo.svg" alt="Quarkus"/></td>
      <td>Java, Kotlin, Scala</td>
      <td>Vert.x (on Netty)</td>
      <td>Kubernetes-native — near-instant boot, ideal for auto-scaling containers</td>
      <td>Red Hat, Lufthansa Technik</td>
    </tr>
  </tbody>
</table>

</div>

---
layout: default
class: text-center
---

# In **conclusion**

<v-click>

<div class="mt-14 max-w-3xl mx-auto">
  <div class="text-2xl leading-relaxed opacity-90">"Life is way too short to be coding in Java, man"</div>
  <div class="text-sm opacity-50 mt-3">— Fireship, <em>Java for the Haters in 100 Seconds</em>, as a punchline about its verbosity</div>
</div>

</v-click>

<v-click>

<div class="mt-16 max-w-3xl mx-auto">
  <div class="text-3xl font-bold leading-relaxed"><span class="accent">Indeed</span>, life is way too short to be coding in Java, man</div>
  <div class="text-sm opacity-50 mt-3">— me, Pollito, wishing life was longer so I could keep writing code the way I like best</div>
</div>

</v-click>

<v-click>

<div class="mt-16 text-2xl">
  Thanks for your attention <span class="font-mono accent">&lt;🐤/&gt;</span>
</div>

</v-click>
