---
sidebar_position: 3
---

# Supported Devices (PC, Mobile, VR)

Visitors can join the same XRift instance from PC, mobile (smartphones and tablets), and VR headsets. Build your world so that it **works on at least both PC and mobile**. Support VR as far as you can.

| Device | Support | Main controls |
|--------|---------|---------------|
| PC | Required (recommended) | Mouse and keyboard. Aim with the center crosshair and click |
| Mobile | Required (recommended) | Touch. Move with the virtual joystick |
| VR | As far as possible | Controllers. Aim with the ray and pull the trigger |

If you only test on PC, you can easily end up with a world that cannot be operated on mobile and shows nothing in VR. The two common causes are below.

## Don't rely on custom keyboard shortcuts

Mobile and VR have no keyboard. Features built with `window.addEventListener('keydown')` cannot be used at all outside PC. Also, keys such as W / A / S / D, Space, Q / E, G, H, and Esc are used by the platform's own controls and will conflict with your shortcuts.

Use mechanisms that deliver input in the same form on every device instead.

- **Buttons and switches**: build them with [`Interactable`](/world-components/components/#interactable). It responds to clicks on PC, touch on mobile, and controllers in VR
- **Driving vehicles**: use `onControlInput` on [`Seat` / `Vehicle`](/world-components/components/#seat). Keyboard, virtual joystick, and thumbstick input all arrive in the same form
- **Text entry**: use [`TextInput`](/world-components/components/#textinput). **Confirmation dialogs**: use [`useConfirm`](/world-components/components/#useconfirm)

Adding shortcuts is fine. But make the same action available through `Interactable` or similar, and keep shortcuts as a convenience for PC users.

:::caution[Grabbable doesn't work with hand tracking]
Grabbing with [`Grabbable`](/world-components/components/#grabbable) works on PC (pointer lock and crosshair), on smartphones and tablets (Grab / Release button), and in VR (controller grip). It doesn't work with hand tracking, so don't make an action that is required to progress in your world depend on `Grabbable` alone.
:::

## Put HUDs and UI in 3D space, not in the DOM

A HUD built with your own DOM (HTML elements) has these problems:

- **It breaks on mobile**: the screen is small and switches between portrait and landscape. It also overlaps the platform's virtual joystick and buttons
- **It is invisible in VR**: only the 3D scene is rendered in VR, so DOM elements are not shown at all

Place UI such as scores, instructions, and menus as objects in 3D space.

- Use `Text` from `@react-three/drei` for text, and `@react-three/uikit` for panels and menus (both are shared with the host)
- Load fonts with [`useDefaultFont`](/world-components/components/#usedefaultfont) to display Japanese text
- Wrap UI in [`BillboardY`](/world-components/components/#billboardy) to keep it facing the player
- Wrap it in `Interactable` to make it a button

## Test mobile controls locally

Open the `npm run dev` page with Chrome DevTools device mode (touch) to get the same virtual joystick and buttons (grab / release, interact, jump) as production (`@xrift/world-components` 0.71.0+). Drag on the screen to look around. You can also open it from a smartphone on the same LAN with `npm run dev -- --host`.

## Test VR locally

Use the "🥽 Enter VR" button at the top right of the `npm run dev` page to enter VR without uploading (`@xrift/world-components` 0.67.0+; up to 0.73.x it is the "VR に入る" button at the bottom).

- **No headset needed**: on `localhost`, an emulator (Meta Quest 3) is installed and you move the controllers from its control panel
- **On a headset**: WebXR requires HTTPS, so start with `npm run dev:vr` and open `https://<your PC's IP>:5173` in the headset browser (the certificate is self-signed; continue past the warning)

| Action | Controller |
|--------|------------|
| Move | Left stick |
| Turn | Right stick (45° steps) |
| Jump / stand up from a seat | A |
| Interact | Trigger (pinch with hand tracking) |
| Grab (`Grabbable`) | Grip (0.68.0+) |

For projects created from an older template, update two things:

- `npm run dev:vr` is a template script. Install `@vitejs/plugin-basic-ssl` and add `basicSsl()` to `vite.config.ts` only when running `vite --host --mode https`
- If `react` / `react-dom` are older than 19.2.6, the emulator control panel does not appear. Upgrade within 19.2 (for example `~19.2.8`); 19.3 is not supported by `@react-three/fiber`

## Checklist before publishing

- [ ] Every feature is reachable without a keyboard
- [ ] No DOM UI is overlaid on the screen
- [ ] Text and UI live in 3D space and are large enough to read on a smartphone screen
- [ ] No action required to progress depends on `Grabbable` alone
- [ ] With local device mode or a real smartphone, the world is playable with mobile controls alone
- [ ] (If possible) Using the local "Enter VR" button or a headset, you can see and operate the UI in VR
