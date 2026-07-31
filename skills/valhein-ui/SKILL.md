---
name: valhein-ui
description: Standard architecture guidelines and component specifications for an AI agent to build React applications using the Valhein UI library.
---

# Valhein UI

Use this skill when the current workspace is an application that consumes Valhein as a UI library. The goal is to build app UI with Valhein's public package API, not to inspect or change Valhein source code.

## Living Reference

The canonical usage examples live in the Valhein repo at `src/example/pages/`. Each file is a focused, self-contained demo of one component with real interaction states. When in doubt about a component's API or composition pattern, read the matching `*Example.tsx` file first. The examples are authoritative — they are the same code the library runs against.

Key example files by area:

| Area | Files to read |
| --- | --- |
| Shell layout | `AppShellExample.tsx`, `TopBarExample.tsx`, `BottomBarExample.tsx`, `ScreenExample.tsx` |
| Cards and lists | `CardExample.tsx`, `ListExample.tsx`, `SectionHeaderExample.tsx` |
| Forms | `InputExample.tsx`, `FormFieldExample.tsx`, `CheckboxExample.tsx`, `SelectExample.tsx` |
| Dialogs and overlays | `DialogExample.tsx`, `SheetExample.tsx`, `PanelExample.tsx`, `ChoiceDialogExample.tsx` |
| Navigation | `TabsExample.tsx`, `MenuExample.tsx` |
| Feedback | `ToastExample.tsx`, `AlertExample.tsx`, `ProgressExample.tsx`, `SkeletonExample.tsx` |
| Settings pattern | `SettingsExample.tsx` — shows RadioGroup, Switch, Accordion, and Menu together |

## Operating Posture

Treat Valhein like an external design-system package. Prefer shipped components and package-root exports over custom one-off UI. Keep changes small, app-specific, and aligned with the consuming app's framework, routing, state management, CSS strategy, and test conventions.

If a Valhein component is missing an API needed by the app, do not patch Valhein from the consumer app task. Build the smallest app-local wrapper or adapter that solves the screen, then mention the library API gap in the final response.

## First Context To Gather

Before writing code:

- Inspect the app's package manager, React version, build tool, routing, and test setup.
- Check whether `valhein` is already installed or linked.
- Check how the app imports global CSS.
- Read the target screen/component and nearby UI patterns.
- Read existing app conventions for forms, navigation, icons, toasts, dialogs, and layout before introducing Valhein.
- Identify the app's verification commands from `package.json`, repo docs, or CI config.

Do not read from or modify the Valhein source repository for a consumer-app task unless the user explicitly switches the task to library development.

## Install And Import Contract

Valhein consumers import components from the package root and import the stylesheet once from the package stylesheet export:

```ts
import { Button } from 'valhein'
import 'valhein/style.css'
```

Required peer dependencies are supplied by the consuming app:

- `react`
- `react-dom`
- `@base-ui/react`
- `@phosphor-icons/react`

Do not import Valhein internals:

```ts
// Bad
import { Button } from 'valhein/src/components/Button'
import { Button } from 'valhein/dist-lib'
import { PressRipple } from 'valhein'

// Good
import { Button } from 'valhein'
```

Public API is the `valhein` package root plus `valhein/style.css`.

## Package Setup

First inspect the consuming app's `package.json` and lockfile. Use its existing package manager.

If `valhein` is already present, do not reinstall it. If it is missing and the install source is unclear, ask one short question instead of guessing whether to use an npm registry, local file path, tarball, Git URL, or workspace link.

Useful checks:

- `package.json` contains `valhein`.
- `package.json` contains compatible `react` and `react-dom` versions.
- `package.json` contains `@base-ui/react` and `@phosphor-icons/react` or the package manager can resolve them as peers.
- The app has exactly one root import of `valhein/style.css`.

## Global Stylesheet Placement

Import `valhein/style.css` once near the app root. Match the app framework:

- Vite or plain React SPA: import in `src/main.tsx`, `src/main.jsx`, or the root app entry that already imports global CSS.
- Next.js App Router: import in `app/layout.tsx` or the root layout file.
- Next.js Pages Router: import in `pages/_app.tsx`.
- Remix or React Router framework apps: import in the root client entry or root route according to the app's existing global CSS pattern.
- Component libraries or Storybook-only consumers: import in the preview/setup file that loads global CSS.

Do not import `valhein/style.css` in many leaf components. Duplicate global imports make ownership unclear and can affect bundle order.

## Public Components Map

Use these public package-root exports when composing app UI:

| Area | Components |
| --- | --- |
| Mobile shell | `AppShell`, `Screen`, `TopBar`, `BottomBar` |
| Navigation | `Tabs`, `Menu`, `Panel`, `PanelClose` |
| Actions | `Button`, `IconButton`, `Chip` |
| Forms | `Input`, `Textarea`, `FormField`, `SearchBar`, `Select`, `DatePicker`, `FileUpload`, `Checkbox`, `CheckboxGroup`, `Switch`, `Slider`, `RadioGroup`, `RadioItem`, `ChoiceDialog`, `Stepper` |
| Feedback | `Alert`, `Dialog`, `DialogClose`, `ToastProvider`, `useToast`, `Progress`, `Spinner`, `Skeleton`, `SkeletonRow`, `EmptyState`, `Sheet` |
| Display and layout | `Card`, `CardHeader`, `CardBody`, `CardFooter`, `List`, `ListItem`, `Avatar`, `Badge`, `Divider`, `SectionHeader`, `Accordion` |

## Layout Defaults

For mobile-app screens, prefer Valhein's shell primitives:

- `AppShell` owns the fixed `100dvh` mobile frame.
- `Screen` owns scrolling and safe-area padding for overlay chrome.
- `TopBar` provides fixed top app chrome; use `left`, `center`, and `right` slots for normal bars, and `content` for full-width modes like search.
- `BottomBar` and `Tabs` provide mobile navigation patterns.

Build screens mobile-first. Avoid desktop-first wrappers that fight `AppShell` and `Screen`.

Typical mobile app frame:

```tsx
import { useState } from 'react'
import { AppShell, BottomBar, Screen, ToastProvider, TopBar } from 'valhein'

export function MobileApp() {
  const [activeTab, setActiveTab] = useState('home')

  return (
    <ToastProvider>
      <AppShell>
        <TopBar center="Home" />
        <Screen>
          <main>{/* app screen content */}</main>
        </Screen>
        <BottomBar
          value={activeTab}
          onValueChange={setActiveTab}
          items={[
            { value: 'home', label: 'Home' },
            { value: 'settings', label: 'Settings' },
          ]}
        />
      </AppShell>
    </ToastProvider>
  )
}
```

For route-based apps, map `BottomBar.value` to the current route and `onValueChange` to the router's navigation function. Do not store duplicate navigation state if the router can be the source of truth.

## Component Selection

Prefer existing Valhein components before creating app-local UI:

- Actions: `Button`, `IconButton`, `Chip`, `Menu`
- Forms: `Input`, `Textarea`, `FormField`, `SearchBar`, `Select`, `DatePicker`, `FileUpload`, `Checkbox`, `CheckboxGroup`, `Switch`, `Slider`, `RadioGroup`, `RadioItem`, `ChoiceDialog`, `Stepper`
- Feedback: `Alert`, `Dialog`, `DialogClose`, `ToastProvider`, `useToast`, `Progress`, `Spinner`, `Skeleton`, `SkeletonRow`, `EmptyState`, `Sheet`
- Layout and data display: `AppShell`, `Screen`, `TopBar`, `BottomBar`, `Tabs`, `Card`, `CardHeader`, `CardBody`, `CardFooter`, `List`, `ListItem`, `Avatar`, `Badge`, `Divider`, `SectionHeader`, `Accordion`, `Panel`

If no component fits, add the smallest app-local wrapper needed. Keep app-specific data fetching, routing, form state, and business logic outside Valhein primitives.

## Common Recipes

### Input With Built-in Label And Validation

`Input` and `Textarea` accept `label`, `error`, and `required` directly. Use `FormField` only when sharing a label across multiple controls or when the input doesn't have its own label prop (e.g. `Select`, `DatePicker`).

```tsx
import { Input, Textarea } from 'valhein'

export function ContactForm() {
  return (
    <>
      <Input
        label="Name"
        placeholder="Ada Lovelace"
        required
        value={name}
        error={nameError}
        onChange={(e) => setName(e.target.value)}
      />
      <Textarea
        label="Notes"
        placeholder="Write a short note"
        value={notes}
        onChange={(e) => setNotes(e.target.value)}
      />
    </>
  )
}
```

### Form Field (Shared Label Wrapper)

Use `FormField` to wrap controls that don't have a built-in label, or to apply a consistent label/description/error wrapper around a custom input group.

```tsx
import { FormField, Input } from 'valhein'

export function ProfileNameField() {
  return (
    <FormField label="Name" htmlFor="profile-name" description="Shown on your public profile.">
      <Input id="profile-name" name="name" placeholder="Ada Lovelace" />
    </FormField>
  )
}
```

### Search In Top Bar

Use `TopBar content` for full-width modes like search. It replaces `left`, `center`, and `right`.

```tsx
import { SearchBar, TopBar } from 'valhein'

export function SearchHeader({ query, setQuery }: { query: string; setQuery: (value: string) => void }) {
  return (
    <TopBar
      content={
        <SearchBar
          aria-label="Search"
          placeholder="Search"
          value={query}
          onValueChange={setQuery}
        />
      }
    />
  )
}
```

### Dialog Confirmation

Use `Dialog variant="alert"` for destructive confirmations. Use footer actions and `DialogClose`; do not add a top-right X by default.

```tsx
import { Button, Dialog, DialogClose } from 'valhein'

export function DeleteDialog({ onDelete }: { onDelete: () => void }) {
  return (
    <Dialog
      variant="alert"
      trigger={<Button variant="ghost">Delete</Button>}
      title="Delete item?"
      description="This action cannot be undone."
      footer={(
        <>
          <DialogClose><Button variant="ghost">Cancel</Button></DialogClose>
          <DialogClose><Button onClick={onDelete}>Delete</Button></DialogClose>
        </>
      )}
    />
  )
}
```

### Menu With Separator And Destructive Action

`Menu items` accepts `{ label }` for regular items, `{ type: 'separator' }` for dividers, and `{ label, destructive: true }` for danger actions.

```tsx
import { DotsThreeIcon } from '@phosphor-icons/react'
import { IconButton, Menu } from 'valhein'

export function OverflowMenu() {
  return (
    <Menu
      trigger={
        <IconButton label="More" variant="raised">
          <DotsThreeIcon aria-hidden="true" size={22} weight="bold" />
        </IconButton>
      }
      items={[
        { label: 'New item' },
        { label: 'Share' },
        { type: 'separator' },
        { label: 'Archive', destructive: true },
      ]}
    />
  )
}
```

### Toasts

Place `ToastProvider` once around the app shell or route tree. Use `useToast()` from components that need to enqueue feedback.

```tsx
import { Button, ToastProvider, useToast } from 'valhein'

function SaveButton() {
  const toast = useToast()

  return (
    <Button
      onClick={() => {
        toast.add({ title: 'Saved', description: 'Your changes were saved.' })
      }}
    >
      Save
    </Button>
  )
}

export function AppRoot() {
  return (
    <ToastProvider>
      <SaveButton />
    </ToastProvider>
  )
}
```

### Panel (Side Drawer)

`Panel` opens as a side drawer. Use `side="left"` (default) for navigation menus and `side="right"` for contextual tools. Use `PanelClose` to close from within the panel body or footer.

```tsx
import { Button, List, ListItem, Panel, PanelClose } from 'valhein'

export function AppMenu() {
  return (
    <Panel
      title="App menu"
      trigger={<Button variant="secondary">Open menu</Button>}
      footer={<PanelClose><Button variant="secondary">Done</Button></PanelClose>}
    >
      <List>
        <ListItem title="Home" description="Return to the overview" />
        <ListItem title="Settings" description="Theme and preferences" />
      </List>
    </Panel>
  )
}
```

### Lists And Cards

Use `Card` for grouped surfaces and `List` / `ListItem` for rows. Prefer these over ad hoc bordered divs. `Card` composes with `CardHeader`, `CardBody`, and `CardFooter` for structured content. Use `compact` for stat tiles.

```tsx
import { Badge, Card, CardBody, CardFooter, CardHeader, List, ListItem } from 'valhein'

export function AccountCard() {
  return (
    <Card>
      <CardHeader title="Account" description="Profile and billing" action={<Badge variant="solid">Pro</Badge>} />
      <CardBody>
        <List>
          <ListItem title="Plan" description="Current subscription" trailing={<Badge>Pro</Badge>} />
          <ListItem title="Billing" description="Manage invoices" />
        </List>
      </CardBody>
      <CardFooter>
        <Button variant="secondary">Manage</Button>
      </CardFooter>
    </Card>
  )
}
```

### Settings Pattern

Combine `RadioGroup` + `RadioItem` for theme/accent pickers, `Switch` inline in `ListItem trailing` for toggles, and `Accordion` for secondary disclosures. See `SettingsExample.tsx` for the full composition.

```tsx
import { List, ListItem, RadioGroup, RadioItem, Switch } from 'valhein'

export function AppearanceSettings() {
  return (
    <>
      <List>
        <ListItem
          title="Notifications"
          trailing={<Switch defaultChecked aria-label="Toggle notifications" />}
        />
      </List>
      <RadioGroup ariaLabel="Theme" name="theme" value={theme} onValueChange={setTheme}>
        <RadioItem label="Light" value="light" />
        <RadioItem label="Dark" value="dark" />
        <RadioItem label="System" value="system" />
      </RadioGroup>
    </>
  )
}
```

## Theming And Accents

Valhein uses CSS custom properties from `valhein/style.css`. Consumer apps can set root data attributes to switch theme and accent.

```ts
document.documentElement.dataset.theme = 'dark'
document.documentElement.dataset.accent = 'blue'
```

Supported theme values:

- `light`
- `dark`

Supported accent values:

- `standard`
- `blue`
- `orange`
- `green`
- `purple`

If the app supports a system theme, resolve it in app code and write `light` or `dark` to `document.documentElement.dataset.theme`. Avoid putting theme state inside Valhein components.

## Next.js And Server Components

Valhein components are React UI components. In Next.js App Router projects, keep the global stylesheet import in `app/layout.tsx`, then render interactive Valhein usage from client components when the screen uses handlers, browser state, `useToast`, dialogs, menus, sheets, tabs, or form controls.

If the app root is a Server Component, place providers such as `ToastProvider` in a small client `Providers` wrapper and render that wrapper from the layout.

```tsx
'use client'

import { Button, useToast } from 'valhein'

export function SaveAction() {
  const toast = useToast()

  return <Button onClick={() => toast.add({ title: 'Saved' })}>Save</Button>
}
```

Do not put event handlers directly in a Server Component. Create a small client wrapper for the interactive part and keep data loading in the Server Component when possible.

## Styling Rules For Consumer Apps

- Import `valhein/style.css` once near the app root.
- Prefer Valhein CSS variables and theme attributes over hard-coded colors.
- Keep UI monochrome, token-based, and mobile-app oriented unless the consuming app's product direction clearly differs.
- Do not reach into Valhein CSS Module class names; they are implementation details.
- Override via composition, props, app-level containers, or documented CSS variables rather than fragile selectors.
- Avoid ad hoc glass, blur, gradients, decorative color systems, and desktop-first spacing that clash with Valhein's visual language.
- Do not use `!important` to fight Valhein styles unless there is a narrow integration bug and no better containment option.

## Accessibility And Behavior

Valhein wraps Base UI where behavior and accessibility matter. When consuming components:

- Pass accessible labels for icon-only actions and search inputs.
- Use `Dialog` footers and `DialogClose` for dismissal actions; do not assume a top-right close button.
- Use `Dialog variant="alert"` for alert confirmations.
- Treat `Select`, `DatePicker`, and `FileUpload` as native-control based components with Valhein styling.
- Preserve focus management and keyboard behavior; avoid wrapping triggers in extra interactive elements.
- For `Menu`, `Dialog`, `ChoiceDialog`, `Sheet`, and `Panel`, pass real React elements as triggers when the API expects a trigger element.
- Do not hide labels with empty strings. Use accessible names and visible labels where the screen needs them.

## Icons

Valhein uses Phosphor Icons in its demos and built-in glyphs. In consumer apps, import icons from `@phosphor-icons/react` and mark decorative icons with `aria-hidden="true"`.

```tsx
import { GearSixIcon } from '@phosphor-icons/react'
import { IconButton } from 'valhein'

export function SettingsButton() {
  return (
    <IconButton label="Open settings">
      <GearSixIcon aria-hidden="true" size={21} />
    </IconButton>
  )
}
```

## Migration Workflow

When moving an existing app screen to Valhein:

1. Import `valhein/style.css` once at the app root if missing.
2. Replace outer layout first with `AppShell`, `TopBar`, `Screen`, and `BottomBar` when the screen is mobile-shell shaped.
3. Replace primitive controls next: buttons, inputs, icon buttons, cards, lists, dialogs, and toasts.
4. Keep data fetching, form validation, router state, and business logic unchanged unless the user asked for behavior changes.
5. Remove obsolete app-local CSS only after the Valhein replacement is wired and verified.
6. Run focused verification after each meaningful slice when the app has tests or typecheck commands.

## Implementation Workflow

1. Identify the app screen and the Valhein components that map to the existing UI.
2. Read the matching `*Example.tsx` files in `src/example/pages/` to understand the real props and composition patterns.
3. Import `valhein/style.css` once if the app has not already done it.
4. Replace or build UI in the smallest coherent slice while preserving app state and routing behavior.
5. Keep app-specific layout and data wiring outside Valhein components.
6. Run the app's focused tests, typecheck, lint, or build commands according to the consuming app's conventions.

## Verification Commands

Do not run Valhein repo commands for a consumer-app task. Use the consuming app's own scripts.

Common verification pattern:

- Focused test for the changed screen/component if one exists.
- Typecheck command if the app has one.
- Lint command if the app has one.
- Build command when changing imports, global CSS, routing shell, or framework entry files.
- Manual mobile viewport check when changing `AppShell`, `Screen`, `TopBar`, or `BottomBar` composition.

If the app has no verification scripts, report that clearly and still inspect the changed files for TypeScript/import mistakes.

## Verification Checklist

- The app imports Valhein components from `valhein`, not internal paths.
- `valhein/style.css` is imported once.
- Required peer dependencies are present.
- Icon-only controls have labels.
- Mobile layout works inside the app's viewport constraints.
- No Valhein internal CSS Module selectors are targeted.
- Theme and accent are set through root data attributes when needed.
- App state, routing, form validation, and data loading behavior are preserved.
- The app's relevant verification command exits 0.
