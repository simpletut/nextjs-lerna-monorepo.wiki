## Create a new Next JS App

Create a new package for your app in the `packages` directory and initialize your `package.json`

`cd packages && mkdir <<APP NAME>> && cd <<APP NAME>> && npm init -y`

We need to add some npm scripts to build and run our Next JS application.

```
"scripts": {
  "dev": "next -p <<UNUSED PORT>>",
  "build": "next build",
  "start": "next start -p <<UNUSED PORT>>"
},
```
**IMPORTANT!** Please replace `<<UNUSED PORT>>` with an unused port number.


### Dependencies

Manually add the `shared` package as a Dependency

```
"dependencies": {
	"shared": "^1.0.0"
}
```

### Document Component

Create a custom Document Component

`mkdir pages && mkdir pages/_document && touch pages/_document/index.tsx`

```
import Document, { Head, Html, Main, NextScript, DocumentInitialProps, DocumentContext } from 'next/document';
import React from 'react';

type TDocument = DocumentInitialProps;

class MyDocument extends Document<TDocument> {
  static async getInitialProps(ctx: DocumentContext): Promise<TDocument> {
    const initialProps = await Document.getInitialProps(ctx);

    return {
      ...initialProps,
    };
  }

  render(): JSX.Element {
    return (
      <Html lang="en">
        <Head />
        <body>
          <Main />
          <NextScript />
        </body>
      </Html>
    );
  }
}

export default MyDocument;
```

### App Component

Create a custom App Component

`mkdir pages/_app && touch pages/_app/index.tsx`

```
import { FC } from 'react';
import { AppProps, NextWebVitalsMetric } from 'next/app';

export function reportWebVitals(metric: NextWebVitalsMetric): void {
  // console.log('metric', metric);
}

const AppComponent: FC<AppProps> = ({
  Component,
  pageProps
}) => {
  return (
    <Component {...pageProps} />
  );
};

export default AppComponent;
```

### 404 Page

Create a component to handle errors and 404 Not Found.

`mkdir pages/404 && touch pages/404/index.tsx`

```
import React from 'react';
import { NextPage } from 'next';
import Head from 'next/head';
import Link from 'next/link';

const NotFound404: NextPage = () => {
  return (
    <>
      <Head>
        <title>404 Not Found</title>
      </Head>
      <h1>
        404 Not Found!
      </h1>
      <Link href="/">
        Home
      </Link>
    </>
  );
};

export default NotFound404;
```

### Error Page

Create a component to handle errors and 404 Not Found.

`mkdir pages/_error && touch pages/_error/index.tsx`

```
import { NextPage, NextPageContext } from 'next';
import Head from 'next/head';
import Link from 'next/link';

interface IErrorProps {
  statusCode: number;
}

const Error: NextPage<IErrorProps> = ({ statusCode }) => {
  return (
    <>
      <Head>
        <title>Something went wrong</title>
      </Head>
      <h1>
        Something went wrong
      </h1>
      <p>
        {`An error ${statusCode} occurred`}
      </p>
      <Link href="/">
        Home
      </Link>
    </>
  );
};

Error.getInitialProps = ({ res, err }: NextPageContext) => {
  const statusCode = res ? res.statusCode : err ? err.statusCode : 404;
  return { statusCode };
};

export default Error;
```

### Setup SCSS

![nextJSV5-Sass](https://user-images.githubusercontent.com/20645523/180020859-1f6bf7ea-921c-465e-81ce-ae863e3b2cd4.png)

Run

`mkdir styles && touch styles/_variables.scss && touch styles/global.scss`

Use **_variables** to set design tokens & mixins for common styles that can be imported and used in multiple stylesheets.

Use **global.scss** to set global/common styles that are not specific to a single component. We will import this stylesheet into our custom App Component.

#### Import Global SCSS (css) into App Component

Add the following import into your App Component (pages/_app.tsx)

`import 'styles/global.scss';`

##### Important

Don't forget to import the _config partial file into your global css and css modules

```
@import 'styles/_variables';
```

### Assets

Create our `public` directory to store our static assets.

`mkdir public`

**Please note:** We will leave this empty for now.


### Create our homepage

`touch pages/index.tsx`

And add some boilerplate component

```
import React from 'react';
import { NextPage } from 'next';
import MasterTemplate from './../Components/templates/MasterTemplate';
import CommonProvider, {
  ICommonProvider,
} from './../providers/Common/common.provider';
import { Column, Grid } from 'shared';
import styles from './styles.module.scss';

const HomePage: NextPage = ({
  ...otherProps
}) => {
  const configCommonProvider: ICommonProvider = {
    example: 'test',
    ...otherProps
  };

  return (
    <CommonProvider {...configCommonProvider}>
      <MasterTemplate>
        <Grid>
          <Column width={12}>
            <div className={styles.content} data-testid="homeContent">
              <h1>
                Next JS - MonoRepo
              </h1>

              <span>
                Build and maintain your websites using Next JS and Shared Components
              </span>
            </div>
          </Column>
        </Grid>
      </MasterTemplate>
    </CommonProvider>
  );
};

export default HomePage;
```

### Custom WebPack Plugin for Shared Package

We need to use a WebPack Plugin to handle our Shared Package/Components

`touch next.config.js`

```
/* eslint @typescript-eslint/no-var-requires: "off" */
const withPlugins = require('next-compose-plugins');
const withTM = require('next-transpile-modules')(['shared']);

const distDir = '.next';
const basePath = '';

const nextConfig = {
  distDir,
  basePath,
  images: {
    domains: [],
  },
  webpack: (config, { webpack, isServer }) => {
    if (!isServer) {
      const ForkTsCheckerWebpackPlugin = require('fork-ts-checker-webpack-plugin');
      config.plugins.push(new ForkTsCheckerWebpackPlugin());
    }

    config.plugins.push(new webpack.IgnorePlugin(/spec\.tsx$/));

    return config;
  }
};

module.exports = withPlugins([withTM], nextConfig);

```

### Update Lerna JS Scripts

We need to update our root `package.json` scripts to handle our new Next JS application.

Let's add our new script:

```
"package:<<APP NAME>>": "lerna run --scope <<APP NAME>> --stream dev",
"serve:<<APP NAME>>": "lerna run --scope <<APP NAME>> --stream start",
```

**Please note:** Don't forget to replace `<<APP NAME>>`


### Install Dependencies and Generate TypeScript Config

Re-run our bootstrap script in the root of our project to install dependencies for our new package.

When we run our `start` script for the first time, Next JS will detect we are using TypeScript and create the following files for us in our new package directory: `tsconfig.json` & `next-env.d.ts`.

Run

`cd - && npm run bootstrap && npm run start`

**Please note:** You might get a warning about your css imports. Ignore them because we are going to fix that in the next step.


### Tweak our TypeScript Config

Stop your terminal from running

Open `tsconfig.json` and set `baseUrl` to `.` in the `compilerOptions` object.

```
"compilerOptions": {
    // ...other options here
    "baseUrl": "."
```

### Configure our custom server

We need to build a custom server so that we can deploy our website as a normal Node Express Web Application.

Run

`cd packages/<<APP NAME>> && mkdir server && touch server/index.ts`

```
import express, { Request, Response } from 'express';
import next from 'next';
import fs from 'fs';
import os from 'os';
import https from 'https';
import logger from './../utils/logger';
import helmet from 'helmet';

const port = process.env.PORT || <<PORT NUMBER>>;
const dev = process.env.NODE_ENV !== 'production';
const app = next({ dev });
const handle = app.getRequestHandler();

app
  .prepare()
  .then(() => {
    const server = express();

    server.use(helmet({
      contentSecurityPolicy: false,
      crossOriginEmbedderPolicy: false,
      frameguard: {
        action: 'sameorigin'
      }
    }));

    server.all('*', (req: Request, res: Response) => {
      return handle(req, res);
    });

    const homeDir = os.homedir();
    const certDir = `${homeDir}/.consumer-certs`;

    if (fs.existsSync(certDir)) {
      const key = fs.readFileSync(`${certDir}/consumer.key`);
      const cert = fs.readFileSync(`${certDir}/consumer.crt`);
      const httpsOptions = {
        key,
        cert
      };

      https
        .createServer(httpsOptions, server)
        .listen(port, () => {
          logger.info(`App running in HTTPS mode on Port: ${port}`);
        })
        .on('error', err => {
          logger.info(`Error: ${err}`);
        });
    }
    else {
      server
        .listen(port, () => {
          logger.info(`App running in HTTP mode on Port:${port}`);
        })
        .on('error', err => {
          logger.info(`Error: ${err}`);
        });
    }
  })
  .catch((err) => console.error(err));
```

**IMPORTANT** Please update the port number to match the port you assigned earlier in your `package.json` file

### Config TypeScript for our Custom Server

We will need a seperate `tsconfig` for our server file

`touch tsconfig.server.json`

```
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "module": "commonjs",
    "outDir": "dist",
    "noEmit": false
  },
  "include": ["server"]
}
```

**Please note** We are only extending our tsconfig with some additional options to handle our custom server (express app).

### Update our Scripts to run our Custom Server

Now that we are using a custom server in development and production, we will need to remove the standard Next JS Scripts from our packages `package.json` file.

```
"scripts": {
  "dev": "ts-node --project tsconfig.server.json server/index.ts",
  "build:server": "tsc --project tsconfig.server.json",
  "build:next": "next build",
  "build": "npm run build:next && npm run build:server",
  "start": "node dist/index.js"
},
```

**Please note:** You should remove the standard Next JS start and build scripts we added earlier. We used them for generating our TypeScript config.


### Run the application

Return to the project root directory and run your start script.

`cd - && npm run start`

Your website should be running at:

`http://localhost:<<APP PORT>>`
