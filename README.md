<img width="100%" src="https://github.com/Flagsmith/flagsmith/raw/main/static-files/hero.png"/>

# Flagsmith Javascript Client

[![npm version](https://badge.fury.io/js/@flagsmith/flagsmith.svg)](https://badge.fury.io/js/@flagsmith/flagsmith)
[![](https://data.jsdelivr.com/v1/package/npm/@flagsmith/flagsmith/badge)](https://www.jsdelivr.com/package/npm/@flagsmith/flagsmith)

The SDK clients for web and React Native for [https://www.flagsmith.com/](https://www.flagsmith.com/). Flagsmith allows you to manage feature flags and remote config across multiple projects, environments and organisations.

## Packages

| Package | Description |
|---------|-------------|
| [@flagsmith/flagsmith](https://www.npmjs.com/package/@flagsmith/flagsmith) | Web and SSR SDK |
| [@flagsmith/react-native](https://www.npmjs.com/package/@flagsmith/react-native) | React Native SDK |

## Installation

```bash
# For web/SSR
npm install @flagsmith/flagsmith

# For React Native
npm install @flagsmith/react-native
```

## Adding to your project

For full documentation visit [https://docs.flagsmith.com/clients/javascript/](https://docs.flagsmith.com/clients/javascript/)

### Next.js Pages Router / SSR: `options` is required with `serverState`

When server-rendering (for example with the Next.js Pages Router), pass
the state fetched on the server to `FlagsmithProvider` via the
`serverState` prop **and** pass the `options` prop:

```tsx
<FlagsmithProvider
    flagsmith={flagsmith}
    serverState={serverState}
    options={{ preventFetch: true }}
>
    <Component {...pageProps} />
</FlagsmithProvider>
```

`serverState` on its own only hydrates the provider with the flags
fetched on the server — it does not initialise the client.
`FlagsmithProvider` only calls `flagsmith.init()` when `options` is
provided, so without `options` (and without calling `flagsmith.init()`
yourself before rendering) the client is never initialised and
`useFlagsmithLoading()` can stay in its loading state
(`isLoading: true`) even though the server-rendered flags are already
available.

`preventFetch: true` tells `init()` to use the hydrated
`serverState` without making an additional client-side request for
flags. If you do want the client to fetch fresh flags after hydration,
still pass `options` (including your `environmentID`) and omit
`preventFetch`:

```tsx
<FlagsmithProvider
    flagsmith={flagsmith}
    serverState={serverState}
    options={{ environmentID: 'YOUR_ENVIRONMENT_ID' }}
>
    <Component {...pageProps} />
</FlagsmithProvider>
```

## Contributing

Please read [CONTRIBUTING.md](https://gist.github.com/kyle-ssg/c36a03aebe492e45cbd3eefb21cb0486) for details on our code of conduct, and the process for submitting pull requests to us.

### Development

1. Install Node >= v14.4
1. Clone the repo
1. Install dependencies: `npm install`
1. Generate files: `npm run build`
1. Make your code changes
1. Ensure the project builds with `npm run build` and all tests are passing with `npm run test` before submitting a pull request

## Getting Help

If you encounter a bug or feature request we would like to hear about it. Before you submit an issue please search existing issues in order to prevent duplicates. 

## Get in touch

If you have any questions about our projects you can email <a href="mailto:support@flagsmith.com">support@flagsmith.com</a>.

## Useful links

[Website](https://www.flagsmith.com/)

[Documentation](https://docs.flagsmith.com/)
