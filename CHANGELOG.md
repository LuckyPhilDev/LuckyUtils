## [1.25.0] - 2026-12-27

### Added
- `LuckyUI.CreateTextArea(parent, width)`: the scrolling multi-line text box the share and bug report windows use, for any window with text to copy out or paste in.

### Improved
- Every rich settings row takes `note`, `requires`, `disabled`, `image` and `warningLevel`. Sliders, buttons and multi-selects used to ignore some of them.

### Fixed
- Closing and reopening the bank straight away no longer queues every bank job twice.
- Moving a window no longer writes to the global `_`, which could interfere with Blizzard's own interface. `VersionGate` MINOR is 38.
