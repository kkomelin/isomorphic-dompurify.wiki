# Workaround: `ERR_REQUIRE_ESM` on Vercel / Netlify / AWS Lambda

If your deployment crashes at startup with something like:

```
Error [ERR_REQUIRE_ESM]: require() of ES Module
  .../node_modules/.../parse5/dist/index.js (or @exodus/bytes, html-encoding-sniffer)
  ... not supported.
```

...this is **not** a bug in your code or, strictly, in this library. It is a platform
configuration issue. This page explains why and how to fix it.

## Why it happens

Running DOMPurify on the server needs a DOM, which this library provides via
[jsdom](https://github.com/jsdom/jsdom). Modern jsdom depends on ESM-only packages
(`parse5@8`, `@exodus/bytes`, `html-encoding-sniffer@6`). Loading them through CommonJS
`require()` only works when Node's **`require(ESM)`** interop is enabled.

`require(ESM)` has been **on by default and stable since Node 20.19 / 22.12**. On a standard
Node runtime it just works. But some serverless platforms ship a Node build with it
**disabled**, and then any `require()` that reaches an ESM-only module throws
`ERR_REQUIRE_ESM`.

This is a [documented AWS Lambda limitation](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html#nodejs-experimental-features).
Vercel and Netlify functions run on AWS Lambda, so they inherit it.

## Fix: re-enable `require(ESM)` via `NODE_OPTIONS`

Set the Node flag that re-enables the interop as an environment variable in your deployment.

```
NODE_OPTIONS=--experimental-require-module
```

> On newer Node builds the feature is no longer experimental; if the flag above is rejected,
> the equivalent is simply **not** passing `--no-experimental-require-module`. Check your
> platform's Node version and its flag name.

This is confirmed working on **Netlify** (see issue #394): setting the AWS-documented flag in
`NODE_OPTIONS` resolved the crash.

### Vercel

Add an environment variable for the relevant environments:

- Project → Settings → Environment Variables → add `NODE_OPTIONS` = `--experimental-require-module`.
- Redeploy.

Also make sure your function uses a Node version where `require(esm)` exists (Node 20.19+ /
22.12+). Set the runtime version in Project Settings or `package.json` `engines`.

### Netlify

```toml
# netlify.toml
[functions.environment]
  NODE_OPTIONS = "--experimental-require-module"
```

Or set `NODE_OPTIONS` under Site settings → Environment variables. See
[Netlify functions defaults](https://docs.netlify.com/build/functions/overview/#default-deployment-options).

### AWS Lambda (direct)

Add the environment variable `NODE_OPTIONS=--experimental-require-module` to the function
configuration, and use a Lambda runtime on a supported Node version.

## If you cannot change platform config

As a last resort you can pin jsdom (and `parse5`) down to CJS-compatible versions via your
package manager's overrides:

```jsonc
// package.json (pnpm)
"pnpm": {
  "overrides": {
    "jsdom": "25.0.1",
    "jsdom>parse5": "7.3.0"
  }
}
```

```jsonc
// package.json (npm / yarn)
"overrides": {            // npm
  "jsdom": "25.0.1"
},
"resolutions": {          // yarn
  "jsdom": "25.0.1"
}
```

> ⚠️ **Security caveat.** DOMPurify
> [strongly recommends always running the latest jsdom](https://github.com/cure53/DOMPurify#running-dompurify-on-the-server):
> older jsdom versions have known vulnerabilities that can lead to XSS *even when DOMPurify
> behaves correctly*. Treat pinning as a temporary stopgap, and prefer the `NODE_OPTIONS`
> fix above.

## What not to do

- **Do not** swap jsdom for `happy-dom` — DOMPurify's docs explicitly state it
  [is not safe and will likely lead to XSS](https://github.com/cure53/DOMPurify#running-dompurify-on-the-server).
- `linkedom` and other lightweight DOMs are unverified with DOMPurify; the server-side DOM is
  part of your trusted computing base, so don't substitute one without a security review.

## References

- Issue: https://github.com/kkomelin/isomorphic-dompurify/issues/394
- Node: [Loading ECMAScript modules using require()](https://nodejs.org/api/modules.html#loading-ecmascript-modules-using-require)
- AWS Lambda: [Node.js experimental features](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html#nodejs-experimental-features)
- DOMPurify: [Running DOMPurify on the server](https://github.com/cure53/DOMPurify#running-dompurify-on-the-server)
