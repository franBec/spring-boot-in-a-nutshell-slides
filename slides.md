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

# **Spring Boot** in a Nutshell

**Franco Exequiel Becvort** · Developer at Devsu

---
layout: default
class: text-left
---

# Meet **Franco**

<div class="flex items-center gap-8">
  <img src="./images/profile.png" class="h-60 w-60 rounded-full object-cover border-2 border-[#00F86C]/40 flex-shrink-0" alt="Franco Exequiel Becvort"/>
  <div class="text-2xl space-y-4">
    <div>Does a little bit of everything at the AI Innovation hub</div>
    <div>Aura farming certifications</div>
    <div>I use NixOS btw ❄️</div>
  </div>
</div>

---
layout: default
class: text-left
---

# Meet **Álvaro**

<div class="flex items-center gap-8">
  <div class="h-60 w-60 rounded-full bg-gray-700 flex-shrink-0 flex items-center justify-center">
    <span class="text-gray-400 text-lg">Photo</span>
  </div>
  <div class="text-2xl space-y-4">
    <div>Placeholder description line one</div>
    <div>Placeholder description line two</div>
    <div>Placeholder description line three</div>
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

- If you're considering learning Java Spring Boot, hope this presentation motivates you — drop any questions you may have in the chat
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
  Is (one of) the correct way to do Java enterprise applications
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
  It was a side project of Sun microsystems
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
  and no one cared about it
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

# Hmm this **internet** thing looks like is gonna become an interactive thing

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
  <p class="text-xs opacity-50 mt-1 text-center">Wayne Rosing — VP of Engineering, Google</p>
</div>

<div class="flex flex-col items-center">
  <img src="./images/Eric_Schmidt_at_the_37th_G8_Summit_in_Deauville_037_(cropped).jpg" class="h-24 object-contain rounded" alt="Eric Schmidt"/>
  <p class="text-xs opacity-50 mt-1 text-center">Eric Schmidt — CEO of Google</p>
</div>

</div>

---
layout: default
class: text-left
---

# **Java** in the web browser

<div class="flex justify-center mt-3">
  <img src="./images/netscape2-1756512391.png" class="h-90 object-contain" alt="Netscape"/>
</div>

<div class="mt-4 space-y-2 opacity-80">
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
---

# The DX was so bad, a guy wrote a **book** about it

<div class="grid grid-cols-[auto_1fr] gap-6 mt-3 items-start">

<div>
  <img src="./images/Expert+One-on-One+J2EE+Design+and+Development-3581247975.jpg" class="h-96 object-contain rounded" alt="Expert One-on-One J2EE book"/>
</div>

<div>

"I wrote this book for architects and developers who have grown increasingly frustrated with traditional approaches to J2EE design, especially EJB. It shows what you can do right now to implement cleaner, more productive alternatives to EJB and move to the next era of web applications"

~ Rod Johnson, 2002
</div>

</div>

---
layout: default
class: text-left
---

# You can make a **framework** out of this

<div class="grid grid-cols-2 gap-6 mt-3 items-center">
  <img src="./images/Expert+One-on-One+J2EE+Design+and+Development-3581247975.jpg" class="h-80 object-contain rounded" alt="Expert One-on-One J2EE book"/>
  <img src="./images/you could make a religion out of this meme.png" class="h-80 object-contain" alt="you could make a religion out of this meme"/>
</div>

---
layout: default
class: text-center
---

# The **Spring** framework

<div class="flex justify-center my-2">
  <img src="./images/8-80775_spring-logo-png-transparent-spring-java-1754062031.jpg" class="h-80 object-contain" alt="Spring logo"/>
</div>

<div class="mt-3">

The framework serving your code

</div>

---
layout: default
class: text-left
---

# Spring was still a bit **mid** though

<img src="./images/spring-limitations.jpg" class="h-80 object-contain rounded" alt="Spring limitations"/>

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

# How to do Spring vs **Spring Boot**

<div class="grid grid-cols-2 gap-6 mt-3">

<div>
<div class="text-2xl font-bold mb-3">Spring</div>

<div class="text-sm leading-relaxed">

- Create a Maven/Gradle project
- Configure `pom.xml` / `build.gradle` with Spring Framework deps (manually choose versions)
- Create `web.xml` wiring `DispatcherServlet`
- Create `applicationContext.xml` (bean definitions, datasource, transaction manager, view resolver)
- Create `dispatcher-servlet.xml` for web layer beans
- Configure Tomcat/Jetty plugin or install external app server
- Set up datasource properties externally
- Either deploy WAR or configure embedded server running
- Write business logic

</div>

</div>

<div>
<div class="text-2xl font-bold mb-3 accent">Spring Boot</div>

<div class="text-sm leading-relaxed">

- Go to [start.spring.io](https://start.spring.io), select dependencies, download project
- Open project in IDE
- Write business logic

</div>

</div>

</div>

---
layout: default
class: text-center
---

# What Spring Boot is **good at**

<img src="/images/hey-thats-pretty-good.gif" class="mx-auto max-h-80" />

---
layout: default
class: text-center
---

# **REST APIs**

<img src="/images/rest-architecture.png" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

# **Data processing**

<img src="/images/real-time-vs-batch-processing-2040981542.webp" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

# **Event driven architecture**

<img src="/images/Event-Driven-Architecture-3613889582.png" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

# **Legacy integrations**

<img src="/images/integrating_legacy_systems-02-3145769725.png" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

# **Microservices and monolithic apps**

<img src="/images/microservices-and-monolithic-architectures-3603248048.jpg" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

# Where Spring Boot is **NOT** the correct choice

<img src="/images/not-because-you-can-meme.jpg" class="mx-auto max-h-80" />

---
layout: default
class: text-center
---

# **Embedded and IoT systems**

<img src="/images/IoT-diagram-v1.2-828x1024-3261060741.png" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

# **Cold start sensitive serverless**

<img src="/images/cold-start-warm-start-3677628872.png" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

# **Trivial static sites**

<img src="/images/1758125060-1757916495-how-a-static-website-works-135162948.webp" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

# **Cron scripts**

<img src="/images/Configure-Cron-Jobs-on-Linux-Easily-774462527.jpg" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

# **Non-JVM teams and ecosystems**

<img src="/images/nodejs-ecosystem.jpg" class="mx-auto max-h-100" />

---
layout: default
class: text-center
---

<div class="text-7xl font-bold">
  How to do <span class="accent">Spring Boot</span> development in the big 2026?
</div>

---
layout: default
class: text-center
---

# Use an initializer: **spring initializr**

https://start.spring.io/

<div class="flex justify-center my-4">
  <img src="./images/start-spring-io-2026-06-22-21_44_16.png" class="h-96 object-contain" alt="Spring Initializr screenshot"/>
</div>

---
layout: default
class: text-center
---

# Use an initializer: **Bootify**

https://bootify.io/

<div class="flex justify-center my-4">
  <img src="./images/screencapture-bootify-io-app-SVC3JLB8S7SQ-2026-07-07-15_43_48.png" class="h-96 object-contain" alt="Bootify screenshot"/>
</div>

---
layout: default
class: text-center
---

# Use an initializer: **JHipster**

https://start.jhipster.tech/generate-application

<div class="flex justify-center my-4">
  <img src="./images/screencapture-start-jhipster-tech-generate-application-2026-07-07-15_45_41.png" class="h-96 object-contain" alt="JHipster screenshot"/>
</div>

---
layout: default
class: text-center
---

# Have **fun**

<div class="flex justify-center my-4">
  <img src="./images/hacker-typing-1371677790.gif" class="h-96 object-contain" alt="Hacker typing"/>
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
class: text-center
---

# Don't try to understand **everything**

<div class="flex justify-center my-4">
  <img src="./images/spring boot modules.png" class="h-96 object-contain" alt="Spring Boot modules"/>
</div>

---
layout: default
class: text-center
---

# Start **small**

<div class="flex justify-center my-4">
  <img src="./images/understanding-a-simple-spring-boot-app-sequence-diagram.png" class="h-96 object-contain" alt="Sequence diagram"/>
</div>

---
layout: default
class: text-center
---

# Get confused, make **questions**

Why the main class is empty? What is a "NoSuchBeanException"? What is a bean? Why so many annotations? Why everything is an interface or an implementation or a record? Why I dont see any new SomeObject()? I was taught in Java everything is an object...

<div class="flex justify-center my-4">
  <img src="./images/what-if-humans-could-use-100-percent-of-their-brain-meme.jpg" class="h-90 object-contain" alt="Meme"/>
</div>

---
layout: default
class: text-center
---

# Search for **learning resources**

<div class="flex justify-center my-4">
  <img src="./images/gem-alert-gem-3645702694.gif" class="h-110 object-contain" alt="gem alert"/>
</div>

---
layout: default
class: text-center
---

# The **Spring Petclinic** community

https://github.com/spring-petclinic/

<div class="flex justify-center my-4">
  <img src="./images/spring-petclinic.png" class="h-100 object-contain" alt="Spring Petclinic"/>
</div>

---
layout: default
class: text-center
---

# This guy **youtube channel**

https://www.youtube.com/@amigoscode

<div class="flex justify-center my-4">
  <img src="./images/amigoscode.png" class="h-100 object-contain" alt="Amigoscode"/>
</div>

---
layout: default
class: text-center
---

# (me, cough cough) I also have an **opinionated guideline** about Spring Boot basics

https://springboot.pollito.tech/

<div class="flex justify-center my-4">
  <img src="./images/screencapture-springboot-pollito-tech-2026-06-22-23_17_43.png" class="h-90 object-contain" alt="Spring Boot pollito tech"/>
</div>

---
layout: default
class: text-center
---

# (Optional but recommended) Be surrounded by **talent**

<div class="flex justify-center my-4">
  <img src="./images/leo-messi-luis-suarez-andres-iniesta-and-neymar-jr-celebration-during-the-match-between-fc-1834031270.jpg" class="h-90 object-contain" alt="Messi Suarez Iniesta Neymar celebration"/>
</div>
Jorge, Anderson, Javier, wherever you are, I miss you bros, wish you well :)

---
layout: default
class: text-center
---

# We went out to the street (Teams) and asked our Devsu developers for their favourite **Spring library**

<div class="flex justify-center my-4">
  <img src="./images/bodoque.gif" class="h-80 object-contain" alt="bodoque"/>
</div>

---
layout: default
class: text-center
---

# **Spring library** example

lorem ipsum

---
layout: default
class: text-center
---

# **Spring library** example

lorem ipsum

---
layout: default
class: text-center
---

# **Spring library** example

lorem ipsum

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

# **Play** Framework

<div class="grid grid-cols-2 gap-6 mt-3 items-center">

<div>
  <img src="/images/play_full_color-2712375769.png" class="mx-auto" style="max-height: 55vh;" alt="Play Framework" />
</div>

<div class="text-xl leading-relaxed">

- Handles many users at once without breaking a sweat
- Each request is cheap. Doesn't hog server resources
- Edit your code, refresh the browser, it just works
- Made for Scala: concise, expressive style
- No hidden magic: you can trace what your code does
- Scale it sideways: just spin up more copies

</div>

</div>

---
layout: default
class: text-left
---

<div class="text-sm leading-relaxed">

````scala
// Model
case class Film(id: Long, title: String, year: Int)

// Repository
class FilmRepo @Inject()(db: Database) {
  def findById(id: Long): Future[Option[Film]] =
    db.withConnection { implicit c =>
      SQL"SELECT * FROM films WHERE id = $id".as(parser[Film].singleOpt)
    }
}

// Service
class FilmService @Inject()(repo: FilmRepo) {
  def getFilm(id: Long): Future[Film] =
    repo.findById(id).map(_.getOrElse(throw new NotFoundException))
}

// Controller
class FilmController @Inject()(svc: FilmService, cc: ControllerComponents)
  extends AbstractController(cc) {
  def getFilm(id: Long) = Action.async {
    svc.getFilm(id).map(f => Ok(Json.toJson(f)))
  }
}
````

Everything returns `Future`. Non-blocking by default. No `@Async` needed.

</div>

---
layout: default
class: text-left
---

# **Ktor**

<div class="grid grid-cols-2 gap-6 mt-3 items-center">

<div>
  <img src="/images/ktor.png" class="mx-auto" style="max-height: 55vh;" alt="Ktor" />
</div>

<div class="text-xl leading-relaxed">

- Feels natural if you already write Kotlin
- Ships tiny. Your app stays lean and starts fast
- Handles thousands of tasks without thousands of threads
- Pick and choose features: no bloat you don't use
- Self-contained: runs without installing a web server

</div>

</div>

---
layout: default
class: text-left
---

<div class="text-sm leading-relaxed">

````kotlin
// Model
data class Film(val id: Long, val title: String, val year: Int)
// Repository
class FilmRepo {
  suspend fun findById(id: Long): Film? =
    dbQuery("SELECT * FROM films WHERE id = ?", id).singleOrNull()
}
// Service
class FilmService(private val repo: FilmRepo) {
  suspend fun getFilm(id: Long): Film =
    repo.findById(id) ?: throw NotFoundException()
}
// Route (no separate controller — everything wired in main)
fun Application.module() {
  val repo = FilmRepo()
  val svc = FilmService(repo)
  routing {
    get("/films/{id}") {
      val film = svc.getFilm(call.parameters["id"]!!.toLong())
      call.respond(film)
    }
  }
}
````

No annotations, no DI magic. Just `suspend` functions and you wiring things yourself.

</div>

---
layout: default
class: text-left
---

# **Micronaut**

<div class="grid grid-cols-2 gap-6 mt-3 items-center">

<div>
  <img src="/images/micronaut.png" class="mx-auto" style="max-height: 70vh;" alt="Micronaut" />
</div>

<div class="text-xl leading-relaxed">

- Catches wiring mistakes when you compile, not at runtime
- Starts in milliseconds, perfect for short-lived tasks
- Uses very little RAM, cheaper to run at scale
- Ready for the cloud out of the box
- Write blocking or non-blocking code, your choice
- Deploy as a standalone function, no server needed

</div>

</div>

---
layout: default
class: text-left
---

<div class="text-sm leading-relaxed">

````java
// Model
@Introspected public record Film(Long id, String title, Integer year) {}

// Repository
@JdbcRepository(dialect = Dialect.POSTGRES)
public interface FilmRepo extends CrudRepository<Film, Long> {}

// Service
@Singleton
public class FilmService {
  private final FilmRepo repo;
  public FilmService(FilmRepo repo) { this.repo = repo; }
  public Film getFilm(Long id) { return repo.findById(id).orElseThrow(); }
}

// Controller
@Controller("/films")
public class FilmController {
  private final FilmService svc;
  public FilmController(FilmService svc) { this.svc = svc; }
  @Get("/{id}") public Film get(Long id) { return svc.getFilm(id); }
}
````

Looks like Spring Boot, but DI happens at compile time. Zero reflection at runtime.

</div>

---
layout: default
class: text-left
---

# **Quarkus**

<div class="grid grid-cols-2 gap-6 mt-3 items-center">

<div>
  <img src="/images/quarkus.jpg" class="mx-auto" style="max-height: 55vh;" alt="Quarkus" />
</div>

<div class="text-xl leading-relaxed">

- Designed to run inside Docker and Kubernetes from day one
- Change code, see results instantly. No full rebuild
- Use traditional or reactive style, same framework
- Boots almost instantly, ideal for auto-scaling
- Deep Kubernetes integration for cloud deployments

</div>

</div>

---
layout: default
class: text-left
---

<div class="text-sm leading-relaxed">

````java
// Model (Panache active record — no separate repository needed)
@Entity public class Film extends PanacheEntity { public String title; public Integer year; }

// Service
@ApplicationScoped
public class FilmService {
  public Film getFilm(Long id) { return Film.findById(id); }
}

// Controller
@Path("/films")
public class FilmResource {
  @Inject FilmService svc;
  @GET @Path("/{id}") public Film get(@PathParam("id") Long id) { return svc.getFilm(id); }
}
````

Panache active record makes the repository layer disappear entirely.

</div>

---
layout: default
class: text-left
---

# Eclipse **Vert.x**

<div class="grid grid-cols-2 gap-6 mt-3 items-center">

<div>
  <img src="/images/eclipse-vertx.png" class="mx-auto" style="max-height: 55vh;" alt="Eclipse Vert.x" />
</div>

<div class="text-xl leading-relaxed">

- Write in your favorite language: Java, Kotlin, JS, and more
- Never sits idle. Everything runs as events
- Tiny core library: the whole thing fits on a floppy disk
- What you see is what runs. No hidden generated code
- Built-in message bus for communication between services

</div>

</div>

---
layout: default
class: text-left
---

<div class="text-sm leading-relaxed">

````java
// Model
public record Film(Long id, String title, Integer year) {}

// Repository
public class FilmRepo {
  private final PgPool pool;
  public FilmRepo(PgPool pool) { this.pool = pool; }
  public Future<Film> findById(Long id) {
    return pool.preparedQuery("SELECT * FROM films WHERE id = $1")
      .execute(Tuple.of(id)).map(rs -> rowToFilm(rs.iterator().next()));
  }
}

// Service
public class FilmService {
  private final FilmRepo repo;
  public FilmService(FilmRepo repo) { this.repo = repo; }
  public Future<Film> getFilm(Long id) { return repo.findById(id); }
}
````

</div>

---
layout: default
class: text-left
---

<div class="text-sm leading-relaxed">

````java
// Verticle (controller + wiring — all explicit)
public class MainVerticle extends AbstractVerticle {
  public void start() {
    var repo = new FilmRepo(PgPool.pool(vertx, pgConfig()));
    var svc = new FilmService(repo);
    vertx.createHttpServer().requestHandler(req -> {
      Long id = Long.parseLong(req.path().split("/")[2]);
      svc.getFilm(id).onSuccess(f -> req.response().end(Json.encode(f)))
                     .onFailure(t -> req.response().setStatusCode(404).end());
    }).listen(8080);
  }
}
````

You `new` every object yourself. No annotations, no proxies. Just explicit wiring.

</div>
