# Safetly Pay

**A mobile wallet prototype with a transaction dashboard and camera-based QR scanning.**

I built Safetly Pay to explore how a mobile wallet could bring a balance, recent activity, and a QR scanner into one app. The dashboard uses sample data in Moroccan dirhams (MAD). The prototype focuses on the wallet interface and QR interaction.

## What I built

| Feature | What it does |
| --- | --- |
| **Wallet dashboard** | Shows a sample balance in MAD and a scrollable history of sent and received transactions. |
| **QR scanner** | Opens the camera from the bottom navigation, handles camera permissions, and displays scanned text. |
| **Reusable mobile UI** | Uses shared components for cards, buttons, icons, and navigation to keep the dashboard and scanner consistent. |

The transaction history is demonstration data. The QR flow reads codes, and the prototype does not process payments or move money.

## Tech stack

| Area | Technologies |
| --- | --- |
| App framework | React Native, Expo, TypeScript |
| Navigation | Expo Router |
| UI and styling | React Native Reusables, NativeWind, Tailwind CSS |
| Camera and QR scanning | Expo Camera |
| Icons | Lucide React Native |

## Design focus

The home screen makes the balance and recent activity visible at a glance. A dedicated scanner screen gives the camera room and handles permission prompts within the flow.
