The generated .d.ts file contains various tags on generated symbols.
If a parent symbol has the same tags, these aren't emitted—it's implied that e.g., a parent deprecated symbol has deprecated children.

| Tag | Description |
| --- | ----------- |
| `@since <since>` | The Chrome stable release this API is available from |
| `@deprecated <description>` | If this API is marked deprecated, with an optional string explanation |
| `@chrome-deprecated-since <version>` | What stable release this API was deprecated at |
| `@chrome-permission <permission>` | The permission required in the extension's manifest |
| `@chrome-manifest <key>` | The manifest key required for this API to appear |
| `@chrome-channel <channel>`<br />`@beta`<br />`@alpha` | Used to describe the channel this API is supported in (if not stable, the default) |
| `@chrome-platform-apps` | This API is only supported in the deprecated Platform Apps APIs |
| `@chrome-disallow-service-workers` | This API is _not_ available in MV3+ Service Workers, only in foreground pages |
| `@chrome-max-manifest <version>`<br />`@chrome-min-manifest <version>` | Manifest Version requirements for this API |
| `@chrome-enum <name> <description>` | This documents enum types which otherwise cannot be annotated, see below |
| `@chrome-returns-extra <tag> <rest>` | See below |

## Enum Descriptions

TypeScript doesn't really provide a great way to annotate string enums, which are used heavily throughout the Chrome source code, e.g.,

```ts
export type FooType = "value" | "another_value" | "etc";
```

We annotate these with extra values which are picked up by the developer.chrome.com repo:

```ts
/**
 * @chrome-enum "value" Description for value
 * @chrome-enum "another_value" Different description
 * @chrome-enum "etc" Description for etc
 */
export type FooType = "value" | "another_value" | "etc";
```

Support for this in TypeDoc is [requested here](https://github.com/TypeStrong/typedoc/issues/1710), but we use this workaround for now.

## Returns Extra

Returns nodes in TypeScript aren't proper definitions, and don't actually support @-tags by default.
We hack in support here, again for the developer.chrome.com site, by adding a special tag `@chrome-returns-extra`, which applies its contents to the return node when we parse it (for deprecated/availability information).

For example, we generate code like this:

```ts
    /**
     * Get a list of GATT services that are included by the given service.
     *
     * @chrome-returns-extra since Chrome 91
     * @param serviceId The instance ID of the GATT service whose included services should be returned.
     */
    export function getIncludedServices(

      serviceId: string,
    ): Promise<Service[]>;
```

&hellip;to indicate that the return `Promise` was added in Chrome 91.