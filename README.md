# Fullstack HR App: architecture, data model and backend setup diagrams

The diagrams of the Fullstack HR App course.

| Diagram | Open it (view only, zoomable) | Picture |
|---|---|---|
| **Architecture**: the frontend (Next.js) and its layers, the backend (Hono) and its layers, the database (PostgreSQL), sign in (Cognito), and where each part runs on AWS (Amplify, API Gateway, EC2 in a VPC, RDS) | [Open in diagrams.net](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=hr-app-architecture.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FDevaaji%2Fhr-course-diagrams%2Fmain%2Fhr-app-architecture.drawio) | [PNG](hr-app-architecture.png) |
| **Data model (ERD)**: seven tables, every column, primary and foreign keys, and how the tables relate | [Open in diagrams.net](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=hr-app-data-model.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FDevaaji%2Fhr-course-diagrams%2Fmain%2Fhr-app-data-model.drawio) | [PNG](hr-app-data-model.png) |
| **Backend Setup**: the server (Hono) with its four middleware in `src/index.ts` (a request goes down the `app.use` lines, its answer comes back up them), Zod, the API docs (Swagger UI and Scalar), Drizzle, and PostgreSQL in Docker with its volume | [Open in diagrams.net](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=hr-app-backend-setup.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FDevaaji%2Fhr-course-diagrams%2Fmain%2Fhr-app-backend-setup.drawio) | [PNG](hr-app-backend-setup.png) |

All three pictures are also in [one PDF](hr-app-diagrams.pdf).

## Make your own copy

Open a diagram, then click **Edit** in the diagrams.net viewer: a copy opens in the free diagrams.net editor, where you can change it and save it wherever you like. You can also download a `.drawio` file here and open it in [diagrams.net](https://app.diagrams.net) or in Lucidchart (**Import → diagrams.net**).

## Credits

The AWS icons are the official [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/), which AWS allows in architecture diagrams. Other logos belong to their owners.
