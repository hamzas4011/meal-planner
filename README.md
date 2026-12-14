# 🥗 Meal Planner

[![CI](https://github.com/hamzas4011/meal-planner/actions/workflows/ci.yml/badge.svg)](https://github.com/hamzas4011/meal-planner/actions/workflows/ci.yml)

A full-stack web app for planning your meals for the week, built with **React + TypeScript**, **ASP.NET Core (.NET 10)** and **PostgreSQL**.
Pick your recipes, and it works out the shopping list for you.

<p align="center">
  <img src="docs/demo.gif" alt="Demo: planning a week, ticking off the shopping list and browsing recipes" width="100%">
</p>

## About

Meal Planner helps you decide what to eat this week and what to buy for it.
You save your recipes once, place them on the days of the week, and choose how many servings you need.
The app then adds up every ingredient across the week, scales it to the servings, and gives you one shopping list.

It is a full-stack project. The **React + TypeScript** frontend talks to an **ASP.NET Core (.NET 10) Web API**, which stores the data in **PostgreSQL** through **Entity Framework Core**.
**GitHub Actions** runs the tests on every push and deploys to **Azure**, and **Docker** packages the API and the frontend into one image.

```mermaid
flowchart LR
    A[🥕 Ingredients] --> B[📖 Recipes]
    B --> C[📅 Week plan<br/>days + servings]
    C --> D[🛒 Shopping list<br/>totalled and scaled]
```

## Tech stack

| | |
|---|---|
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, React Router |
| **Backend** | ASP.NET Core (.NET 10) Web API, Entity Framework Core |
| **Database** | PostgreSQL |
| **Testing** | xUnit with an EF Core in-memory database |
| **CI/CD** | GitHub Actions runs the tests on every push and deploys `main` to Azure App Service |
| **Container** | Docker: one image serves both the API and the frontend |

## Features

- **Recipes:** create recipes with ingredients, quantities and servings
- **Week plan:** plan meals for each day, move between weeks, and undo a removed meal
- **Shopping list:** totals all ingredients for a date range, scaled to the planned servings. Tick items off or print the list.
- **Example week:** one click fills the week with sample recipes, so you can try the app right away
- **Accessible:** works with keyboard and screen readers, supports dark mode, and works on phones

## Run locally

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download), [Node.js 22+](https://nodejs.org/) and a PostgreSQL database.

```bash
# 1. Install dependencies
npm install
npm install --prefix meal-planner-web

# 2. Point the API at your database (stored outside the repo with user secrets)
dotnet user-secrets set "ConnectionStrings:DefaultConnection" \
  "Host=localhost;Database=mealplanner;Username=postgres;Password=yourpassword" \
  --project MealPlanner.Api

# 3. Create the database tables
dotnet tool install --global dotnet-ef   # only needed once
dotnet ef database update --project MealPlanner.Api

# 4. Start the API and the frontend together
npm run dev
```

Then open http://localhost:5173. Run the tests with `npm test`.

## Project structure

```
MealPlanner.Api/         ASP.NET Core API (controllers, models, DTOs, EF Core migrations)
MealPlanner.Api.Tests/   xUnit tests for the controllers
meal-planner-web/        React frontend
Dockerfile               Builds the frontend and API into one image
.github/workflows/       CI (build + test) and deployment to Azure
```
