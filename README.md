# Smoke Tracker Public

Smoke Tracker is a private mobile app project for tracking smoking habits, targets, costs, health progress, widgets, cloud backup, and game-based motivation.

This public repository is intentionally docs and media only. It gives a quick view into the product, architecture, and shipped UI without exposing private source code, sibling packages, production configuration, or release automation.

## Product Snapshot

- Fast logging for cigarettes, vapes, and custom items.
- Daily targets, trend analytics, health milestones, and cost visibility.
- Home screen widgets for quick status and logging.
- Quests, rewards, and embedded mini-games for motivation.
- Local-first data handling with optional encrypted Google Drive backup.
- Multi-language UI, including left-to-right and right-to-left layouts.

## Screenshots

Raw English app captures are included in [media](./media).

### Phone

<table>
  <thead>
    <tr>
      <th width="25%">Home</th>
      <th width="25%">Analytics</th>
      <th width="25%">Logs</th>
      <th width="25%">Targets</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="./media/phone_en_home_light.png" alt="Phone home screen" width="100%"></td>
      <td><img src="./media/phone_en_analytics_light.png" alt="Phone analytics screen" width="100%"></td>
      <td><img src="./media/phone_en_logs_light.png" alt="Phone logs screen" width="100%"></td>
      <td><img src="./media/phone_en_targets_light.png" alt="Phone targets screen" width="100%"></td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th width="25%">Items</th>
      <th width="25%">Widgets</th>
      <th width="25%">Games</th>
      <th width="25%">Dark Home</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="./media/phone_en_items_light.png" alt="Phone items screen" width="100%"></td>
      <td><img src="./media/phone_en_widgets_light.png" alt="Phone widgets screen" width="100%"></td>
      <td><img src="./media/phone_en_games_light.png" alt="Phone games screen" width="100%"></td>
      <td><img src="./media/phone_en_home_dark.png" alt="Phone dark home screen" width="100%"></td>
    </tr>
  </tbody>
</table>

### Tablet

<table>
  <thead>
    <tr>
      <th width="50%">Home</th>
      <th width="50%">Games</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="./media/tablet_en_home_light.png" alt="Tablet home screen" width="100%"></td>
      <td><img src="./media/tablet_en_games_light.png" alt="Tablet games screen" width="100%"></td>
    </tr>
  </tbody>
</table>

## Technical Signals

- React, TypeScript, Vite, Tailwind CSS, Zustand, React Router, Framer Motion, and Capacitor.
- Native Android integrations for widgets, notifications, app lifecycle handling, and release builds.
- Modular feature/domain/shared structure with private packages for localization, gamification foundations, and embedded games.
- Automated screenshot generation across devices, locales, themes, and store formats.

## More Detail

- [Architecture](./docs/architecture.md)
- [Product scope](./docs/product-scope.md)
- [Release media](./docs/release-media.md)
