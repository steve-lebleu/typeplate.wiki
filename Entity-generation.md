The boilerplate provides [rsgen](https://github.com/konfer-be/rsgen), a small cli tool which can be work as entity generator. The tool is installed by default in your node runtime.

## > Why ?

Obviously to gain a little bit of time with repetitive and boring tasks. 🕐 😎 

So, you can generate:

- Controller
- Routes
- Repository
- Model
- Validations
- Subscriber
- Query string interface
- Request interface
- Business service and data-layer service (resource only)
- E2e tests
- Fixtures

## > How to ?

Open your terminal and go to **the root** of your project:

```bash
$ cd path-to/the-root/of-your-project/
```

Run *rsgen* command:

```bash
$ rsgen
```

### Step 1: choose type of generation

Prompt ask first what you want to generate: a core component (in this cas don't hesitate to send a PR :pray:) or a resource as module. 

According to this choice, the files will be generated into the core or the resources directory. If you wish generate a business module, keep the default choice and generate a resource.

![Choose type of generation](https://i.ibb.co/6JZ0Pgs/Screenshot-from-2021-03-22-19-38-08.png)

### Step 2: enter the name of your entity

Next, enter the name of the entity to generate. You can provide one or many words separated by spaces, generator will use hyphens for filename, and PascalCase for entity name.

![Define entity name](https://i.ibb.co/w47yCnW/Screenshot-from-2021-03-22-19-38-35.png)

### Step 3: choose allowed roles

Finaly, indicates who can access to the generated resource by choosing roles in the list.

![Choose role](https://i.ibb.co/MSqVfG8/Screenshot-from-2021-03-22-19-38-54.png)

### Enjoy

And Voilà ! 🎺 🎺 🎺 

![Done](https://i.ibb.co/QH2QbcN/Screenshot-from-2021-03-22-19-39-01.png)

Your module has been generated, according to the previous example you can find the following files:

- **/src/api/resources/car/**
  - */src/api/resources/car/car.route.ts*
  - */src/api/resources/car/car.controler.ts*
  - */src/api/resources/car/car.model.ts*
  - */src/api/resources/car/car.repository.ts*
  - */src/api/resources/car/car.validation.ts*
- **/test/e2e/0[xxx]-car.e2e.test.js**
- **/test/utils/fixtures/car.js**

![Generated files](https://i.ibb.co/qgGZKR7/generated-files.png)

## > And after that ?

Generated files contains only basic features and some parts must be filled by yourself :

* **Model** is filled with a primary auto-incremented id, and date system columns. Fill it with your columns and relations.
* **Validation rules** are created but empty by default. Fill it with your rules.
* **Tests e2e** will be improved with your use cases.
* **Fixture** should be filled according to your model.