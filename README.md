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

| Home                                                  | Analytics                                                       | Logs                                                  | Targets                                                     |
| ----------------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------- |
| ![Phone home screen](./media/phone_en_home_light.png) | ![Phone analytics screen](./media/phone_en_analytics_light.png) | ![Phone logs screen](./media/phone_en_logs_light.png) | ![Phone targets screen](./media/phone_en_targets_light.png) |

| Items                                                   | Widgets                                                     | Games                                                   | Dark Home                                                 |
| ------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------- |
| ![Phone items screen](./media/phone_en_items_light.png) | ![Phone widgets screen](./media/phone_en_widgets_light.png) | ![Phone games screen](./media/phone_en_games_light.png) | ![Phone dark home screen](./media/phone_en_home_dark.png) |

### Tablet

| Home                                                    | Games                                                     |
| ------------------------------------------------------- | --------------------------------------------------------- |
| ![Tablet home screen](./media/tablet_en_home_light.png) | ![Tablet games screen](./media/tablet_en_games_light.png) |

## Technical Signals

- React, TypeScript, Vite, Tailwind CSS, Zustand, React Router, Framer Motion, and Capacitor.
- Native Android integrations for widgets, notifications, app lifecycle handling, and release builds.
- Modular feature/domain/shared structure with private packages for localization, gamification foundations, and embedded games.
- Automated screenshot generation across devices, locales, themes, and store formats.

## More Detail

- [Architecture](./docs/architecture.md)
- [Product scope](./docs/product-scope.md)
- [Release media](./docs/release-media.md)
