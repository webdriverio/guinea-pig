# guinea-pig

Guinea pig website for internal e2e testing purposes, served at https://guinea-pig.webdriver.io.

## Deployment

The site is static: there is no install and no build step. [Vercel](https://vercel.com) serves the repository
as it is (see `vercel.json`) and deploys every push to `main`. A pull request gets a preview deployment.
