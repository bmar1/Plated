# <img src="src/frontend/public/favicon-v1.png" alt="Plated Icon" width="27" height="27"> Plated

Plan a week of meals, estimate grocery costs and check how each recipe fits your budget.

[![Backend CI](https://github.com/bmar1/Plated/actions/workflows/backend-ci.yml/badge.svg?branch=main)](https://github.com/bmar1/Plated/actions/workflows/backend-ci.yml)
[**Live demo ↗**](https://plated-app.online/landing) · [Architecture](#architecture) · [Run locally](#run-locally)

## Demo Photos
<table>
  <tr>
    <th>Menu</th>
    <th>Cooking Steps</th>
  </tr>
  <tr>
    <td align="center">
      <img src="./src/frontend/public/menu.png" width="500" height="500" />
    </td>
    <td align="center">
      <img src="./src/frontend/public/cooking.png" width="400" height="400" />
    </td>
  </tr>
</table>

---

## How it works

1. Set your weekly budget, daily calorie goal and meals per day.
2. Pick recipes for the week and check the ingredients and cooking steps.
3. Review the grocery list and estimated prices before going shopping.

<p align="center">
  <img src="./src/frontend/public/home.png" alt="Plated dashboard" width="600">
</p>

## Architecture

The [React 19 client](src/frontend/) calls a [Spring Boot API](src/main/java/spring/demo/) backed by PostgreSQL. The backend handles authentication, meal plans and grocery pricing.

The diagram shows the AWS deployment design. NGINX routes requests to the frontend and API containers on EC2. PostgreSQL runs separately on RDS.

<p align="center">
  <img src="./src/frontend/public/diagram.jpg" alt="AWS deployment with NGINX, EC2 and RDS" width="700">
</p>

The [Render blueprint](render.yaml) describes another deployment with a static frontend and a Docker backend. [Backend CI](.github/workflows/backend-ci.yml) runs the tests and builds the backend image on pull requests and pushes to main. The legacy EC2 deployment workflow is disabled.

## Run locally

### Backend checks

Use Java 21 and Maven. The [test suite](src/test/java/spring/demo/controller/E2ETest.java) uses an in-memory H2 database.

```sh
git clone https://github.com/bmar1/Plated.git
cd Plated
mvn -B clean verify
docker build -t plated-api .
```

### Development servers

Configure PostgreSQL and the environment variables listed in the [backend example](src/main/resources/application.properties.example). Use local development credentials and set `FRONTEND_URL` to your Vite origin. Start the API from the repository root with `mvn spring-boot:run`.

Start the frontend in a second terminal from the repository root with Node.js and npm installed.

```sh
cd src/frontend
cp .env.example .env
npm ci
npm start
```

The [frontend example](src/frontend/.env.example) points to `http://localhost:8080/api`. Vite reads this value at build time.

---

## 🤝 Contributing

If you'd like to contribute, reach out to me on any social media and let's talk!

Otherwise, feel free to leave some issues or pull requests!

---

## 🙏 Acknowledgments

- TheMealDB for recipe data
- Walmart API for grocery pricing
- Nutritionix API for calories/macros

---

**Built with ❤️ to make meal planning simple and budget-friendly**
