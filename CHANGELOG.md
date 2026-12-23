# @wc-toolkit/react-wrappers

## 1.2.14

### Patch Changes

- a0ec6d7: Move `@wc-toolkit/cem-generator` from `dependencies` to an optional peer dependency (`^1.0.0`). The generator plugin only uses the generator's types, so projects now use their own generator instead of a second, older copy.

## 1.2.13

### Patch Changes

- 75b10c3: Avoid mutating input manifests and generate CSS-only wrappers without importing runtime modules; quote CSS-only bare union values in emitted types.

## 1.2.12

### Patch Changes

- 8ddddb1: Support generating valid React wrappers and type definitions from CSS-only custom element declarations in a Custom Elements Manifest.

## 1.2.11

### Patch Changes

- 432bf0b: Keep React wrapper metadata out of the source Custom Elements Manifest.

## 1.2.10

### Patch Changes

- bf12904: Apply configured attribute mappings to generated property identifiers so reserved attributes produce valid React wrapper code.

## 1.2.9

### Patch Changes

- f3e8d75: Use the resolved CEM module path by default when generating React wrapper imports.

## 1.2.8

### Patch Changes

- a2dec2c: Add a `cem-generator` plugin for generating React wrappers from the finalized CEM.

## 1.2.7

### Patch Changes

- d468aa7: Fix the generated `.d.ts` for strongly typed events whose detail is a named type (e.g. `CustomEvent<MyDetail>`). The event handler now references the declared per-event alias instead of that alias concatenated onto the base event type, and the detail type is imported alongside the element so the alias resolves. A single named detail is recovered and imported; unions, nested generics, arrays and namespaced details have no single importable name and are left as-is. Events with a bare `CustomEvent`/`Event` type, and components without typed event details, are unaffected.

## 1.2.6

### Patch Changes

- 523b66b: Fixed generated React wrappers so `className` is forwarded to the host `class`
  attribute before a custom element is registered, and add coverage for the
  generated output.

## 1.2.5

### Patch Changes

- fb4ed4b: Added logic to prevent duplicate props from being added

## 1.2.4

### Patch Changes

- fe2f9f0: Added additional HTML prop types to prevent type errors

## 1.2.3

### Patch Changes

- af30010: Fixed attribute mapping for `for` to `htmlFor` prop

## 1.2.2

### Patch Changes

- 34f2302: Fixed mapping `for` property to `htmlFor`

## 1.2.1

### Patch Changes

- 16fd791: Added `Element` to strongly typed event names to prevent collisions with other event names

## 1.2.0

### Minor Changes

- ff21217: Updated event typing to strongly type the `target` for any event type

### Patch Changes

- ff21217: Fixed issue where there are events with missing names

## 1.1.1

### Patch Changes

- 2fb2394: Fixed `ref` declaration to prevent it from being `undefined`

## 1.1.0

### Minor Changes

- dfdcf99: Added logic to handle event types that extend the `Event` class

### Patch Changes

- dfdcf99: Fixed missing `ref` prop
- dfdcf99: Added check to add type in case event was incorrectly typed with the `event.detail` type

## 1.0.0

### Major Changes

- 4eec6f3: Initial commit
