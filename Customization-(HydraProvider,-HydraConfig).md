One of Hydra's core features is deep customization. I often want to utilize the same underlying markup/logic/behavior of a component, but most projects demand completely different styles. I'd normally recreate everything over and over, but with Hydra, I can use the same API and swap out styles with ease.

This page details the methods of customization that Hydra offers.

## Global customization

Customization on the per-component basis is largely an implementation detail. What you really want for most projects is end-to-end control; that's why Hydra's global customization offers.

Hydra exports a component—`HydraProvider`—which manages the global configuration object (via React Context). Hydra's internal components subscribe to this state to alter their behavior based on the configuration you provide.

The most obvious use of such an implementation is the ability to declare global defaults for all components. Let's import the `HydraProvider` and give Hydra some defaults to work with:

### The `HydraProvider`

```tsx
import { HydraProvider, HydraConfig } from "@xplato/hydra"

const hydraConfig: HydraConfig = {
  defaultProps: {
    // ...
  }
}

const App = () => {
  return (
    <HydraProvider config={hydraConfig}>
      <YourApp />
    </HydraProvider>
  )
}
```

Now that you've seen how to set it up, let's dig into the `HydraConfig` object.

### `HydraConfig`

**Note:** Right now, Hydra only has the `defaultProps` object, which I'll explain below. More options will almost certainly be added in the near future.

Here's what the `interface` looks like:

```ts
interface HydraConfig {
  defaultProps: DefaultProps
}
```

#### `DefaultProps`

The `defaultProps` object maps component names (capitalized) to `Partial<ComponentProps>`. This allows you to define a set of default props that all instances will inherit from by default. The order of inheritance of properties is as follows:

Properties declared directly on the component -> Defaults specified in `HydraConfig` -> The [default properties](https://github.com/xplato/hydra/blob/main/packages/react/hydra/default.ts) Hydra uses internally.

`defaultProps` is an incredibly powerful feature for customization:

```ts
const hydraConfig: HydraConfig = {
  defaultProps: {

    // What if you need to have an analytics event fire for all buttons?
    // Tedious in other frameworks/on your own; easy with Hydra:
    Button: {
      // onClick events are handled individually; this does not overwrite
      // any onClick events you set on individual components.
      onClick: (ev: MouseEvent) => {
        analytics.fireEvent(ev.target.getAttribute("data-analytics-id"))
      },
      
      // Properties are applied manually on components, not spread; if you
      // want to add additional arbitrary properties, specify them in `extras`
      extras: {
        "data-analytics-id": generateButtonAnalyticsIDFrom(someData)
      }
    },
  }
}
```

Every component can be altered from `hydraConfig`, and every one of their props can be defined in `defaultProps`, as well as additional ones via `extras`.