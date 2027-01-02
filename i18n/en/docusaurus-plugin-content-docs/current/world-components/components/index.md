---
sidebar_position: 3
---

# API Reference

A list of components, hooks, and constants provided by `@xrift/world-components`. These can be used from both world and item development (world-only items such as `SpawnPoint` / `DevEnvironment` / `useSpawnPoint` are called out on each entry).

## Components

### BillboardY

A component that makes its children follow the camera by rotating around the Y axis only. drei's `<Billboard>` rotates on all axes, while `BillboardY` rotates only on the Y axis, so "up" is preserved. Ideal for flames, particles, name plates, signboards, and similar objects.

It is also displayed in the correct orientation inside a Mirror (Reflector).

```tsx
import { BillboardY } from '@xrift/world-components'

function NamePlate() {
  return (
    <BillboardY position={[0, 2, 0]}>
      <mesh>
        <planeGeometry args={[2, 0.5]} />
        <meshStandardMaterial color="#333" />
      </mesh>
    </BillboardY>
  )
}
```

#### Props

Accepts the same props as `<group>` (`position`, `rotation`, `scale`, etc.).

:::tip[Use as a hook]
The `useBillboardY` hook applies the Y-axis billboard to any Object3D. See [useBillboardY](#usebillboardy) for details.
:::

---

### DevEnvironment

A component that provides a local development environment. Used in the world template's `dev.tsx`.

:::caution[World-only]
`DevEnvironment` is for local preview when running `npm run dev` in a world development project. Do not use it inside actual world content such as `World.tsx`. It is also not used for item development (the item template uses its own `dev.tsx`).
:::

Import `DevEnvironment` from the separate entry point `@xrift/world-components/dev` (0.75.0 or later; up to 0.74.x it is exported from `@xrift/world-components`). Import `/dev` only from `dev.tsx`, never from `World.tsx` or other code that goes into the production build. This keeps development-only code such as the VR emulator out of your world's production build.

```tsx
import { XRiftProvider } from '@xrift/world-components'
import { DevEnvironment } from '@xrift/world-components/dev'
import { World } from './World'
import xriftConfig from '../xrift.json'

createRoot(rootElement).render(
  <StrictMode>
    <XRiftProvider baseUrl="/">
      <DevEnvironment
        physicsConfig={xriftConfig.world?.physics}
        camera={{ near: xriftConfig.world?.camera?.near, far: xriftConfig.world?.camera?.far }}
      >
        <World />
      </DevEnvironment>
    </XRiftProvider>
  </StrictMode>
)
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | `ReactNode` | - | World content (Required) |
| `camera` | `{ position?: [x, y, z]; fov?: number; near?: number; far?: number }` | `{ fov: 50, near: 0.01, far: 1000 }` | Camera settings |
| `moveSpeed` | `number` | `5.0` | Movement speed |
| `shadows` | `boolean` | `true` | Enable/disable shadows |
| `spawnPosition` | `[x, y, z]` | `[0.11, 1.6, 7.59]` | Spawn position |
| `respawnThreshold` | `number` | `-10` | Y-coordinate threshold for respawn |
| `physicsConfig` | `PhysicsConfig` | - | Physics settings |
| `items` | `Record<string, ComponentType>` | - | Local item components to inject into `<Item itemId>` (itemId → component). Undeclared IDs load the production bundle via the `xriftDev()` proxy |
| `worldStorageKey` | `string` | `'xrift-dev-world-storage'` | localStorage key where World Storage is saved (0.70.0+). Change it to separate worlds developed on the same localhost |

#### CameraConfig

Clipping distances configurable via the `camera` prop. Corresponds to the `world.camera` settings in `xrift.json`.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `near` | `number` | `0.01` | Near clipping distance |
| `far` | `number` | `1000` | Far clipping distance |

#### PhysicsConfig

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `gravity` | `number` | `9.81` | Gravitational acceleration |
| `allowInfiniteJump` | `boolean` | `true` | Allow infinite jumping |
| `respawnThreshold` | `number` | `-10` | Respawn below this height (the `respawnThreshold` prop on `DevEnvironment` takes precedence) |
| `moveSpeed` | `number` | `5` | Walking speed (m/s, 1 to 15; 0.82.0+). The `moveSpeed` prop on `DevEnvironment` takes precedence |

#### Features

- **First-Person Player**: Physics-based WASD movement, jumping, and respawning
- **View Controls**: View manipulation via PointerLockControls
- **Interaction**: Raycasting to INTERACTABLE layer + click interaction
- **Grabbing (Grabbable)**: Raycasting to GRABBABLE layer + following the view and committing
- **Sitting & Driving (Seat / Vehicle)**: Single-player seat system. Aim at a seat and click to sit; WASD becomes drive input while seated, Space to stand up
- **Confirm & text input (0.69.0+)**: `useConfirm` and `TextInput` show the same screens as production (a 3D panel in front of you for confirm in VR; text input leaves VR first)
- **World Storage (0.70.0+)**: `useWorldStorage` values are saved to localStorage and survive reloads. Limits and errors match production
- **Mobile controls (0.71.0+)**: On touch devices (including DevTools device mode), shows the same virtual joystick and buttons (grab / release, interact, jump) as production. Drag on the screen to look around
- **VR (0.67.0+)**: Enter VR with the "🥽 Enter VR" button at the top right (the "VR に入る" button at the bottom up to 0.73.x). On `localhost` an emulator lets you test without a headset. Controls match production (table below). Grabbing with the grip requires 0.68.0+
- **Crosshair UI**: Center-screen crosshair (highlights on hit)
- **Guide UI**: Pointer lock state guidance UI
- **Controls Help UI**: UI displaying control instructions (from 0.74.0, shown at the bottom right for 5 seconds, as in production)
- **Dashboard and debug window (0.74.0+)**: Open the same dashboard as production with the ☰ button at the top right or Esc. Turn on the debug window under the developer settings to show FPS, geometry and texture counts, estimated VRAM, position / movement state, and the room you are in ([`RoomZone`](#roomzone), 0.83.0+) on the left of the screen (the setting survives reloads)
- **Language switch (0.80.0+)**: "言語（Language）" in the dashboard switches the value `useLanguage` returns and the text of the components (survives reloads)
- **Mute switch (0.81.0+)**: "ミュート" (Mute) in the dashboard adds you to or removes you from the list `useMutedUserIds` returns (survives reloads)

#### Controls

| Input | Description |
|-------|-------------|
| Click | Start pointer lock / Interact / Sit on seats |
| WASD / Arrow Keys | Movement (driving while seated) |
| Space / E | Jump (stand up while seated) |
| G | Grab / Place where it is (`Grabbable` targets) |
| Click (while grabbing) | Use the held object (`onUseStart` / `onUseEnd`; does not interact) |
| ESC | Release pointer lock (keeps holding while grabbing). When not locked, opens / closes the dashboard (0.74.0+) |

| VR input | Description |
|----------|-------------|
| Left stick | Movement (driving while seated) |
| Right stick | Turn in 45° steps |
| A | Jump (stand up while seated) |
| Trigger (pinch with hands) | Interact / Sit on seats ("use" on the hand holding an object) |
| Grip | Grab / release to place (0.68.0+) |

:::note[Prerequisites]
Installation of `@react-three/rapier` (`^2.0.0`) is required (optional peerDependency).
:::

---

### EntryLogBoard

Displays a log of user join/leave events in the instance.

```tsx
import { EntryLogBoard } from '@xrift/world-components';

<EntryLogBoard
  position={[3, 1.5, -2]}
  rotation={[0, -0.5, 0]}
  maxEntries={10}
/>
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `stateNamespace` | `string` | - | Instance state key (for multi-board identification) |
| `maxEntries` | `number` | - | Maximum display entries |
| `formatTimestamp` | `(timestampMs: number) => string` | - | Timestamp format function (receives epoch ms) |
| `displayNameFallback` | `string` | - | Fallback when display name is unavailable |
| `labels` | `Partial<Labels>` | - | Customize labels (join, leave) |
| `colors` | `Partial<Colors>` | - | Customize colors (join, leave, background, text) |
| `position` | `[number, number, number]` | `[0, 0, 0]` | Board position |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Board rotation |
| `scale` | `number` | `1` | Overall scale |
| `onJoin` | `(entry: LogEntry) => void` | - | Join event callback |
| `onLeave` | `(entry: LogEntry) => void` | - | Leave event callback |

:::note[Internally Used Hook]
`EntryLogBoard` writes your own join entry locally, syncs logs via `useInstanceState`
with server-clock (`useServerClock`) timestamps, and uses `useInstanceEvent` to receive
`user-left` events.
:::

---

### Grabbable

A wrapper component that declares an object as "grabbable". Like `Interactable`, it makes the wrapped object explicitly opt in. Players can hold the object in their hand, carry it, and place it anywhere.

It puts child meshes on `LAYERS.GRABBABLE` (layer 14). The grabbing foundation (aiming, holding, placing) is handled by the platform. During development, you can test it with the system bundled in `DevEnvironment`.

The platform shares the grabbing and the release position with everyone in the instance (`sync`, `true` by default). Even without state in your world, the object stays where it was released, and people who join later see it in the same place.

```tsx
import { Grabbable } from '@xrift/world-components';

function GrabbableBall() {
  return (
    <Grabbable
      id="ball"
      transform={{ position: { x: 2, y: 0.5, z: -2 }, rotation: { x: 0, y: 0, z: 0 } }}
    >
      {/* Write children in local coordinates (relative to origin) */}
      <mesh>
        <sphereGeometry args={[0.3]} />
        <meshStandardMaterial color="gold" />
      </mesh>
    </Grabbable>
  );
}
```

`transform` is the initial pose. After someone moves the object, the shared position is used, but when your world changes `transform` (for example, a button that puts it back), `transform` is used instead.

The coordinates of `transform` and `onMove` are in the **local space of the parent** where you place the `Grabbable` (the same as a normal `position` prop). Even when nested under a transformed parent group, they are converted to/from world coordinates internally, so the release position never drifts.

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Unique identifier (Required). Used to refer to the same object across everyone in the instance |
| `transform` | `GrabbableTransform` | - | Pose of the object (Required). Specified in the parent's local coordinates and applied to the root group (children are written relative to the origin) |
| `onMove` | `(transform: GrabResultTransform) => void` | - | Receives the new pose when released/committed, in the same parent-local coordinates as `transform`. With `sync={false}`, reflect it in state to update `transform` |
| `sync` | `boolean` | `true` | Whether to share the grabbing and the release position with everyone in the instance. Set `false` for objects that should move only on your own screen |
| `onUseStart` | `(event: GrabUseEvent) => void` | - | Called when "use" is pressed while holding it (fire a gun, swing a stick, start charging, etc.). Called only on the holder's screen |
| `onUseEnd` | `(event: GrabUseEvent) => void` | - | Called when "use" is released. Always called, also when the object is placed or removed mid-press |
| `onGrab` | `(event: GrabHoldEvent) => void` | - | Called when someone picks it up. Runs on everyone's screen, whether you or someone else is holding it |
| `onRelease` | `(event: GrabHoldEvent) => void` | - | Called when it leaves the hand (put down, cancelled, or the holder left). Runs on everyone's screen; when put down, it comes after `onMove` |
| `enabled` | `boolean` | `true` | Whether it is grabbable (`false` to temporarily disable) |
| `children` | `ReactNode` | - | The grabbable object (written in local coordinates, Required) |

:::note[With sync={false}]
For objects with `sync={false}`, other people see neither the grabbing nor the release position. Keep the position in your world's state as before, and update `transform` in `onMove`.

```tsx
const [transform, setTransform] = useState<GrabbableTransform>(INITIAL);

<Grabbable
  id="my-cup"
  sync={false}
  transform={transform}
  onMove={(next) => setTransform((prev) => ({ ...prev, ...next }))}
>
  ...
</Grabbable>
```
:::

#### Using a held object

With `onUseStart` / `onUseEnd`, you can attach any action to the controls while the object is held. You get both the press and the release, so you can build rapid fire or charge-and-release. Interactions don't run while the player holds an object.

```tsx
import { Grabbable, type GrabResultTransform, useInstanceEvent } from '@xrift/world-components';

function Gun() {
  // Show the bullet on other screens too (the sender doesn't receive its own event, so spawn it locally)
  const emitShot = useInstanceEvent<{ from: GrabResultTransform['position'] }>('gun-shot', ({ payload }) => {
    spawnBullet(payload.from);
  });

  return (
    <Grabbable
      id="gun"
      transform={INITIAL}
      onUseStart={({ transform }) => {
        spawnBullet(transform.position);
        emitShot({ from: transform.position });
      }}
    >
      <GunModel />
    </Grabbable>
  );
}
```

- They are called **only on the holder's screen**. Send results that others should see (bullets, sounds, hits) from the world yourself, for example with `useInstanceEvent`
- `transform` is the pose of the held object at that moment, in the same parent-local coordinates as `transform` / `onMove`. `hand` is the hand that used it (`'left'` / `'right'`; always `'right'` on PC and smartphones)
- `onUseEnd` is also called when the object is placed, switched to the other hand, or removed, or when camera mode starts mid-press. Stop rapid fire in `onUseEnd` and it never gets stuck

```typescript
interface GrabUseEvent {
  hand: 'left' | 'right';
  transform: GrabResultTransform;
}
```

#### GrabbableTransform / GrabResultTransform

```typescript
interface GrabbableTransform {
  position: { x: number; y: number; z: number };  // Parent-local coordinates (same as a normal position prop)
  rotation: { x: number; y: number; z: number };  // Euler angles (radians)
  scale?: number;                                   // Uniform scale (defaults to 1)
}

interface GrabResultTransform {
  position: { x: number; y: number; z: number };
  rotation: { x: number; y: number; z: number };
}
```

#### When picked up or released

While held, `children` itself moves to the holder's hand (no copy is made). `onGrab` / `onRelease` are called when it is picked up and when it leaves the hand, so you can change how it looks or behaves only while it is held.

If children include physics (such as `RigidBody`), remove the colliders in `onGrab` and restore them in `onRelease`. Otherwise the colliders stay active while it is held.

```tsx
function Crate() {
  const [isHeld, setIsHeld] = useState(false);
  const handleGrab = useCallback(() => setIsHeld(true), []);
  const handleRelease = useCallback(() => setIsHeld(false), []);

  return (
    <Grabbable id="crate" transform={INITIAL} onGrab={handleGrab} onRelease={handleRelease}>
      <mesh>
        <boxGeometry args={[0.5, 0.5, 0.5]} />
        <meshStandardMaterial color="#a2845e" />
      </mesh>
      {/* Keep the visuals; only remove the collider while held */}
      {!isHeld && (
        <RigidBody type="fixed" colliders={false}>
          <CuboidCollider args={[0.25, 0.25, 0.25]} />
        </RigidBody>
      )}
    </Grabbable>
  );
}
```

- `isMine` tells you whether you are (or were) the one holding it. Use it for things only the holder should do, such as playing a sound
- When the holder changes, `onRelease` is called and then `onGrab`

```typescript
interface GrabHoldEvent {
  isMine: boolean;
}
```

:::note[Controls]
- **PC**: Aim with the center crosshair and press **G** to hold it in your right hand. Press **G** again to place it where it is. **Click** while holding to "use" it. You keep holding it even when **Esc** or switching tabs releases the pointer lock
- **Smartphones and tablets**: Point the crosshair at a grabbable object and a **Grab** button appears above the interact button. Tap it to hold the object; the button turns into **Release**, which places it where it is. While holding, the interact button turns into a **Use** button (dimmed for objects with no use action)
- **VR**: Squeeze the grip to grab what your hand is touching, or what the ray points at if nothing is touching. Either way, the object snaps to your palm: its origin goes to the palm and its front (-Z) faces where the hand points (as on PC and smartphones, the origin is what you hold, so put the origin where it should be gripped). Release the grip to place it. The **trigger** of the holding hand is "use" (the other hand's trigger still interacts)
- Objects held by someone else can't be grabbed

In `DevEnvironment`, you can test it with the same PC controls (`@xrift/world-components` 0.61.1 or later), and with the VR controls too (0.68.0 or later).
:::

:::note[0.61.0 and later]
Omitting `onMove` and `sync` are available in `@xrift/world-components` 0.61.0 and later. `onUseStart` / `onUseEnd` require 0.62.0 or later, and `onGrab` / `onRelease` require 0.64.0 or later. From 0.64.0, `children` itself moves while held, so `renderGhost` is no longer used (it is ignored if passed).
:::

---

### Interactable

Creates an object that can be clicked/interacted with.

```tsx
import { Interactable } from '@xrift/world-components';

<Interactable id="my-button" onInteract={() => console.log('clicked!')}>
  <mesh>
    <boxGeometry args={[1, 1, 1]} />
    <meshStandardMaterial color="hotpink" />
  </mesh>
</Interactable>
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Unique identifier (Required) |
| `onInteract` | `(id: string) => void` | - | Callback on interaction (receives the object ID) |
| `interactionText` | `string` | - | Text displayed on hover |
| `enabled` | `boolean` | `true` | Enable/disable interaction |
| `type` | `'button'` | - | Object type |
| `children` | `ReactNode` | - | Object to be interacted with (Required) |

---

### Item

Places a user-created item in the world from the start. The item body is loaded by the platform (xrift-frontend in production, `DevEnvironment` during local development).

```tsx
import { Item } from '@xrift/world-components'

function MyWorld() {
  return (
    <>
      <Item placementId="lamp-left" itemId="2a69ded4-d913-4359-8c1f-eac83a982b0c" position={[2, 0, -3]} />
      <Item
        placementId="lamp-right"
        itemId="2a69ded4-d913-4359-8c1f-eac83a982b0c"
        position={[-2, 0, -3]}
        rotation={[0, Math.PI / 2, 0]}
        scale={1.5}
      />
    </>
  )
}
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `placementId` | `string` | - | ID of this placement (Required). Unique within the world. `itemId` says *what* to place, `placementId` says *which placement*. Exposed to the item as `useItem().id` and used as a key for shared state, so keep it stable when moving the item |
| `itemId` | `string` | - | ID of the item to place (Required) |
| `position` | `[number, number, number]` | `[0, 0, 0]` | Position |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Rotation (radians) |
| `scale` | `number` | `1` | Scale |

:::warning[Declaration in xrift.json required]
Also list the item ID in [`world.items`](../../guides/configuration.md#items) of `xrift.json`. IDs that are not declared are not loaded in production, and a placeholder box (`Item: not declared in xrift.json`) is shown instead. You can only declare items you created or added to your library.

A missing declaration is caught in two places. During local development (`xriftDev()`), an undeclared ID shows the same placeholder box as production. On `xrift upload`, the built bundle is scanned for `<Item itemId>` and compared with the declaration; if any ID is missing, the upload stops with an error before anything is sent.
:::

:::tip[How to find the Item ID]
The item ID is the UUID in the My Items or marketplace URL. For example, in `https://app.xrift.net/marketplace/2a69ded4-d913-4359-8c1f-eac83a982b0c`, the item ID is `2a69ded4-...`.
:::

#### Behavior during local development

With `npm run dev`, `DevEnvironment` loads the same bundle as production. Add `xriftDev()` from `@xrift/sdk/vite` to `vite.config.ts` and make sure you have run `xrift login` (the dev server attaches the CLI token when querying the API; the token never reaches the browser).

```ts
// vite.config.ts
import { xriftDev } from '@xrift/sdk/vite'

export default defineConfig({
  plugins: [react(), xriftDev(), federation({ /* ... */ })],
})
```

During local development, an ID that is not listed in `world.items` of `xrift.json` shows the same "not declared" placeholder box as production. Add it to `xrift.json` and reload the page; no dev-server restart is needed.

When developing an item and a world together, or before uploading the item, pass local components via the `items` prop of `DevEnvironment`. These IDs must be declared in `world.items` as well (otherwise the same placeholder box is shown).

```tsx
import { Item as MyLamp } from '../../my-lamp/src/Item'

<DevEnvironment items={{ '2a69ded4-d913-4359-8c1f-eac83a982b0c': MyLamp }}>
  <World />
</DevEnvironment>
```

:::note[Placer as seen from the item]
`useItem().placedBy` is `null` for items placed with `<Item>` (they are part of the world and nobody placed them).
:::

---

### LiveVideoPlayer

A video player that supports live streaming playback such as HLS/DASH. While having similar UI controls to `VideoPlayer`, it is optimized for live streaming.

```tsx
import { LiveVideoPlayer } from '@xrift/world-components';

<LiveVideoPlayer
  id="my-live"
  url="https://example.com/live/stream.m3u8"
  position={[0, 2, -5]}
  width={4}
/>
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Unique ID for the screen (Required) |
| `position` | `[number, number, number]` | `[0, 2, -5]` | Position of the screen |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Rotation of the screen |
| `width` | `number` | `4` | Width of the screen (Height is automatically calculated at 16:9) |
| `url` | `string` | - | Stream URL (HLS/DASH supported) |
| `playing` | `boolean` | `false` | Initial playback state |
| `volume` | `number` | `1` | Initial volume (0-1) |
| `sync` | `'global' \| 'local'` | `'global'` | Sync mode |

#### Features

- **URL Input Button**: Clicking the 🔗 icon displays a URL input overlay, allowing dynamic switching of the stream source.
- **Play/Pause Button**: Toggle playback state with the ▶/|| icon.
- **Volume Bar**: Adjusts from 0-100% in increments of 10. Displays mute status with 🔈/🔇 icons.
- **VR Support**: Supports VR controller operation using `Interactable`.

:::note[Difference from VideoPlayer]
Since `LiveVideoPlayer` is designed for live streaming, it does not have a progress bar (seek function). Please use `VideoPlayer` for playing recorded videos.
:::

---

### Mirror

Creates a real-time reflective surface.

```tsx
import { Mirror } from '@xrift/world-components';

<Mirror position={[0, 1, -5]} />
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `position` | `[number, number, number]` | `[0, 0, 0]` | Mirror position |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Mirror rotation |
| `size` | `[number, number]` | - | Mirror size [width, height] |
| `color` | `number` | `0xcccccc` | Reflection color |
| `textureResolution` | `number` | `512` | Reflection texture resolution (auto-adjusted by size ratio) |
| `lodDistance` | `number` | `10` | Distance in meters to switch to envMap-based pseudo-mirror |

---

### Portal

A component that displays a portal for moving to another world or instance. It consists of a swirl shader effect, the destination thumbnail and world name (plus instance name and user count when an instance is specified), particles, glow, and a clickable pedestal.

Specify the destination with either `worldId` or `instanceId`, never both. **Use `worldId` by default.** Clicking the pedestal shows a confirmation modal (useConfirm) and then moves the user.

- `worldId`: Moves to a joinable instance of that world. The platform picks the instance: an open public instance if one exists, otherwise a newly created one.
- `instanceId`: Moves directly to the given instance. **Only for XRift Plus persistent instances.** A regular instance is deleted 5 minutes after everyone leaves, so a portal pointing at one by ID loses its destination.

Aiming at the portal (around the thumbnail) and interacting opens the destination world's details in the dashboard, where the player can pick an instance to join. With `instanceId`, it opens that instance's world. Nothing needs to be set up in the world. Guests cannot interact with it.

```tsx
import { Portal } from '@xrift/world-components'

function MyWorld() {
  return (
    <Portal
      worldId="7d3f0a2b-5c4e-4b8a-9f1d-6e2c8b4a0d35"
      position={[5, 0, 0]}
      rotation={[0, Math.PI / 2, 0]}
    />
  )
}
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `worldId` | `string` | - | ID of the destination world. Specify either this or `instanceId`, not both |
| `instanceId` | `string` | - | ID of the destination instance. **Persistent instances only.** Specify either this or `worldId`, not both |
| `position` | `[number, number, number]` | `[0, 0, 0]` | Position of the portal |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Rotation of the portal |
| `disabled` | `boolean` | `false` | Disable portal navigation |

:::tip[How to find the World ID]
The world ID is the UUID in the world page URL. For example, in `https://app.xrift.net/world/7d3f0a2b-5c4e-4b8a-9f1d-6e2c8b4a0d35`, the world ID is `7d3f0a2b-5c4e-4b8a-9f1d-6e2c8b4a0d35`. Instance IDs can likewise be read from `https://app.xrift.net/instance/<ID>`.
:::

:::warning[Instance lifetime]
An instance exists only while people are in it, and is deleted automatically 5 minutes after everyone leaves. Opening the URL of a deleted instance shows "This instance has been deleted" and points the visitor to the world page. The only instances that stay are XRift Plus persistent instances, so use `instanceId` only for those.
:::

:::note[Internally Used Hooks]
`Portal` fetches the destination with `useWorld` when `worldId` is given and with `useInstance` when `instanceId` is given. Navigation goes through `navigateToWorld` / `navigateToInstance` from `useInstanceContext`.
:::

`worldId` is available in `@xrift/world-components` **0.63.0 and later**. Opening the world details by interacting requires 0.65.0 or later (0.66.0 or later for `instanceId`).

---

### RoomZone

Creates a room inside the instance. Place a box-shaped area, and the **voice, chat, and screen sharing of the people in it are shared only with others in the same room**. Use it to keep conversations apart within one world, such as meeting rooms or a presentation stage.

```tsx
import { RoomZone } from '@xrift/world-components';

// A meeting room 3m tall, standing on the floor (y = 0)
<RoomZone
  id="meeting-01"
  name="01 Meeting"
  position={[10, 1.5, 5]}
  size={[8, 3, 8]}
/>
```

It renders nothing. Add walls and floors yourself. For a room that isn't a box, or a room for each team, use [`useRoomZone`](#useroomzone).

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Room ID (required). Up to 32 letters, digits, `-`, and `_` |
| `name` | `string` | - | Room name (required). Shown in the chat input and the participant list |
| `size` | `[number, number, number]` | - | Size of the box [width, height, depth] (required) |
| `position` | `[number, number, number]` | `[0, 0, 0]` | Center of the box |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Rotation of the box |

#### What a Room Separates

| Separated | Not separated (everyone sees or hears it) |
|------|------|
| Voice | Avatars and their movement, emotes |
| Chat (and its readout) | Placed items and images |
| Screen sharing video and audio | World state such as `useInstanceState`, and sound the world plays |

It works like a glass-walled meeting room: people outside can see you, but can't hear you. People who are in no room talk to each other as before. Nothing changes in worlds without rooms.

#### Notes

- **A person is in a room when their feet are in it**. It takes about 0.3 seconds inside to count as having entered
- **Don't overlap rooms**. Where two rooms overlap, the one placed first wins
- Several `RoomZone`s with the same `id` form one room, for example an L-shaped one
- Each room can have one shared screen. If you leave a room while sharing, sharing stops
- **Anyone can enter**. Whoever walks in hears the conversation. Everyone can see who is in which room in the participant list
- Only the world can create rooms. It has no effect inside items that people place in an instance
- In `DevEnvironment`, `Room` in the debug window shows the room you are in. To check that conversations are separated, enter the uploaded world with two or more people

Available in `@xrift/world-components` **0.83.0 and later**.

---

### ScreenShareDisplay

Displays the screen sharing video as a screen in the 3D space. It retrieves video and status from `ScreenShareContext`.

```tsx
import { ScreenShareDisplay } from '@xrift/world-components';

<ScreenShareDisplay id="screen-1" position={[0, 2, -5]} />
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Unique ID for the screen (Required) |
| `position` | `[number, number, number]` | `[0, 0, 0]` | Position of the screen |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Rotation of the screen |
| `width` | `number` | `4` | Width of the screen (Height is automatically calculated at 16:9) |
| `targetFps` | `number` | - | Texture update FPS limit for low-spec devices (unlimited when omitted) |
| `placeholderImageUrl` | `string` | - | URL of a placeholder image shown while no screen is being shared |
| `roomZoneId` | `string` | - | ID of the room ([`RoomZone`](#roomzone)) the screen is in. It shows video and can be operated only while you are in that room (0.83.0 and later) |

:::tip[Maintaining Aspect Ratio]
The aspect ratio of the video is automatically maintained. Video other than 16:9 will be displayed correctly with black bars.
:::

:::tip[Placeholder Image]
When `placeholderImageUrl` is specified, the image is displayed on the screen while no screen is being shared. The image is fitted inside the screen (contain), and if loading fails, the display falls back to the background color and guide text.

Since the image is loaded as a WebGL texture, specify an image URL that allows CORS (images uploaded to xrift work as-is).
:::

:::tip[Screens Inside a Room]
With rooms made by [`RoomZone`](#roomzone), each room can have its own shared screen. Set `roomZoneId` on a screen inside a room. While you are outside, it shows the placeholder image instead of the video.

```tsx
<RoomZone
  id="stage"
  name="03 Stage"
  position={[0, 2, 0]}
  size={[10, 4, 10]}
/>
<ScreenShareDisplay
  id="stage-screen"
  roomZoneId="stage"
  position={[0, 2, -4.9]}
/>
```
:::

:::note[Limitations]
Only one screen can be shared at a time (one per room when the world has rooms). While it is possible to place multiple `ScreenShareDisplay` components, they will all display the same screen.
:::

---

### Seat

A wrapper component that declares an object as "sittable". Like `Interactable`, it makes the wrapped object explicitly opt in. When a player sits, their view, pose, and body orientation follow the seat; they stand up with **Space** (the A button in VR).

Place `Seat` as a group. **Its origin is the seating surface (where the hips go) and its forward direction is -Z.** Write children in local coordinates relative to that surface.

The surface transform is derived from the **world matrix of wherever you placed the `Seat`, every frame**. Because of that, nesting it under a moving vehicle, a turntable, or a tilted group just works — the player follows along. You place it; you never pass the transform yourself.

```tsx
import { Seat } from '@xrift/world-components';

function Stool() {
  const height = 0.45;

  return (
    // Place the Seat at the height of the seating surface
    <Seat id="stool-1" position={[2, height, -3]} rotation={[0, Math.PI / 2, 0]}>
      {/* Children are relative to the surface, so drop the box by half its height */}
      <mesh position={[0, -height / 2, 0]}>
        <boxGeometry args={[0.5, height, 0.5]} />
        <meshStandardMaterial color="saddlebrown" />
      </mesh>
    </Seat>
  );
}
```

#### Props

Group properties such as `position` and `rotation` can be passed directly (except `scale` — see below).

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Unique identifier (required) |
| `exitOffset` | `SeatExitOffset` | `{ forward: 0.6, right: 0, up: 0 }` | Where the player is placed on standing up. Relative to the seat's facing, in world meters |
| `interactionText` | `string` | `'座る'` | Text shown when the player aims at the seat |
| `enabled` | `boolean` | `true` | Whether the seat can be used (`false` disables it temporarily; it is disabled automatically while someone else is seated) |
| `onEnter` | `(occupant: SeatOccupant) => void` | - | Called when someone sits down (yourself or anyone else) |
| `onLeave` | `(occupant: SeatOccupant) => void` | - | Called when someone stands up (yourself or anyone else) |
| `driver` | `boolean` | `false` | Makes this the **driver seat** of the surrounding `Vehicle` (0.52.0+) |
| `onControlInput` | `(input: SeatControlInput, delta: number) => void` | - | Steering input, for seats that are **not** vehicles (turrets, swivel chairs) |
| `children` | `ReactNode` | - | The object to sit on, in coordinates relative to the seating surface (required) |

#### SeatOccupant

```typescript
interface SeatOccupant {
  id: string;           // the player's userId
  isLocalUser: boolean; // whether it is you
}
```

No display name or icon. Look them up from `useUsers()` by `id` if you need them (they become unavailable once the player leaves).

#### Receiving steering input (onControlInput)

**To make a vehicle, use `Vehicle`** (below). `onControlInput` is for seats that are not vehicles — a turret, a swivel chair, a crane — where you want the steering input but own no vehicle transform. It arrives every frame, **only while you are the one sitting in it**.

```tsx
<Seat
  id="turret-1"
  position={[0, 0.5, 0]}
  onControlInput={(input, delta) => {
    // turn just the barrel
    barrelYaw.current -= input.right * TURN_RATE * delta;
  }}
>
  {/* ... */}
</Seat>
```

#### SeatControlInput

```typescript
interface SeatControlInput {
  forward: number;  // Forward is +1, backward -1 (W / S on a keyboard)
  right: number;    // Right is +1, left -1 (D / A on a keyboard)
  buttons: SeatControlButtons; // Buttons (0.77.0+)
}

interface SeatControlButtons {
  primary: boolean;   // Gamepad A (×) only. Not recommended (see the caution below)
  secondary: boolean; // Shift on a keyboard, gamepad B (○), right-hand B in VR
}
```

What you receive is **which way the player wants to move**, not how far. Whether `right` means steering or strafing is for your vehicle to decide.

`buttons` are `true` while held. Use them when the player should press buttons from the seat, such as an arcade cabinet they sit at.

:::caution[Do not rely on `primary` (Space)]
Jumping while seated (Space on a keyboard, the jump button on mobile, right-hand A in VR, or the raise-your-hands jump) **makes the player stand up**. None of these reach `primary`. Only gamepad A reaches it (on a gamepad, the player stands up by holding the ≡ menu button).

So relying on `primary` for a gimmick is not recommended. If you need a button every platform can press, use `secondary`.
:::

#### Making the player stand up (useLeaveSeat)

To stand the local player up for game reasons, such as on game over, use `useLeaveSeat()` (0.77.0+). It does nothing if the player is not seated. The player lands in the same place as when they jump off (`exitOffset`).

```tsx
import { useLeaveSeat } from '@xrift/world-components';

const { leaveSeat } = useLeaveSeat();

const handleGameOver = useCallback(() => {
  leaveSeat();
}, [leaveSeat]);
```

:::tip[Why not raw key events]
You can read raw keys with `window.addEventListener('keydown')`, but `onControlInput` gives you three things they cannot.

- **It arrives the same way in VR and on mobile** (thumbsticks, virtual joystick)
- **It is limited to the person seated.** With raw keys, someone who is not aboard can press W and move things on their own screen, drifting out of sync with everyone else
- It does not fight with player movement (WASD does not walk you around while seated)
:::

:::caution[Only the driver's client simulates]
`onControlInput` (or `onDrive` on a `Vehicle`) fires on the driver's screen alone. XRift does not run physics on every client and reconcile them.

Because of that, state should be held as **local state on the driver's client** — do not sync it with `useInstanceState`. With `Vehicle` the pose is synced for you, so doing both means managing it twice.
:::

#### SeatExitOffset

```typescript
interface SeatExitOffset {
  forward?: number;  // Toward the front (-Z). Default 0.6
  right?: number;    // To the right. Default 0
  up?: number;       // Along world up. Default 0
}
```

`forward` and `right` are rotated by the seat's **horizontal facing (yaw) only**. `up` is world up: placing the player along the seat's own up axis would bury them in the ground when they leave a vehicle that is upside down mid-loop.

Use it for seats you cannot leave forwards, such as a chair at a table.

```tsx
{/* Exit to the right */}
<Seat id="booth-seat" exitOffset={{ forward: 0, right: 0.7 }}>
  {/* ... */}
</Seat>
```

:::note[Surface height and child placement]
The origin of `Seat` is the seating surface. To turn a box resting on the floor into a seat, place the `Seat` itself at the surface height and draw the child box below it. Aligning the origin with the floor makes players sit sunk into it.
:::

:::caution[scale is not accepted]
The surface is defined by position and orientation alone, and the seated hip and eye heights come from the player's own avatar, so scaling a seat means nothing. To change how it looks, scale the `children` instead.

If an ancestor group is scaled, the surface position and orientation are still correct, but `exitOffset` distances are not scaled (they are always world meters).
:::

:::note[Occupancy]
While another player is seated, the seat behaves as `enabled={false}` and shows no prompt. If two players sit at almost the same moment, both may succeed — they simply overlap visually; no state is corrupted.
:::

:::note[You can sit in the dev environment (0.53.0+)]
`DevEnvironment` bundles a single-player seat system, so you can sit down and try it with `npm run dev` as-is. Aim at a seat and click to sit, press **Space** to stand up. Sitting in a `Vehicle` driver's seat lets you drive it with WASD. Verify multi-user appearance and sync on XRift.
:::

---

### Skybox

Creates a gradient sky background.

```tsx
import { Skybox } from '@xrift/world-components';

<Skybox topColor={0x87ceeb} bottomColor={0xffffff} />
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `topColor` | `number` | `0x87ceeb` | Top color |
| `bottomColor` | `number` | `0xffffff` | Bottom color |
| `offset` | `number` | `0` | Gradient start position |
| `exponent` | `number` | `1` | Gradient range |

---

### SpawnPoint

Specifies the point where players spawn in the world.

:::caution[World-only]
`SpawnPoint` sets the world-level spawn location. It is not intended to be used from within an item.
:::

```tsx
import { SpawnPoint } from '@xrift/world-components';

<SpawnPoint />
<SpawnPoint position={[0, 0, 5]} yaw={180} />
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `position` | `[number, number, number]` | `[0, 0, 0]` | Spawn position |
| `yaw` | `number` | `0` | Orientation at spawn (degrees 0-360) |

:::tip[Development Helper]
In the development environment, the spawn position and direction are visualized with a semi-transparent cylinder (gradient transparency from bottom to top) and an arrow. The helper is not displayed in the production build.

![SpawnPoint Helper](/img/spawnpoint-helper.png)
:::

:::note[Multiple SpawnPoints]
If multiple `SpawnPoint` components are placed, the one set last takes effect.
:::

---

### TagBoard

A component that handles tags selected by users locally/globally, providing a board UI (TagSelector) and tag display above each user's head (TagDisplay).

```tsx
import { TagBoard } from '@xrift/world-components';

<TagBoard
  instanceStateKey="main-tag-board"
  position={[0, 1.5, -3]}
/>
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `tags` | `Tag[]` | Default tag list | Tags to display/select |
| `columns` | `number` | `3` | Number of display columns |
| `title` | `string` | `"Select Tag"` | Title text |
| `instanceStateKey` | `string` | - | Instance state key (Required, for identification when placing multiple boards) |
| `position` | `[number, number, number]` | `[0, 0, 0]` | Position of the board |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Rotation of the board |
| `scale` | `number` | `1` | Overall scale |

#### Tag Type Definition

```typescript
interface Tag {
  id: string;      // Unique identifier for the tag
  label: string;   // Display label
  color: string;   // Color (HEX format)
}
```

#### Default Tag List

If the `tags` property is omitted, the following tags are used:

```typescript
[
  { color: "#2ECC71", id: "want-talk", label: "Want to talk" },
  { color: "#3498DB", id: "want-listen", label: "Want to listen" },
  { color: "#95A5A6", id: "silent", label: "Silent" },
  { color: "#1ABC9C", id: "developer", label: "Developer" },
  { color: "#2980B9", id: "student", label: "Student" },
  { color: "#F1C40F", id: "beginner", label: "Beginner" },
  { color: "#9B59B6", id: "dont-know", label: "Don't know anything" },
  { color: "#8BC34A", id: "working", label: "Working" },
  { color: "#BF7B41", id: "away", label: "Away" },
  { color: "#FF9800", id: "cat", label: "Cat" },
]
```

#### Usage Example

##### Using Custom Tags

```tsx
import { TagBoard, type Tag } from '@xrift/world-components';

const customTags: Tag[] = [
  { id: "frontend", label: "Frontend", color: "#61DAFB" },
  { id: "backend", label: "Backend", color: "#68A063" },
  { id: "design", label: "Design", color: "#FF6B6B" },
  { id: "pm", label: "PM", color: "#9B59B6" },
];

export const MyWorld = () => {
  return (
    <TagBoard
      tags={customTags}
      columns={2}
      title="What is your role?"
      instanceStateKey="role-tag-board"
      position={[0, 1.5, -3]}
      rotation={[0, 0, 0]}
      scale={1.2}
    />
  );
};
```

:::tip[Placing Multiple TagBoards]
`instanceStateKey` must be unique within the same world. If placing multiple TagBoards, specify a different `instanceStateKey` for each.
:::

:::note[Dependencies]
- `UsersContext` is required (used for retrieving user information).
- Uses `useInstanceState` hook internally (synchronization of tag selection state).
:::

---

### TextInput

A component that enables text input in 3D space. You can customize the appearance freely using the children method.

```tsx
import { TextInput } from '@xrift/world-components';

<TextInput
  id="my-input"
  value={inputValue}
  onSubmit={handleSubmit}
  placeholder="Enter text..."
>
  <mesh>
    <boxGeometry args={[1, 0.5, 0.1]} />
    <meshStandardMaterial color="#333" />
  </mesh>
</TextInput>
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Unique ID for the input field (Required) |
| `children` | `ReactNode` | - | 3D object (Appearance) (Required) |
| `placeholder` | `string` | - | Placeholder text |
| `maxLength` | `number` | - | Maximum number of characters |
| `value` | `string` | - | Current value |
| `onSubmit` | `(value: string) => void` | - | Callback on input completion |
| `interactionText` | `string` | `'Click to enter'` | Text to display on interaction |
| `disabled` | `boolean` | `false` | Whether to disable input |

#### Mechanism

The `TextInput` component operates with the following architecture:

1. **TextInput**: Displays the 3D object passed as children as a clickable input field.
2. **Overlay Input**: Upon clicking, a 2D text input UI is displayed as an overlay to accept actual input.
3. **XRiftContext Integration**: world-components requests the overlay display via XRiftContext.

:::tip[Customizing Appearance]
By passing any 3D object to `children`, you can freely customize the appearance of the input field. You can achieve button-like designs or looks that match the world's atmosphere.
:::

:::note[Related Context/Hook]
The platform side uses the following APIs to implement TextInput behavior:
- `TextInputContext`
- `useTextInputContext`
- `TextInputContextValue`
- `TextInputRequest`
:::

---

### Vehicle

A rideable vehicle. Put `Seat`s inside it and mark one with `driver` to make it drivable.

**`Vehicle` owns the transform.** You write only *how you want it to move*, in `onDrive`; the syncing is handled for you.

- On the driver's client: it moves by what `onDrive` writes, and that pose is what gets synced
- On everyone else's client: `onDrive` is not called; the arriving pose is applied instead

The whole body moves, so **empty passenger seats end up in the right place too**, and exactly one pose is synced per vehicle.

```tsx
import { Seat, Vehicle } from '@xrift/world-components';

const SPEED = 3;       // m/s
const TURN_RATE = 1.8; // rad/s

function Cart() {
  return (
    <Vehicle
      id="cart-1"
      position={[0, 0, -5]}
      onDrive={(input, delta, vehicle) => {
        // drive along the body's forward axis, so a slope is followed automatically
        vehicle.translateZ(-input.forward * SPEED * delta);
        // turn relative to where it is already facing
        vehicle.rotateY(-input.right * TURN_RATE * delta);
      }}
    >
      {/* the body, in the vehicle's local coordinates */}
      <mesh position={[0, 0.25, 0]}>
        <boxGeometry args={[1.2, 0.3, 2]} />
        <meshStandardMaterial color="tomato" />
      </mesh>

      {/* the driver seat */}
      <Seat id="cart-1-driver" driver position={[0, 0.45, -0.35]} exitOffset={{ forward: 0, right: -1.2 }}>
        <mesh><boxGeometry args={[0.5, 0.1, 0.5]} /><meshStandardMaterial color="steelblue" /></mesh>
      </Seat>

      {/* a passenger seat - cannot drive, but moves with the body */}
      <Seat id="cart-1-back" position={[0, 0.45, 0.55]} exitOffset={{ forward: 0, right: 1.2 }}>
        <mesh><boxGeometry args={[0.5, 0.1, 0.5]} /><meshStandardMaterial color="seagreen" /></mesh>
      </Seat>
    </Vehicle>
  );
}
```

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Unique identifier for the vehicle (required) |
| `onDrive` | `(input: SeatControlInput, delta: number, vehicle: THREE.Group) => void` | - | Moves the vehicle. Called every frame **only while you are in the driver seat** |

Group properties such as `position` and `rotation` can be passed directly.

#### vehicle (the third argument to onDrive)

The three.js `Group` itself. Writing to it moves the vehicle:

- `vehicle.rotateY(rad)` — turn
- `vehicle.translateZ(-distance)` — drive toward **the body's own forward**, so slopes work for free
- `vehicle.quaternion` — set it directly for slopes, banking, even loops

:::tip[Let translateZ handle slopes]
Adding to `position.x` / `position.z` by a heading angle throws the tilt away, so the vehicle floats above or sinks into a slope. `translateZ` moves along the body's forward axis, so following a slope comes for free.
:::

:::caution[Do not drive it from props]
`position` and `rotation` set where it **starts**. After that the transform belongs to `Vehicle` (`onDrive` on the driver's client, the arriving pose on everyone else's). Passing a changing value to `position` fights whichever one is in charge.
:::

:::note[driver only means something inside a Vehicle]
On a `Seat` outside one, `driver` is ignored and the seat behaves as an ordinary chair (with a console warning during development).
:::

:::note[Where it was parked is remembered]
The position after the driver gets off is kept for the instance, so someone who joins later sees the vehicle where it was left rather than back at its starting position.
:::

:::note[0.52.0 and later]
`Vehicle` and `Seat`'s `driver` require `@xrift/world-components` 0.52.0 or later.
:::

---

### Video180Sphere

A component that plays 180-degree VR video projected onto a hemisphere.

```tsx
import { Video180Sphere } from '@xrift/world-components';

<Video180Sphere
  url="https://example.com/vr-video-180.mp4"
  position={[0, 1.5, 0]}
  radius={5}
  loop
/>
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `url` | `string` | - | 180-degree video URL (Required) |
| `position` | `[number, number, number]` | `[0, 0, 0]` | Position |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Rotation |
| `scale` | `number \| [number, number, number]` | - | Scale |
| `playing` | `boolean` | `true` | Playing state |
| `muted` | `boolean` | - | Muted state (set to true to bypass autoplay restrictions) |
| `volume` | `number` | `1` | Volume (0-1) |
| `radius` | `number` | - | Hemisphere radius |
| `segments` | `number` | - | Geometry resolution (segment count) |
| `loop` | `boolean` | - | Loop playback |
| `placeholderColor` | `string` | `'black'` | Placeholder color before video loads |
| `onEnded` | `() => void` | - | Playback ended callback |
| `onLoadedMetadata` | `(event: { duration: number }) => void` | - | Metadata loaded callback |
| `onProgress` | `(event: { currentTime: number }) => void` | - | Progress update callback |

---

### VideoPlayer

A video player with UI controls based on `VideoScreen`. It features VR-compatible control UIs such as play/pause buttons, progress bar, and volume bar.

```tsx
import { VideoPlayer } from '@xrift/world-components';

<VideoPlayer
  id="my-video"
  url="https://example.com/video.mp4"
  position={[0, 2, -5]}
  width={4}
/>
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Unique ID for the screen (Required) |
| `position` | `[number, number, number]` | `[0, 2, -5]` | Position of the screen |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Rotation of the screen |
| `width` | `number` | `4` | Width of the screen (Height is automatically calculated at 16:9) |
| `url` | `string` | - | URL of the video (optional) |
| `playing` | `boolean` | `true` | Initial playback state |
| `volume` | `number` | `1` | Initial volume (0-1) |
| `sync` | `'global' \| 'local'` | `'global'` | Sync mode |

#### Features

- **URL Input Button**: Clicking the 🔗 icon displays a URL input overlay, allowing dynamic switching of the video source.
- **Play/Pause Button**: Toggle playback state with the ▶/|| icon.
- **Progress Bar**: A progress bar divided into 20 segments. Click to return to the beginning of the video.
- **Volume Bar**: Adjusts from 0-100% in increments of 10. Displays mute status with 🔈/🔇 icons.
- **VR Support**: Supports VR controller operation using `Interactable`.

:::tip[Sync Mode]
You can select the sync mode with the `sync` property:
- `'global'`: Synchronize playback state across all users (Default)
- `'local'`: Each user controls playback independently
:::

---

### VideoScreen

Creates a screen that plays synchronized video.

```tsx
import { VideoScreen } from '@xrift/world-components';

<VideoScreen
  id="bg-video"
  url="https://example.com/video.mp4"
  scale={[4, 2.25]}
/>
```

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `id` | `string` | - | Unique screen ID (Required) |
| `position` | `[number, number, number]` | `[0, 0, 0]` | Screen position |
| `rotation` | `[number, number, number]` | `[0, 0, 0]` | Screen rotation |
| `scale` | `[number, number]` | - | Screen size [width, height] |
| `url` | `string` | - | Video URL |
| `playing` | `boolean` | `true` | Playing state |
| `currentTime` | `number` | - | Playback position in seconds |
| `sync` | `'global' \| 'local'` | `'global'` | Sync mode |
| `muted` | `boolean` | `false` | Muted state |
| `volume` | `number` | `1` | Volume (0-1) |

:::tip[Difference from VideoPlayer]
`VideoScreen` is a simple screen without UI controls. Use `VideoPlayer` if you need play/pause buttons or a progress bar.
:::

---

## Hooks

### useBillboardY

A hook that rotates the target Object3D toward the camera around the Y axis only, every frame. It is used inside the `BillboardY` component, and you can use it directly when you want to apply it to any Object3D.

It uses the `onBeforeRender` of a sentinel Mesh internally, so the correct rotation is also applied for the virtualCamera of a Mirror (Reflector).

```tsx
import { useBillboardY } from '@xrift/world-components'
import type { Group } from 'three'

function CustomBillboard() {
  const ref = useBillboardY<Group>()

  return (
    <group ref={ref}>
      <mesh>
        <planeGeometry args={[1, 1.5]} />
        <meshBasicMaterial map={fireTexture} />
      </mesh>
    </group>
  )
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `ref` | `RefObject<T>` | A ref to attach to the target Object3D |

#### Related

- `BillboardY` component: this hook wrapped in a `<group>`
- `getBillboardYRotation(cameraWorldPos, targetWorldPos)`: a pure function that calculates the rotation angle (for manual calculation, e.g. with InstancedMesh)

---

### useConfirm

A hook for displaying a confirmation modal to the user. Use it to ask for confirmation before important actions such as world navigation.

```tsx
import { useConfirm } from '@xrift/world-components';

function MyComponent() {
  const { requestConfirm } = useConfirm();

  const handleAction = async () => {
    const ok = await requestConfirm({ message: 'Move to another world?' });
    if (ok) {
      // Proceed with the action
    }
  };
}
```

#### Returns

| Property | Type | Description |
|----------|------|-------------|
| `requestConfirm` | `(options: ConfirmOptions) => Promise<boolean>` | Display a confirmation modal and return the result |

#### ConfirmOptions

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `message` | `string` | Yes | Message displayed to the user |
| `title` | `string` | No | Dialog title |
| `confirmLabel` | `string` | No | Label for the confirm button |
| `cancelLabel` | `string` | No | Label for the cancel button |

#### Usage Example

##### Confirm before navigating to an external site

```tsx
import { useConfirm, Interactable } from '@xrift/world-components'

function ExternalLink() {
  const { requestConfirm } = useConfirm()

  const handleClick = async () => {
    const ok = await requestConfirm({
      title: 'Navigate to external site',
      message: 'You are about to leave this world. Continue?',
      confirmLabel: 'Go',
      cancelLabel: 'Cancel',
    })
    if (ok) {
      window.open('https://example.com', '_blank')
    }
  }

  return (
    <Interactable id="external-link" onInteract={handleClick}>
      <mesh>
        <boxGeometry args={[1, 1, 0.2]} />
        <meshStandardMaterial color="cyan" />
      </mesh>
    </Interactable>
  )
}
```

:::tip[iOS Safari Popup Blocker Workaround]
On mobile browsers like iPhone, `window.open` and external site navigation are blocked unless triggered by a user gesture. By using `useConfirm` to display a confirmation dialog, you create a user-gesture event chain that allows navigation to proceed without being blocked.
:::

:::note[Relationship with Portal component]
The `Portal` component internally uses `useConfirm`. When using Portal, you don't need to call `useConfirm` directly.
:::

---

### useCurrentRoomZone

A hook that returns the room you are in. Create rooms with [`RoomZone`](#roomzone) or [`useRoomZone`](#useroomzone).

```tsx
import { useCurrentRoomZone } from '@xrift/world-components';
import { Text } from '@react-three/drei';

// Show a note only to people on the stage
export function StageGuide() {
  const zone = useCurrentRoomZone();

  // Adding Text later hides the world for a moment while its font loads.
  // Toggle visible instead
  return (
    <Text
      position={[0, 2, -3]}
      fontSize={0.2}
      visible={zone?.id === 'stage'}
    >
      Only people on the stage can hear this conversation
    </Text>
  );
}
```

#### Return Value

`{ id: string; name: string } | null`. It is `null` when you are in no room.

Available in `@xrift/world-components` **0.83.0 and later**.

---

### useDefaultFont

A hook that loads multilingual MSDF fonts for UIKit (`@pmndrs/uikit`). When loading completes, the fonts are also registered as uikit global properties, so `fontFamily="ja"` works without passing `fontFamilies` to `Container` explicitly.

```tsx
import { useDefaultFont } from '@xrift/world-components'
import type { FontLocale } from '@xrift/world-components'

const FONT_LOCALES: FontLocale[] = ['ja']

function MyUIComponent() {
  const fontFamilies = useDefaultFont(FONT_LOCALES)

  return (
    <Container fontFamilies={fontFamilies}>
      <Text fontFamily="ja">こんにちは</Text>
    </Container>
  )
}
```

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `locales` | `FontLocale[]` | Array of font locales to load |

#### Return Value

`FontFamilies | undefined`: returns `FontFamilies` after loading completes, and `undefined` while loading.

#### FontLocale

```typescript
type FontLocale = 'ja'
```

:::tip[Global registration]
The fonts are fetched automatically when the module loads and registered globally in uikit with `setGlobalProperties`. So `fontFamily="ja"` works without passing `fontFamilies` to `Container`. If you pass them explicitly, you don't need to handle `undefined` while loading.
:::

---

### useFileInput

A hook for displaying a file picker dialog. Allows opening a browser file picker (with drag & drop overlay UI) triggered by clicking a 3D object.

```tsx
import { useFileInput } from '@xrift/world-components';

function MyComponent() {
  const { requestFileInput } = useFileInput();

  const handleClick = () => {
    requestFileInput({
      id: 'avatar-upload',
      accept: '.vrm',
      maxSize: 30 * 1024 * 1024,
      onSelect: (files) => console.log('Selected:', files),
    });
  };
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `requestFileInput` | `(request: FileInputRequest) => void` | Display the file picker dialog |

#### FileInputRequest

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `id` | `string` | Yes | Unique identifier for the input |
| `accept` | `string` | No | Accepted file types (e.g. `'.vrm'`, `'image/*'`) |
| `multiple` | `boolean` | No | Allow multiple file selection |
| `maxSize` | `number` | No | Maximum file size in bytes |
| `onSelect` | `(files: File[]) => void` | Yes | Callback when files are selected |
| `onCancel` | `() => void` | No | Callback when cancelled |
| `onError` | `(error: FileInputError) => void` | No | Callback on error |

#### FileInputError

| Property | Type | Description |
|----------|------|-------------|
| `type` | `'file_too_large' \| 'invalid_type'` | Error type |
| `message` | `string` | Error message |

#### Usage Examples

##### VRM File Upload

```tsx
import { useFileInput, Interactable } from '@xrift/world-components'
import { useState } from 'react'

function AvatarUploader() {
  const { requestFileInput } = useFileInput()
  const [fileName, setFileName] = useState('')

  const handleClick = () => {
    requestFileInput({
      id: 'avatar-upload',
      accept: '.vrm',
      maxSize: 30 * 1024 * 1024, // 30MB
      onSelect: (files) => {
        setFileName(files[0].name)
        // Upload file...
      },
      onError: (error) => {
        console.error(error.message)
      },
    })
  }

  return (
    <Interactable id="upload-button" onInteract={handleClick} interactionText="Change Avatar">
      <mesh>
        <boxGeometry args={[1, 0.5, 0.1]} />
        <meshStandardMaterial color="#7b2d8b" />
      </mesh>
    </Interactable>
  )
}
```

:::tip[Drag & Drop Support]
The file picker overlay also supports drag & drop. Users can either click to browse for files or drag files onto the drop zone.
:::

:::note[Behavior During VR Sessions]
When a file input is requested during a VR session, the VR session is automatically ended before the file picker is displayed.
:::

---

### useInstance

A hook that provides instance information retrieval and navigation with confirmation. It internally uses `useConfirm` to display a confirmation modal before navigation.

:::warning[Only persistent instances can be referenced by a fixed ID]
An instance is deleted automatically 5 minutes after everyone leaves, so hard-coding a regular instance's ID in your world soon points at nothing. Only XRift Plus persistent instances keep a stable ID. To send users to a world instead, use `Portal` with `worldId`, or `navigateToWorld` from `useInstanceContext`.
:::

```tsx
import { useInstance } from '@xrift/world-components'

function MyComponent() {
  const { info, navigateWithConfirm } = useInstance('target-instance-id')

  if (!info) return null

  return (
    <mesh onClick={navigateWithConfirm}>
      {/* Instance name: {info.name} */}
    </mesh>
  )
}
```

#### Arguments

| Argument | Type | Description |
|-----|------|-------------|
| `instanceId` | `string` | ID of the instance to retrieve |

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `info` | `InstanceInfo \| null` | Instance information (null before fetching) |
| `navigateWithConfirm` | `() => Promise<void>` | Navigate to instance with confirmation modal |

#### InstanceInfo Type

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Instance ID |
| `name` | `string` | Instance name |
| `description` | `string \| null` | Description |
| `currentUsers` | `number` | Current number of users |
| `maxCapacity` | `number` | Maximum capacity |
| `isPublic` | `boolean` | Whether it is public |
| `allowGuests` | `boolean` | Whether guests are allowed |
| `owner` | `{ id, displayName, userIconUrl? }` | Owner information (optional) |
| `world` | `WorldInfo` | Information about the world it belongs to |

---

### useInstanceContext

A hook that returns the Context for fetching instance information and navigating to a world or instance. `Portal` and `useInstance` use it internally. It does not show a confirmation modal, so combine it with `useConfirm` when you want to ask before moving.

```tsx
import { useInstanceContext, useConfirm, Interactable } from '@xrift/world-components'

function WorldGate() {
  const { navigateToWorld } = useInstanceContext()
  const { requestConfirm } = useConfirm()

  const handleEnter = async () => {
    const ok = await requestConfirm({ message: 'Move to the hub world?' })
    if (ok) await navigateToWorld('7d3f0a2b-5c4e-4b8a-9f1d-6e2c8b4a0d35')
  }

  return (
    <Interactable id="world-gate" onInteract={handleEnter}>
      <mesh>
        <torusGeometry />
        <meshStandardMaterial color="purple" />
      </mesh>
    </Interactable>
  )
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `navigateToWorld` | `(worldId: string) => void \| Promise<void>` | Moves to the given world. The platform picks the instance (joins an open public instance, or creates a new one). Use this for portal destinations by default. Rejects on failure such as a full instance or rate limiting |
| `navigateToInstance` | `(instanceId: string) => void \| Promise<void>` | Moves to the given instance. **Persistent instances only.** Rejects on failure |
| `getInstanceInfo` | `(instanceId: string) => Promise<InstanceInfo>` | Fetches instance information |

:::note[Behavior in the development environment]
In `DevEnvironment` the default implementation is used: it logs to the console and does not navigate. Verify actual navigation on XRift.
:::

`navigateToWorld` is available in `@xrift/world-components` **0.63.0 and later**.

---

### useInstanceEvent

A hook for sending and receiving instance events. You can receive platform events (`user-joined`, `user-left`) and send/receive custom world events.

```tsx
import { useInstanceEvent } from '@xrift/world-components';

// Receive platform events (receive only, cannot emit)
useInstanceEvent('user-joined', ({ userId }) => {
  console.log('User joined:', userId)
})

// Send and receive custom events
const emitReaction = useInstanceEvent<{ emoji: string }>('reaction', ({ payload, senderId }) => {
  console.log(`${senderId} reacted:`, payload.emoji)
})
emitReaction({ emoji: '👍' })
```

#### Arguments

| Argument | Type | Description |
|-----|------|-------------|
| `eventName` | `string` | Event name |
| `callback` | `(event: InstanceEvent<T>) => void` | Callback when an event is received (platform events use the types in the table below) |

#### Return Value

`(data: T) => void` - Function to send an event. The value you send arrives in `payload` on the receiving side. It is a no-op for platform reserved events (`user-joined`, `user-left`).

#### Received Data

Custom events arrive as `InstanceEvent<T>`, with the sent value in `payload`.

| Property | Type | Description |
|-----------|------|------|
| `payload` | `T` | The value the sender sent |
| `senderId` | `string` | The sender's userId. Set by the server, so it cannot be spoofed |
| `timestamp` | `number` | When it was sent (ms on the instance shared clock, same as [`useServerClock`](#useserverclock)) |

Platform events deliver the following data as is.

| Event name | Data | Description |
|-----------|-----------|------|
| `user-joined` | `{ userId: string, isGuest: boolean }` | A user entered the instance |
| `user-left` | `{ userId: string }` | A user left the instance |

#### Who Receives Events

- Custom events are **not delivered to the sender**. Only the other participants in the instance receive them. To reflect an event on your own screen too, handle it yourself when sending (see the reaction example below)
- Events sent before entering the instance has finished are delivered once it finishes. Sending right after entering does not lose them
- Users who enter later do not receive earlier events. For state that late joiners should see, use [`useInstanceState`](#useinstancestate)

#### Use Cases

##### Reaction System

```tsx
import { useInstanceEvent } from '@xrift/world-components';
import { useCallback, useState } from 'react';

type Reaction = { emoji: string };

function ReactionSystem() {
  const [reactions, setReactions] = useState<Reaction[]>([]);

  // Reactions from other participants
  const emitReaction = useInstanceEvent<Reaction>('reaction', ({ payload }) => {
    setReactions(prev => [...prev, payload]);
  });

  const sendReaction = useCallback((emoji: string) => {
    const reaction = { emoji };
    emitReaction(reaction);
    // Your own event is not delivered back to you, so add it here
    setReactions(prev => [...prev, reaction]);
  }, [emitReaction]);

  return (
    <mesh onClick={() => sendReaction('👍')}>
      <boxGeometry args={[1, 1, 0.2]} />
      <meshStandardMaterial color="yellow" />
    </mesh>
  );
}
```

##### Join/Leave Detection

```tsx
import { useInstanceEvent } from '@xrift/world-components';

function JoinLeaveNotifier() {
  useInstanceEvent('user-joined', ({ userId, isGuest }) => {
    console.log('User joined:', userId, isGuest);
  });

  useInstanceEvent('user-left', ({ userId }) => {
    console.log('User left:', userId);
  });

  return null;
}
```

:::tip[Choosing between useInstanceEvent and useInstanceState]
- **useInstanceEvent**: Best for transient event notifications (reactions, effect triggers, etc.).
- **useInstanceState**: Best for persistent synchronized state (counters, ON/OFF states, etc.).
:::

:::note[Behavior in Development Environment]
The development environment (`DevEnvironment`) has no other participants, so custom events you send are not delivered anywhere (as in production, they are not delivered to the sender either). Check the receiving side in production by entering the same instance from two tabs.
:::

---

### useInstanceState

Synchronizes state across all users in the instance. It has the same interface as React's `useState`.

```tsx
import { useInstanceState } from '@xrift/world-components';

function Counter() {
  const [count, setCount] = useInstanceState('counter', 0);

  return (
    <mesh onClick={() => setCount(count + 1)}>
      {/* count is synchronized across all users */}
    </mesh>
  );
}
```

#### Arguments

| Argument | Type | Description |
|-----|------|-------------|
| `key` | `string` | Unique identifier for the state |
| `initialValue` | `T` | Initial value |

#### Return Value

`[value: T, setValue: (newValue: T) => void]` - Same format as useState

---

### useItem

A hook that retrieves the unique ID of a placed item and information about who placed it. Even when the same item is placed multiple times, each placement returns a different ID.

```tsx
import { useItem } from '@xrift/world-components';

function MyItem() {
  const { id, placedBy } = useItem();
  // id is unique per placement
  // placedBy is the user who placed this item (null if it cannot be determined)
}
```

#### Returns

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Unique ID of the placed object (UUID) |
| `placedBy` | `ItemPlacer \| null` | The user who placed the item. During preview (before placement) this is the local user. `null` when the placer cannot be determined (e.g. the item comes from the persistent scene) |

#### ItemPlacer

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | The placer's userId. Confirmed by the server and always present |
| `displayName` | `string \| null` | Display name. `null` when the profile cannot be resolved, e.g. because the placer has left the instance |
| `avatarUrl` | `string \| null` | Avatar image URL. `null` when it cannot be resolved |
| `isLocalUser` | `boolean` | Whether the item was placed by the local user |

**Note:** `useItem` can only be used within an `ItemProvider`. Calling it outside the provider will throw an error. The platform automatically provides the `ItemProvider`, so item developers do not need to set up the provider themselves.

:::tip[Identify the placer by id]
`placedBy.id` is a userId confirmed by the backend, so it cannot be spoofed by clients. To restrict an action to the placer, check `isLocalUser` or compare `id`. `displayName` / `avatarUrl` are resolved from the participants currently in the instance, so they become `null` once the placer leaves. Use them for display only, never for authorization.
:::

`placedBy` is available in `@xrift/world-components` **0.49.0 and later**.

##### Item only the placer can operate

```tsx
import { useCallback } from 'react';
import { Interactable, useItem, useInstanceState } from '@xrift/world-components';

function PlacerOnlyCounter() {
  const { id, placedBy } = useItem();
  const [count, setCount] = useInstanceState(`count-${id}`, 0);

  const handleReset = useCallback(() => {
    // Only the placer can reset
    if (!placedBy?.isLocalUser) return;
    setCount(0);
  }, [placedBy, setCount]);

  return (
    <Interactable id={`reset-${id}`} onInteract={handleReset}>
      <mesh>
        <boxGeometry args={[0.5, 0.5, 0.5]} />
        <meshStandardMaterial color={placedBy?.isLocalUser ? 'orange' : 'gray'} />
      </mesh>
    </Interactable>
  );
}
```

##### Showing the placer's name

```tsx
import { Text } from '@react-three/drei';
import { useItem } from '@xrift/world-components';

function OwnerLabel() {
  const { placedBy } = useItem();
  // Provide a fallback for when the display name cannot be resolved (e.g. the placer has left)
  const label = placedBy?.displayName ?? '(unknown user)';

  return (
    <Text position={[0, 1.2, 0]} fontSize={0.1} anchorX="center">
      {`Placed by: ${label}`}
    </Text>
  );
}
```

##### Per-placement state management

```tsx
import { useItem, useInstanceState } from '@xrift/world-components';

function VotingBox() {
  const { id } = useItem();
  const [votes, setVotes] = useInstanceState(`votes-${id}`, 0);

  return (
    <Interactable id={`vote-${id}`} onInteract={() => setVotes(votes + 1)}>
      <mesh>
        <boxGeometry args={[1, 1, 0.2]} />
        <meshStandardMaterial color="green" />
      </mesh>
    </Interactable>
  );
}
```

---

### useLanguage

A hook that returns the language selected in XRift. Use it to show signs, descriptions, images, and audio in your world or item in each viewer's language.

```tsx
import { Text } from '@react-three/drei';
import { type Language, useLanguage } from '@xrift/world-components';

const WELCOME: Record<Language, string> = {
  ja: 'ようこそ',
  en: 'Welcome',
  ko: '환영합니다',
};

function WelcomeSign() {
  const language = useLanguage();
  // Fall back to English so the sign is never empty if a language is added later
  return <Text fontSize={0.3}>{WELCOME[language] ?? WELCOME.en}</Text>;
}
```

#### Return value

`Language` — `'ja' | 'en' | 'ko'` (Japanese, English, Korean). Re-renders when the player switches languages.

Text shown by the components in `@xrift/world-components`, such as portals and video players, switches automatically, so you don't need this hook for it.

#### Don't put translated text in shared values

The language is a **per-viewer** setting, and people in the same instance can use different languages. If you store translated text in `useInstanceState` or `useWorldStorage`, everyone sees the language of whoever wrote it. Share an ID or a state name instead, and pick the language when you display it.

```tsx
type Phase = 'waiting' | 'playing';

const PHASE_LABEL: Record<Phase, Record<Language, string>> = {
  waiting: { ja: '待機中', en: 'Waiting', ko: '대기 중' },
  playing: { ja: 'プレイ中', en: 'Playing', ko: '플레이 중' },
};

const [phase, setPhase] = useInstanceState<Phase>('phase', 'waiting');
const label = PHASE_LABEL[phase][language];
```

#### Checking locally

- **Worlds**: Switch with "言語（Language）" in the `DevEnvironment` dashboard (the ☰ button at the top right, or Esc). Your choice survives reloads
- **Items**: The item template doesn't use `DevEnvironment`, so wrap your item in `XRiftProvider` in `dev.tsx` and pass `language` (Japanese if omitted)

```tsx
<XRiftProvider baseUrl="/" language="en">
  <Item />
</XRiftProvider>
```

:::note[Showing Korean with UIKit]
The Japanese font from `useDefaultFont` has no Hangul. Use `Text` from `@react-three/drei` for Korean.
:::

:::caution[Supported versions]
Available in `@xrift/world-components` 0.80.0 and later.
:::

---

### useMutedUserIds

A hook that returns the ids of everyone whose microphone is muted, including yourself. Use it to change what you show — for example, putting a mark on the seats of muted people, or starting an effect once everyone is muted.

```tsx
import { Text } from '@react-three/drei';
import { useMutedUserIds, useUsers } from '@xrift/world-components';

function MuteSign() {
  const { localUser, remoteUsers } = useUsers();
  const mutedUserIds = useMutedUserIds();

  // Whether you are muted
  const isMuted = localUser !== null && mutedUserIds.has(localUser.id);
  // Whether everyone else is muted (also true when nobody else is here)
  const isQuiet = remoteUsers.every((user) => mutedUserIds.has(user.id));

  return (
    <Text fontSize={0.3}>
      {isMuted ? 'Muted' : isQuiet ? 'All quiet' : 'Chatting'}
    </Text>
  );
}
```

#### Return value

`ReadonlySet<string>` — The ids of muted people. They are the same ids as `User.id` from [`useUsers`](#useusers) (your own is `localUser.id`).

When someone mutes or unmutes, only the components that use this hook re-render.

#### Who is in the list

The list contains people whose microphone is off, the same people who have the mute mark on their name tag. It does not contain:

- People whose microphone is on, even if they are silent
- People whose state is not known yet, such as before they connect to voice
- People whose voice volume the viewer has only turned down to 0

#### Checking locally

Switch your own mute with "ミュート" (Mute) in the `DevEnvironment` dashboard (the ☰ button at the top right, or Esc). It survives reloads. You are the only person in the development environment, so you can't check other people's mute there.

:::caution[Supported versions]
Available in `@xrift/world-components` 0.81.0 and later.
:::

---

### useRoomZone

A hook that creates a room of any shape inside the instance. You can also [split by team](#split-by-team) instead of by place. If a box is enough, [`RoomZone`](#roomzone) is simpler. What a room separates, and the notes, are the same as for `RoomZone`.

```tsx
import { useRoomZone } from '@xrift/world-components';

// Within 5m of the center is inside the room
const isInStage = ({ x, z }: { x: number; z: number }) =>
  Math.hypot(x, z) < 5;

export function Stage() {
  useRoomZone({ id: 'stage', name: '03 Stage', contains: isInStage });

  return <mesh>{/* What the stage looks like */}</mesh>;
}
```

#### Arguments

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Room ID. Up to 32 letters, digits, `-`, and `_` |
| `name` | `string` | Room name. Shown in the chat input and the participant list |
| `contains` | `(position: { x: number; y: number; z: number }) => boolean` | Returns `true` when you are inside the room. Receives the position of your feet (world coordinates) |

:::caution[When you also check the height]
Sitting down moves the feet slightly below the floor. If you check `y`, treat about 1m below the floor as inside the room. Without that margin, people drop out of the room the moment they sit down, and their voice is heard outside.
:::

#### Split by Team

`contains` doesn't have to look at the position. In a team game, check your own team instead, and people can talk only with their teammates.

```tsx
import { useRoomZone } from '@xrift/world-components';

interface Props {
  /** Your own team. null if undecided or watching */
  team: 'red' | 'blue' | null;
}

export function TeamVoice({ team }: Props) {
  useRoomZone({
    id: 'red',
    name: 'Red Team',
    contains: () => team === 'red',
  });
  useRoomZone({
    id: 'blue',
    name: 'Blue Team',
    contains: () => team === 'blue',
  });

  return null;
}
```

When `team` changes, the switch takes about 0.3 seconds. After the match, set everyone's `team` back to `null`, and everyone can talk together again.

- Chat and screen sharing are split by team too. You can't split only the voice
- People whose `team` is `null` don't hear either team
- Teammates farther away sound quieter. To hear them at the same volume anywhere, fix their volume with [`useVoiceVolumeOverride`](#usevoicevolumeoverride)
- Each person's device decides which room they are in. A modified client could join the other team, so this doesn't prevent cheating

Available in `@xrift/world-components` **0.83.0 and later**.

---

### useScreenShareContext

A hook to retrieve the state of screen sharing.

```tsx
import { useScreenShareContext } from '@xrift/world-components';

function MyComponent() {
  const { videoElement, isSharing, startScreenShare, stopScreenShare } = useScreenShareContext();

  return (
    <button onClick={isSharing ? stopScreenShare : startScreenShare}>
      {isSharing ? 'Stop Sharing' : 'Start Sharing'}
    </button>
  );
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `videoElement` | `HTMLVideoElement \| null` | Video element to display |
| `isSharing` | `boolean` | Whether the user is sharing |
| `startScreenShare` | `() => void` | Start sharing |
| `stopScreenShare` | `() => void` | Stop sharing |

---

### useServerClock

Provides a clock (server time) that agrees across every device in the instance. Device `Date.now()` values differ from each other by 0.1 to several seconds, so anything that requires "the same moment" — countdowns, simultaneous effects, video playback alignment, periodic animations that everyone sees in phase — must use this instead.

```tsx
import { useServerClock } from '@xrift/world-components';
import { useFrame } from '@react-three/fiber';
import { useRef } from 'react';
import type { Mesh } from 'three';

// A floor that moves in the same phase on everyone's screen
// (zero networking; late joiners match instantly)
function MovingFloor() {
  const { now } = useServerClock();
  const floor = useRef<Mesh>(null);

  useFrame(() => {
    if (!floor.current) return;
    // Write position as a function of time. No state, so no sync logic needed
    floor.current.position.y = 1 + Math.sin(now() / 1000) * 0.5;
  });

  return (
    <mesh ref={floor}>
      <boxGeometry args={[2, 0.2, 2]} />
      <meshStandardMaterial color="skyblue" />
    </mesh>
  );
}
```

#### Arguments

| Argument | Type | Description |
|-----|------|-------------|
| `options.require` | `'media' \| 'motion'` (optional) | Accuracy requirement for your use case. Used to compute `trustworthy` |

#### Returns

| Property | Type | Description |
|----------|------|-------------|
| `now` | `() => number` | Estimated server time (ms). **A function, not a value** — call it from `useFrame` without re-rendering. Falls back to `Date.now()` before the first sync |
| `uncertainty` | `number` | Upper bound of the estimation error (ms), including aging over time. `Infinity` before the first sync |
| `synced` | `boolean` | Whether sync is currently established. Becomes `false` while disconnected, but `now()` keeps returning the last estimate |
| `trustworthy` | `boolean` | Whether the clock meets the accuracy required via `require`. Same as `synced` if omitted |
| `timeJumpCount` | `number` | Number of timeline jumps. If you accumulate deltas, re-baseline when this changes (see below) |
| `lastTimeJumpMs` | `number` | Size of the most recent jump (ms); negative means the clock jumped backward |

#### Accuracy presets

| Preset | Required accuracy | Use case |
|-----------|---------|------|
| `media` | ±300ms | Video / music playback alignment |
| `motion` | ±100ms | Periodic animations (moving floors, ferris wheels), simultaneous effects |

Measured accuracy is around ±40ms on both desktop and Quest (Wi-Fi), satisfying both presets.

#### The clock can occasionally "jump"

Normal corrections are applied gradually so the clock never rewinds, but it does jump on sleep/wake and when the initial sync completes. If you write positions as a function of time every frame (stateless), as in the example above, **nothing is needed — it self-heals on the next frame**. Only if you accumulate velocities or deltas, watch `timeJumpCount` and re-baseline:

```tsx
const { now, timeJumpCount } = useServerClock();
const seen = useRef(timeJumpCount);

useFrame(() => {
  if (seen.current !== timeJumpCount) {
    seen.current = timeJumpCount;
    resetBaseline(); // the timeline jumped — re-baseline
  }
  // ...
});
```

#### Using it for video playback alignment

The rule is: **never correct when the correction costs more than the error**. Seeking discards the buffer and refetches segments (= playback stops), so never use it to fix small drift.

```tsx
const clock = useServerClock({ require: 'media' });

useFrame(() => {
  if (!clock.trustworthy) return; // not accurate enough — give up syncing (keep playing)
  const target = ((clock.now() - epoch) / 1000) % duration;
  const diff = target - video.currentTime;
  if (Math.abs(diff) < 0.3) {
    video.playbackRate = 1; // dead band. Forgetting to reset causes endless oscillation
    return;
  }
  if (Math.abs(diff) < 5) {
    video.playbackRate = 1 + Math.sign(diff) * 0.05; // absorb without stopping the video
    return;
  }
  if (isBuffered(video, target)) video.currentTime = target; // seek only within the buffer
  // outside the buffer: do nothing (playback continuity beats sync)
});
```

:::warning[Not suitable where fairness matters]
Do not use this for buzzer contests or finish-line judgments. The error from asymmetric network paths cannot be detected client-side and stays nearly constant within a session, so it never averages out over repeated rounds (= the same person wins every time depending on their connection). Adjudicate outcomes on the server side instead.
:::

:::note[Behavior in development]
In development the default implementation is used (`synced: false`, `now()` is the local clock), so `trustworthy` is always `false`. To exercise sync logic during development, inject a fake synced implementation into `XRiftProvider` in your dev entry:

```tsx
<XRiftProvider
  baseUrl="/"
  serverClockImplementation={{
    now: () => Date.now(),
    uncertainty: 10,
    synced: true,
    timeJumpCount: 0,
    lastTimeJumpMs: 0,
  }}
>
```
:::

Available in `@xrift/world-components` **0.47.0 and later**.

---

### useSharedFile

A hook for uploading, listing, locking (deletion protection), updating, and deleting shared files within an instance. Allows uploading images and documents from within the 3D space for sharing with other users.

```tsx
import { useSharedFile } from '@xrift/world-components';

function MyComponent() {
  const { uploadSharedFile, getSharedFiles, setSharedFileLock, updateSharedFile } = useSharedFile();

  const handleUpload = async (file: File) => {
    const result = await uploadSharedFile(file, (progress) => {
      console.log(`${progress}%`);
    });
    console.log('URL:', result.publicUrl);
    // Lock right after upload to prevent accidental deletion
    await setSharedFileLock(result.id, true);
  };
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `uploadSharedFile` | `(file: File, onProgress?: (progress: number) => void, options?: UploadSharedFileOptions) => Promise<SharedFileInfo>` | Upload a file |
| `getSharedFiles` | `() => Promise<SharedFileInfo[]>` | Get the list of shared files |
| `setSharedFileLock` | `(fileId: string, locked: boolean) => Promise<SharedFileInfo>` | Set the lock state (deletion protection) |
| `updateSharedFile` | `(fileId: string, updates: UpdateSharedFileParams) => Promise<SharedFileInfo>` | Update file info (fileName / description / metadata) |
| `deleteSharedFile` | `(fileId: string) => Promise<void>` | Delete a file |

#### SharedFileInfo

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Unique file ID |
| `fileName` | `string` | File name |
| `contentType` | `string` | MIME type |
| `fileSize` | `number` | File size in bytes |
| `publicUrl` | `string` | Public URL |
| `locked` | `boolean` | Whether the file is locked (deletion protection) |
| `description` | `string \| null` | Description text |
| `metadata` | `Record<string, string> \| null` | Structured metadata |
| `createdAt` | `string` | Creation date (ISO 8601) |

#### UploadSharedFileOptions

Optional information that can be attached at upload time.

| Property | Type | Description |
|----------|------|-------------|
| `description` | `string` | Description text (up to 500 characters) |
| `metadata` | `Record<string, string>` | Flat key-value metadata (up to 20 entries, keys 1-64 characters, values up to 500 characters) |

#### UpdateSharedFileParams

Update payload for `updateSharedFile`. Pass `null` for `description` / `metadata` to clear them.

| Property | Type | Description |
|----------|------|-------------|
| `fileName` | `string` | File name |
| `description` | `string \| null` | Description text (`null` to clear) |
| `metadata` | `Record<string, string> \| null` | Metadata (`null` to clear) |

:::note
A locked file (`locked: true`) rejects both deletion via `deleteSharedFile` and updates via `updateSharedFile`. To delete or update a locked file, unlock it first with `setSharedFileLock(fileId, false)`.
:::

#### Usage Examples

##### Upload Images and List Files

```tsx
import { useSharedFile, useFileInput, Interactable } from '@xrift/world-components'
import { useCallback, useState } from 'react'

function SharedFileUploader() {
  const { uploadSharedFile, getSharedFiles } = useSharedFile()
  const { requestFileInput } = useFileInput()
  const [status, setStatus] = useState('')

  const handleUpload = useCallback(() => {
    requestFileInput({
      id: 'shared-file-upload',
      accept: 'image/*',
      maxSize: 10 * 1024 * 1024, // 10MB
      onSelect: async (files) => {
        const file = files[0]
        if (!file) return
        try {
          const result = await uploadSharedFile(file, (progress) => {
            setStatus(`Uploading: ${progress}%`)
          })
          setStatus(`Done: ${result.fileName}`)
        } catch (e) {
          setStatus(`Error: ${e instanceof Error ? e.message : String(e)}`)
        }
      },
    })
  }, [requestFileInput, uploadSharedFile])

  const handleList = useCallback(async () => {
    const files = await getSharedFiles()
    setStatus(`${files.length} files`)
  }, [getSharedFiles])

  return (
    <>
      <Interactable id="upload-btn" onInteract={handleUpload} interactionText="Upload">
        <mesh>
          <boxGeometry args={[1, 0.5, 0.1]} />
          <meshStandardMaterial color="#d4a017" />
        </mesh>
      </Interactable>
      <Interactable id="list-btn" onInteract={handleList} interactionText="List Files">
        <mesh position={[1.5, 0, 0]}>
          <boxGeometry args={[1, 0.5, 0.1]} />
          <meshStandardMaterial color="#c47f17" />
        </mesh>
      </Interactable>
    </>
  )
}
```

##### Upload with Description / Metadata and Lock

For use cases like permanently exhibiting visitor-uploaded files, attach a description and metadata at upload time, then lock the file immediately to prevent accidental deletion.

```tsx
import { useSharedFile } from '@xrift/world-components'

function ExhibitUploader() {
  const { uploadSharedFile, setSharedFileLock, updateSharedFile, deleteSharedFile } = useSharedFile()

  const handleExhibitUpload = async (file: File) => {
    // Upload with description and metadata
    const result = await uploadSharedFile(file, undefined, {
      description: 'Exhibit A',
      metadata: { exhibit: 'pedestal-1' },
    })

    // Lock right after upload to prevent accidental deletion
    await setSharedFileLock(result.id, true)

    return result.publicUrl
  }

  const handleUpdateDescription = async (fileId: string) => {
    // Locked files cannot be updated: unlock, update, then re-lock
    await setSharedFileLock(fileId, false)
    await updateSharedFile(fileId, { description: 'Exhibit B' })
    await setSharedFileLock(fileId, true)
  }

  const handleRemoveExhibit = async (fileId: string) => {
    // Remove the exhibit and delete the file itself (unlock first)
    await setSharedFileLock(fileId, false)
    await deleteSharedFile(fileId)
  }

  // ...
}
```

---

### useSpawnPoint

A hook for the platform side to retrieve spawn point information.

```tsx
import { useSpawnPoint } from '@xrift/world-components';

function MyPlatform() {
  const spawnPoint = useSpawnPoint();
  // spawnPoint: { position: [x, y, z], yaw: number }
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `position` | `[number, number, number]` | Spawn position |
| `yaw` | `number` | Orientation at spawn (degrees) |

:::note[Usage]
This hook is intended for use on the xrift-frontend (platform) side. World developers should use the `SpawnPoint` component.
:::

---

### useTeleport

A hook for teleporting your own avatar to a specified position. Supports use cases such as portals, elevators, and warp zones.

```tsx
import { useTeleport } from '@xrift/world-components';

function MyComponent() {
  const { teleport } = useTeleport();

  const handleTeleport = useCallback(() => {
    teleport({ position: [50, 0, 30], yaw: 180 });
  }, [teleport]);
}
```

#### API

```typescript
interface TeleportDestination {
  position: [number, number, number]
  yaw?: number // Degrees (0-360). Maintains current orientation when omitted
}

const { teleport } = useTeleport()
```

#### Parameters (TeleportDestination)

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `position` | `[number, number, number]` | Yes | Teleport destination coordinates [x, y, z] |
| `yaw` | `number` | No | Orientation after teleport (degrees 0-360). Maintains current orientation when omitted |

#### Usage Example

##### Teleport with a Portal

```tsx
import { useTeleport, Interactable } from '@xrift/world-components'
import { useCallback } from 'react'

function MyWorld() {
  const { teleport } = useTeleport()

  const handlePortal = useCallback(() => {
    teleport({ position: [50, 0, 30], yaw: 180 })
  }, [teleport])

  return (
    <Interactable id="portal" onInteract={handlePortal}>
      <mesh>
        <torusGeometry />
        <meshStandardMaterial color="purple" />
      </mesh>
    </Interactable>
  )
}
```

:::tip[Omitting yaw]
When `yaw` is omitted, the player's current orientation is maintained after teleporting. Only specify it when you want the player to face a specific direction.
:::

---

### useUsers

A hook to retrieve information and location of users participating in the world. You can access information about yourself (local user) and other participants (remote users).

```tsx
import { useUsers } from '@xrift/world-components';

function ParticipantCount() {
  const { localUser, remoteUsers, getMovement, getLocalMovement } = useUsers();

  const totalCount = (localUser ? 1 : 0) + remoteUsers.length;

  return (
    <div>
      <p>Participants: {totalCount}</p>
    </div>
  );
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `localUser` | `User \| null` | Information about yourself |
| `remoteUsers` | `User[]` | Array of information about other participants |
| `getMovement` | `(id: string) => PlayerMovement \| undefined` | Retrieve location information of a specific user |
| `getLocalMovement` | `() => PlayerMovement` | Retrieve your own location information |
| `getAvatarHeight?` | `(id: string) => AvatarHeight \| undefined` | Retrieve avatar height information of a specific user |
| `getLocalAvatarHeight?` | `() => AvatarHeight` | Retrieve your own avatar height information |

#### User Type

```typescript
interface User {
  id: string;              // User ID
  displayName: string;     // Display name
  avatarUrl: string | null; // Avatar icon URL
  isGuest: boolean;        // Whether the user is a guest
}
```

#### PlayerMovement Type

```typescript
interface PlayerMovement {
  position: { x: number; y: number; z: number };
  direction: { x: number; z: number };
  horizontalSpeed: number;
  verticalSpeed: number;
  rotation: { yaw: number; pitch: number };
  isGrounded: boolean;
  isJumping: boolean;
  isInVR?: boolean;
  vrTracking?: VRTrackingData;
}
```

#### AvatarHeight Type

```typescript
interface AvatarHeight {
  height: number;    // Full height of the avatar (meters)
  eyeHeight: number; // Height from ground to the avatar's eye position (meters)
}
```

:::note[Default Values]
If the platform does not implement `getAvatarHeight` / `getLocalAvatarHeight`, default values of `height: 1.5` and `eyeHeight: 1.35` are returned. Since these are optional properties, use optional chaining (`?.`) when calling them.
:::

#### Retrieving Position in useFrame

`getMovement()` and `getLocalMovement()` can be called every frame within `useFrame`. These functions allow retrieving the latest position information without triggering re-renders.

```tsx
import { useUsers } from '@xrift/world-components';
import { useFrame } from '@react-three/fiber';
import { useRef } from 'react';
import { Group } from 'three';

function FollowCamera() {
  const groupRef = useRef<Group>(null);
  const { getLocalMovement } = useUsers();

  useFrame(() => {
    const movement = getLocalMovement();
    if (!groupRef.current) return;

    // Place an object slightly above your position
    groupRef.current.position.set(
      movement.position.x,
      movement.position.y + 3,
      movement.position.z
    );
  });

  return (
    <group ref={groupRef}>
      <pointLight intensity={1} />
    </group>
  );
}
```

#### Use Cases

##### Display HUD above User's Head

```tsx
import { useUsers } from '@xrift/world-components';
import { useFrame } from '@react-three/fiber';
import { useRef } from 'react';
import { Group } from 'three';
import { Text } from '@react-three/drei';

function UserHUD({ user, getMovement, getAvatarHeight }) {
  const groupRef = useRef<Group>(null);

  useFrame(() => {
    const movement = getMovement(user.id);
    if (!movement || !groupRef.current) return;

    // Get the avatar's height and place HUD above the head
    const avatarHeight = getAvatarHeight?.(user.id);
    const headOffset = (avatarHeight?.height ?? 1.5) + 0.2;

    groupRef.current.position.set(
      movement.position.x,
      movement.position.y + headOffset,
      movement.position.z
    );
  });

  return (
    <group ref={groupRef}>
      <Text fontSize={0.2}>{user.displayName}</Text>
    </group>
  );
}

function UserHUDs() {
  const { remoteUsers, getMovement, getAvatarHeight } = useUsers();

  return (
    <>
      {remoteUsers.map(user => (
        <UserHUD key={user.id} user={user} getMovement={getMovement} getAvatarHeight={getAvatarHeight} />
      ))}
    </>
  );
}
```

##### Detect Nearby Users

```tsx
import { useUsers } from '@xrift/world-components';
import { useFrame } from '@react-three/fiber';
import { useState } from 'react';

function ProximityDetector() {
  const { remoteUsers, getMovement, getLocalMovement } = useUsers();
  const [nearbyUsers, setNearbyUsers] = useState<string[]>([]);

  useFrame(() => {
    const myPos = getLocalMovement().position;
    const nearby: string[] = [];

    remoteUsers.forEach(user => {
      const movement = getMovement(user.id);
      if (!movement) return;

      const distance = Math.sqrt(
        Math.pow(myPos.x - movement.position.x, 2) +
        Math.pow(myPos.y - movement.position.y, 2) +
        Math.pow(myPos.z - movement.position.z, 2)
      );

      if (distance < 5) {
        nearby.push(user.displayName);
      }
    });

    // Update only if the array content changes
    if (JSON.stringify(nearby) !== JSON.stringify(nearbyUsers)) {
      setNearbyUsers(nearby);
    }
  });

  return null;
}
```

##### Calculate Distance Between Users

```tsx
import { useUsers } from '@xrift/world-components';
import { useFrame } from '@react-three/fiber';
import { useRef } from 'react';
import { Line } from '@react-three/drei';

function DistanceLine({ targetUser, getMovement, getLocalMovement }) {
  const lineRef = useRef<any>(null);

  useFrame(() => {
    const myPos = getLocalMovement().position;
    const targetMovement = getMovement(targetUser.id);
    if (!targetMovement || !lineRef.current) return;

    lineRef.current.geometry.setPositions([
      myPos.x, myPos.y + 1, myPos.z,
      targetMovement.position.x, targetMovement.position.y + 1, targetMovement.position.z
    ]);
  });

  return (
    <Line
      ref={lineRef}
      points={[[0, 0, 0], [0, 0, 0]]}
      color="yellow"
      lineWidth={2}
    />
  );
}
```

:::tip[Performance Hint]
`getMovement()` and `getLocalMovement()` are safe to call every frame within `useFrame`. They return internally cached values, so the performance impact is minimal.
:::

:::note[remoteUsers Update Timing]
The `remoteUsers` array is updated only when users join or leave. Changes in user positions do not trigger re-renders. Always use `getMovement()` to retrieve position information.
:::

---

### useViewpoint

Returns whether your own camera is in first person or third person. On PC and mobile, players switch between first and third person with the mouse wheel (two-finger pinch on mobile). Use it to vary what you show — for example, hiding a head-mounted effect (goggle frame, headgear) in third person, or showing a marker above your own head only in third person.

```tsx
import { useViewpoint } from '@xrift/world-components';

// Show a goggle frame only in first person, and an arrow above your head in third person
function MyHeadEffect() {
  const { isThirdPerson } = useViewpoint();
  return isThirdPerson ? <ArrowAboveMe /> : <GogglesFrame />;
}
```

For per-frame logic, use `getViewpoint()`, which returns the latest value without waiting for a re-render.

```tsx
import { useViewpoint } from '@xrift/world-components';
import { useFrame } from '@react-three/fiber';
import { useRef } from 'react';
import { BackSide, type Mesh } from 'three';

// Tint the area around your eyes (hidden in third person, where it would cover your own avatar)
function VisorTint() {
  const { getViewpoint } = useViewpoint();
  const tint = useRef<Mesh>(null);

  useFrame(({ camera }) => {
    if (!tint.current) return;
    tint.current.position.copy(camera.position);
    tint.current.visible = getViewpoint() === 'first-person';
  });

  return (
    <mesh ref={tint}>
      <sphereGeometry args={[0.3, 16, 16]} />
      <meshBasicMaterial color="orange" transparent opacity={0.15} side={BackSide} depthWrite={false} />
    </mesh>
  );
}
```

#### Returns

| Property | Type | Description |
|----------|------|-------------|
| `viewpoint` | `'first-person' \| 'third-person'` | The current viewpoint. Triggers a re-render when it changes |
| `isThirdPerson` | `boolean` | Whether the viewpoint is third person (`viewpoint === 'third-person'`) |
| `getViewpoint` | `() => 'first-person' \| 'third-person'` | Returns the current viewpoint. **A function, not a value** — call it from `useFrame` without re-rendering; it is correct from the very frame the viewpoint switches |

#### When it returns first person

It returns `'first-person'` in the following cases, even if the player has chosen third person:

- **VR**: VR is always first person
- **While previewing in camera mode (photo capture)**: the view temporarily switches to a separate capture camera, but the player's viewpoint is still first person. This keeps your world's effects from switching at the moment of capture and disappearing from the photo

`DevEnvironment` has no third-person view, so it is always `'first-person'` during local development.

:::caution[Supported versions]
Available in `@xrift/world-components` 0.58.0 and later.
:::

---

### useVoiceVolumeOverride

A hook that sets how loud each other participant's voice is. Use it to make people on a stage clear even from distant seats, or to silence the audience.

:::caution[It only changes what you hear]
`setOverride(userId, volume)` only changes **how loud that person sounds on the device that called it**. It is not synced to anyone else. Passing your own id does not make your voice louder for everyone.

To change what everyone hears, have every client look at the other participants' positions and decide the override for each of them. Positions are already synced to everyone, so you don't need to sync who enters or leaves the stage.
:::

This example makes people on the stage clearly audible from anywhere. Place one inside your `World`, and it runs on each participant's device.

```tsx
import { useUsers, useVoiceVolumeOverride } from '@xrift/world-components';
import { useEffect } from 'react';

// Stage area (world coordinates)
const STAGE = { minX: -3, maxX: 3, minZ: -8, maxZ: -4 };

const isOnStage = (position: { x: number; z: number } | undefined) =>
  position !== undefined &&
  position.x > STAGE.minX &&
  position.x < STAGE.maxX &&
  position.z > STAGE.minZ &&
  position.z < STAGE.maxZ;

export function StageVoice() {
  const { remoteUsers, getMovement } = useUsers();
  const { setOverride, clearOverride, clearAll, getOverrides } = useVoiceVolumeOverride();

  useEffect(() => {
    const update = () => {
      remoteUsers.forEach((user) => {
        const onStage = isOnStage(getMovement(user.id)?.position);
        // Each call rebuilds the list, so call only when something changed
        if (onStage === getOverrides().has(user.id)) return;
        if (onStage) setOverride(user.id, 1);
        else clearOverride(user.id);
      });
    };

    update();
    // useFrame stops while another tab is in front, so use a timer
    const intervalId = window.setInterval(update, 200);
    return () => {
      window.clearInterval(intervalId);
      // Overrides outlive this component, so remove them yourself
      clearAll();
    };
  }, [remoteUsers, getMovement, setOverride, clearOverride, clearAll, getOverrides]);

  return null;
}
```

:::tip[To separate conversations by room]
Use [`RoomZone`](#roomzone). Setting the volume to `0` still sends the voice to the other person's device, and doesn't separate chat or screen sharing. You can use this hook inside a room too, to change how loud people sound.
:::

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `setOverride` | `(userId: string, volume: number) => void` | Override how loud the given user sounds to you (`0` to `1`) |
| `clearOverride` | `(userId: string) => void` | Remove the override for the given user and return to distance-based volume |
| `clearAll` | `() => void` | Remove all overrides |
| `getOverrides` | `() => ReadonlyMap<string, number>` | Get the current overrides (userId → volume) |

#### Notes

- **`volume` is clamped to `0`–`1`**. `0` is silent, and `1` is as loud as someone right next to you. You can't go above `1`
- **While an override is set, its value replaces distance attenuation**. The voice doesn't get quieter as you move away, or louder as you get closer
- **Call `clearAll()` on unmount**. Overrides are not removed just because the component that set them unmounts. They keep applying to those people
- It affects voice chat and the chat readout. Screen share audio and the chat text itself don't change
- People in a different room ([`RoomZone`](#roomzone)) stay silent even if you set an override
- It does nothing in `DevEnvironment` (`getOverrides()` stays empty even after `setOverride`). There are no other participants there either, so check it by entering the uploaded world with two or more people

:::note[Migration from old name]
Renamed from `useAudioVolume` to `useVoiceVolumeOverride` in v0.34.0. The old name is still available as `@deprecated` but migration to the new name is recommended.
:::

---

### useWorld

A hook that provides world information retrieval.

```tsx
import { useWorld } from '@xrift/world-components'

function MyComponent() {
  const { info } = useWorld('target-world-id')

  if (!info) return null

  return (
    <mesh>
      {/* World name: {info.name} */}
    </mesh>
  )
}
```

#### Arguments

| Argument | Type | Description |
|-----|------|-------------|
| `worldId` | `string` | ID of the world to retrieve |

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `info` | `WorldInfo \| null` | World information (null before fetching) |

#### WorldInfo Type

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | World ID |
| `name` | `string` | World name |
| `description` | `string \| null` | Description |
| `thumbnailUrl` | `string \| null` | Thumbnail URL |
| `isPublic` | `boolean` | Whether it is public |
| `instanceCount` | `number` | Number of instances |
| `totalVisitCount` | `number` | Total visit count |
| `uniqueVisitorCount` | `number` | Unique visitor count |
| `favoriteCount` | `number` | Favorite count |
| `owner` | `{ id, displayName, userIconUrl? }` | Owner information (optional) |
| `permissions` | `{ allowedDomains: string[], allowedCodeRules: string[] } \| undefined` | Permissions required by the world ([details](/guides/configuration#permissions)) |

---

### useWorldAudio

A hook that returns the output for world sound: an `AudioContext` and the node to connect to (v0.76.0+). When you play BGM or sound effects with Web Audio, use this instead of `new AudioContext()` and `context.destination`.

Sound connected here follows the "World volume" that each player sets in their settings. The `AudioContext` is a single one shared with the platform, so it does not multiply however many sounds you play (each `AudioContext` takes an OS audio output, and with many of them some sounds go silent on some devices).

```tsx
import { useLoader } from '@react-three/fiber';
import { useWorldAudio, useXRift } from '@xrift/world-components';
import { useEffect } from 'react';
import { AudioLoader } from 'three';

// Loop public/bgm.mp3
function Bgm() {
  const { baseUrl } = useXRift();
  const { getContext, getDestination } = useWorldAudio();
  const buffer = useLoader(AudioLoader, `${baseUrl}bgm.mp3`);

  useEffect(() => {
    const source = getContext().createBufferSource();
    source.buffer = buffer;
    source.loop = true;
    source.connect(getDestination()); // Connect here, not to context.destination
    source.start();

    return () => {
      // Clean up by stopping and disconnecting. Never close() the AudioContext
      source.stop();
      source.disconnect();
    };
  }, [buffer, getContext, getDestination]);

  return null;
}
```

For sound effects, create an `AudioBufferSourceNode` each time you play one (it is single-use).

```tsx
import { useLoader } from '@react-three/fiber';
import { Interactable, useWorldAudio, useXRift } from '@xrift/world-components';
import { useCallback } from 'react';
import { AudioLoader } from 'three';

function Bell() {
  const { baseUrl } = useXRift();
  const { getContext, getDestination } = useWorldAudio();
  const buffer = useLoader(AudioLoader, `${baseUrl}bell.mp3`);

  const handleInteract = useCallback(() => {
    const source = getContext().createBufferSource();
    source.buffer = buffer;
    source.connect(getDestination());
    source.start();
  }, [buffer, getContext, getDestination]);

  return (
    <Interactable id="bell" onInteract={handleInteract} interactionText="Ring">
      <mesh>
        <sphereGeometry args={[0.3]} />
        <meshStandardMaterial color="gold" />
      </mesh>
    </Interactable>
  );
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `getContext` | `() => AudioContext` | The `AudioContext` for world sound (shared with the platform) |
| `getDestination` | `() => AudioNode` | The node to connect sound to. Use it instead of `context.destination` |

#### Notes

- **Do not create your own `AudioContext` with `new AudioContext()`.** The platform still applies the volume if you do, but `useWorldAudio` is the reliable way
- **Do not call `close()` / `suspend()`.** The `AudioContext` is shared, so other sounds would stop too. Clean up with `stop()` / `disconnect()` on your nodes
- **Playing an `<audio>` element or `new Audio()` directly with `play()` ignores the "World volume"** (and `volume` has no effect on iOS). If you use one, connect it to the output with `getContext().createMediaElementSource(audio)`
- Sound from `VideoScreen` / `VideoPlayer` / `LiveVideoPlayer` / `Video180Sphere` goes to this output automatically from v0.76.0
- three's `PositionalAudio` (including drei's `PositionalAudio`) works as is. On the platform it follows the "World volume"
- Browsers do not play sound before the player interacts with the page. In production, the click to enter the instance takes care of that. In `DevEnvironment`, click the screen once before checking sound
- The `AudioContext` is shared, so you cannot choose its sample rate

---

### useWorldStorage

A hook that provides world-scoped persistent key-value storage (World Storage). Persist rankings, in-world currency, registration data, and more across instances.

```tsx
import { useWorldStorage } from '@xrift/world-components';

function MyComponent() {
  const storage = useWorldStorage();

  const saveProgress = async () => {
    // Shared KV (one shared value per world)
    await storage.shared.set('event_phase', 'chapter-2');
    const visits = await storage.shared.increment('total_visits', 1);

    // Per-player KV (you can only write your own values)
    await storage.player.set('coins', 340);
    const coins = await storage.player.get('coins');
  };
}
```

#### Return Value

| Property | Type | Description |
|----------|------|-------------|
| `shared` | `SharedWorldStorage` | Shared KV (one shared value per world). Any authenticated user in the instance can write |
| `player` | `PlayerWorldStorage` | Per-player KV. Writes are limited to your own values; reads can access other users' values |

#### SharedWorldStorage

| Method | Type | Description |
|--------|------|-------------|
| `get` | `(key: string) => Promise<unknown>` | Get a value. Returns `undefined` if it does not exist |
| `list` | `() => Promise<WorldStorageEntry[]>` | Get all keys and values |
| `set` | `(key: string, value: unknown) => Promise<void>` | Save a value |
| `increment` | `(key: string, delta: number) => Promise<number>` | Add to a numeric value and return the result (no lost updates under concurrency) |
| `delete` | `(key: string) => Promise<void>` | Delete a value (idempotent) |

#### PlayerWorldStorage

| Method | Type | Description |
|--------|------|-------------|
| `get` | `(key: string, options?: { userId?: string }) => Promise<unknown>` | Get a value. Pass `userId` to read another user's value |
| `list` | `(options?: { userId?: string }) => Promise<WorldStorageEntry[]>` | Get all keys and values. Pass `userId` to read another user's values |
| `set` | `(key: string, value: unknown) => Promise<void>` | Save your own value |
| `increment` | `(key: string, delta: number) => Promise<number>` | Add to your own numeric value and return the result |
| `delete` | `(key: string) => Promise<void>` | Delete your own value (idempotent) |

#### Constraints and Guidelines

| Item | Details |
|------|---------|
| When to save | Save at game-event milestones. For per-frame sync, use volatile state sync such as `useInstanceState` |
| Capacity | 10MB total per world / 100KB per entry |
| Key count | 256 shared keys / 64 keys per user |
| Key format | `/^[A-Za-z0-9_.\-:]{1,128}$/` |
| Rate limit | Writes are limited to 30 per minute per user |
| Reads | Public (readable via API without authentication). **Never store secrets** |
| Guests | Read-only (writes throw a `WorldStorageError`) |
| Addition | For currency / scores, use `increment` instead of `set` |

#### WorldStorageError

Failed operations throw a `WorldStorageError`. Use the `code` property to determine the cause.

| Code | Description |
|------|-------------|
| `QUOTA_EXCEEDED` | Total world capacity (10MB) exceeded |
| `LIMIT_EXCEEDED` | Key count limit exceeded (shared: 256 keys / per user: 64 keys) |
| `ENTRY_TOO_LARGE` | Entry size limit (100KB) exceeded |
| `TYPE_MISMATCH` | The existing value targeted by `increment` is not a number |
| `INVALID_KEY` | Invalid key format |
| `NOT_IN_WORLD` | Writing while not in a world instance |
| `RATE_LIMITED` | Rate limit exceeded |
| `UNAUTHORIZED` | Writing while unauthenticated (guest) |
| `UNKNOWN` | Other errors |

#### Usage Examples

##### Visit Counter

```tsx
import { useWorldStorage, Interactable } from '@xrift/world-components'
import { Text } from '@react-three/drei'
import { useEffect, useState } from 'react'

function VisitCounter() {
  const storage = useWorldStorage()
  const [visits, setVisits] = useState<number | null>(null)

  useEffect(() => {
    // Count up once on entry
    storage.shared.increment('total_visits', 1).then(setVisits)
  }, [storage])

  return (
    <Text position={[0, 2, 0]} fontSize={0.2} color="white">
      {visits === null ? '...' : `Total visits: ${visits}`}
    </Text>
  )
}
```

##### Per-Player Coin Management

```tsx
import { useWorldStorage, WorldStorageError } from '@xrift/world-components'

function useCoins() {
  const storage = useWorldStorage()

  const addCoins = async (amount: number) => {
    try {
      // Use increment so concurrent additions are not lost
      return await storage.player.increment('coins', amount)
    } catch (e) {
      if (e instanceof WorldStorageError && e.code === 'UNAUTHORIZED') {
        console.log('Guests cannot write')
        return null
      }
      throw e
    }
  }

  return { addCoins }
}
```

:::note
World Storage is persistent storage. For values that change every frame, use `useInstanceState` / `useInstanceEvent` for synchronization, and save to World Storage only at game-event milestones (e.g. on clear, on purchase).
:::

---

## Constants

### LAYERS

Constants utilizing Three.js's layer system. Used for configuring layers on cameras and Raycasters.

```typescript
import { LAYERS } from '@xrift/world-components';
```

| Constant | Value | Description |
|----------|-------|-------------|
| `LAYERS.DEFAULT` | `0` | Default layer (all objects belong to this layer initially) |
| `LAYERS.FIRST_PERSON_ONLY` | `9` | First-person view only (for VRMFirstPerson) |
| `LAYERS.THIRD_PERSON_ONLY` | `10` | Third-person view only (for VRMFirstPerson) |
| `LAYERS.INTERACTABLE` | `11` | Interactable objects (Raycast targets) |
| `LAYERS.GRABBABLE` | `14` | Grabbable objects (Raycast targets for `Grabbable`) |

#### Related Types

```typescript
type LayerName = 'DEFAULT' | 'FIRST_PERSON_ONLY' | 'THIRD_PERSON_ONLY' | 'INTERACTABLE' | 'GRABBABLE';
type LayerNumber = 0 | 9 | 10 | 11 | 14;
```

#### Use Cases

- Setting layers for detecting interaction targets with Raycaster
- Switching between first-person/third-person views in VR mode