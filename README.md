# Hosting + Git

დავალება: ატვირთე შენი ASP.NET პროექტი GitHub-ზე 3 commit-ით და ერთი branch-ით.

- პროექტი შექმნილია ბრძანებით `dotnet new webapp -n MyFirstApp`
- `.gitignore` შექმნილია ბრძანებით `dotnet new gitignore` (bin/, obj/, .vs/ არ იტვირთება)
- commit-ები: პირველი commit → მთავარი გვერდის შეცვლა → About გვერდი
- branch: `feature/about-page` (About გვერდი დაემატა ცალკე branch-ზე და შემდეგ merge გაკეთდა `main`-ში)

გაშვება: `dotnet run --project MyFirstApp`
