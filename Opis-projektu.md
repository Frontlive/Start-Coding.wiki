# Opis Projektu

Technologie:
* Front:
* NextJS + SSG/ISR+ISROD + SSR->panel usera lub SPA + layouts rfc beta + atomic design
atomy/molekuły/organizmy -> reuzywalna czesc komponentów -> moja własna biblioteka komponentow
pages/
  Homepage/
    ProjectsCarousel.tsx
    useProjectsCarousel.ts
    ProjectsCarousel.test.tsx
* TypeScript
* TCSS + Radix
* ContextAPI + useContextSelector
* Jest + RTL
* Apollo

* Back:
* Yoga + GraphQL + Nexus
* PostgreSQL
* Jest + Supertest
* Prisma



Monorepo: Turborepo


Pomysł:

Problem: Wiele początkujących czy nawet już bardziej zaawansowanych programistów zmaga się z problemem, gdzie nie mają pomysłu na jakieś ciekawe projekty. Szukają czegoś jak codewars, ale z bardziej praktycznymi zadaniami(np Kodifaj Tasks).

Moim pomysłem jest stworzenie platformy Start-Coding, gdzie userzy mogliby wstawiać swoje własne pomysły na projekty po zatwierdzeniu oraz komentować i recenzować.

Do każdego projektu osoby(po zalogowaniu Githubem) mogłyby linkować swoje rozwiązania by pomóc innym jakby utknęli w jakimś miejscu.

Projekty byłyby kategoryzowane nie na poziom trudności(NIE MA TRUDNYCH RZECZY!), a tylko na technologie z jakich najlepiej byłoby skorzystać w danym projekcie by wyciągnąć jak najwięcej praktycznej wiedzy. Można również dodać filtrowanie po tematyce projektu(np E-Commerce, DiscordBot idea itp). Początkowo wspieralibyśmy tylko projekty FE + NodeJS. Oprócz tego prosty guide jak zahostować określoną aplikacje itp

Oprócz tego sekcja Code-Review danego projektu

Założenia MVP:
- Auth -> Github(w przyszlosci gitlab+bitbucket)
- Strony:
 - Homepage:
   * Header -> logowanie + profil + Moje zadania + Dodaj zadanie
   * Karuzelka zadań najnowszych(obrazek, tytuł, opis, stack, poziom trudnosci)
   * Liste komentarzy użytkowników
   * ...
 - Profil:
   * Moich zadań

 - Dodawanie zadań:

 - Zadanie:
   * Tytuł
   * Opis
   * Link do designów(pref Figma)
   * Avatar usera co dodał zadanie
   * Komentarzy
   * Zgłoś problem z zadaniem
   * Gwiazdki jako ocena
   * Sekcja z linkami do kodu
   * Kategorie -> Junior, mid, senior

 - Widok code-review:

 - Poczekalnia zadań:

 - Zadania: 
   * bardziej zaawansowane kategorie i podkategorie

 - Admin:
 