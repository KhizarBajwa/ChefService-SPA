# Chef Service · Menu administration

**Angular 13 · TypeScript · Single-page application**

A web interface for maintaining chefs, dishes and menu categories. Each area pairs a list view with a form for individual records.

| Area | Browse | Edit |
| --- | --- | --- |
| Chefs | [Chef list](src/app/chef-list/) | [Chef form](src/app/chef/) |
| Dishes | [Dish list](src/app/dish-list/) | [Dish form](src/app/dish/) |
| Categories | [Category list](src/app/category-list/) | [Category form](src/app/category/) |

## Local development

Use a Node.js environment compatible with Angular 13. Check the API base URL in [the development environment](src/environments/environment.ts) before running the client. Data operations require a compatible backend.

```sh
npm ci
npm start
```

Visit [localhost:4200/chefs](http://localhost:4200/chefs) or explore the [route definitions](src/app/app-routing.module.ts). Run `npm test` for the Angular test runner and `npm run build` to compile the client.

[Browse selected projects](https://github.com/KhizarBajwa/khizarbajwa.github.io#selected-work)
