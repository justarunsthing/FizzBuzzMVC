# FizzBuzz MVC

ASP.NET Core MVC site for the classic FizzBuzz exercise. The home page explains the problem, and the app page lets you choose Fizz and Buzz values, then prints the results from 1 to 100.

Live site: [https://justarunsthing-fizzbuzz-mvc.onrender.com/](https://justarunsthing-fizzbuzz-mvc.onrender.com/)

## Features

- Home page describing the FizzBuzz rules
- Form to set custom Fizz and Buzz values from 1 to 100
- Results table for numbers 1 through 100
- Multiples of the Fizz value show `Fizz`
- Multiples of the Buzz value show `Buzz`
- Multiples of both show `FizzBuzz`

## Tech stack

- .NET 10
- ASP.NET Core MVC
- Bootstrap, HTML, and CSS
- Docker for Render hosting

## Run locally

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0), then from the repo root:

```bash
dotnet run --launch-profile http
```

Open [http://localhost:5062](http://localhost:5062).

The HTTPS profile is also available:

```bash
dotnet run --launch-profile https
```

That serves [https://localhost:7279](https://localhost:7279).

## Run with Docker

```bash
docker build -t fizzbuzz-mvc .
docker run --rm -p 8080:8080 fizzbuzz-mvc
```

Open [http://localhost:8080](http://localhost:8080).

## Deploy on Render

This app deploys as a Docker web service.

1. Create a new **Web Service** on [Render](https://dashboard.render.com).
2. Connect `justarunsthing/FizzBuzzMVC`.
3. Set **Branch** to `main`.
4. Set **Runtime** to **Docker**.
5. Set **Dockerfile Path** to `./Dockerfile`.
6. Add the environment variable `ASPNETCORE_ENVIRONMENT` = `Production`.
7. Deploy.

Render injects `PORT` at runtime. The app binds to that port and honors forwarded HTTPS headers from Render's proxy.

## Project layout

- `Controllers/HomeController.cs` — home page, FizzBuzz form, and error handling
- `Models/FizzBuzz.cs` — form values and result lists
- `Views/` — Razor pages for Home, App, and shared layout
- `wwwroot/` — CSS, JavaScript, images, and front-end libraries
- `Dockerfile` — multi-stage .NET 10 image used by Render
