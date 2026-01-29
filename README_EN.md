# Todo Change & Periodic Reminder Blueprint

Home Assistant automation blueprint for monitoring Todo list changes and sending notification reminders.

## Features

- **Instant Notifications**: Immediate notification when Todo status changes
- **Periodic Reminders**: Reminds every N hours on the hour if tasks remain incomplete
- **Dual Notifications**: Sends both Persistent Notification and notify.notify push
- **Time Conditions**: Set active time windows and weekdays
- **Global Conditions**: Support for additional condition checks

## Installation

### Method 1: Manual Installation

1. Copy `todo_trigger_notify.yaml` to your Home Assistant blueprints directory:
   ```
   /config/blueprints/automation/woowtech/todo_trigger_notify.yaml
   ```

2. Reload automations:
   - Go to **Developer Tools** > **YAML** > **Reload Automations**
   - Or restart Home Assistant

### Method 2: Import via UI

1. Navigate to **Settings** > **Automations & Scenes** > **Blueprints**
2. Click **Import Blueprint** in the bottom right
3. Enter the blueprint URL : https://github.com/WOOWTECH/HA_blueprint_todo_trigger_notify/blob/main/todo_trigger_notify.yaml

## Configuration

### Todo List

| Parameter | Description |
|-----------|-------------|
| Todo Entities (multi-select) | Select Todo entities to monitor, multiple selection supported |

### Periodic Check Interval

| Parameter | Description |
|-----------|-------------|
| Check Interval | Set 1-23 hours to check every N hours on the hour. Set to 0 to disable periodic reminders |

### Execution Time (Optional)

| Parameter | Description |
|-----------|-------------|
| Start Time | Time when automation becomes active (default: 00:00:00) |
| End Time | Time when automation stops being active (default: 23:59:59) |
| Active Weekdays | Select which days the automation is active (default: all selected) |

### Global Conditions (Optional)

Add additional conditions such as:
- Only execute when a specific `input_boolean` is on
- Only remind when someone is home
- Other custom conditions

### Notification Content

| Parameter | Description |
|-----------|-------------|
| Notification Title | Custom title, leave empty to auto-generate "Todo Reminder - {entity name}" |
| Notification Message | Custom message, supports Jinja2 templates, leave empty to auto-generate |

## Usage Examples

### Example 1: Basic Setup

Monitor shopping list with reminder every 2 hours:

1. Todo Entities: Select `todo.shopping_list`
2. Check Interval: Set to `2`
3. Keep other settings as default

### Example 2: Work Hours Reminder

Only remind during work hours:

1. Todo Entities: Select `todo.work_tasks`
2. Check Interval: Set to `1`
3. Start Time: `09:00:00`
4. End Time: `18:00:00`
5. Active Weekdays: Select Monday through Friday only

### Example 3: Conditional Reminder

Only remind when someone is home:

1. Configure Todo entities and check interval
2. Add Global Condition:
   - Condition Type: State
   - Entity: `person.your_name`
   - State: `home`

## Notification Content Example

Auto-generated notification format:

```
Time: 2024-01-15 14:30:00
Area: Living Room
Status: 0 -> 1
View Todo List
```

## Trigger Methods

1. **State Change Trigger**: When a Todo entity's state (pending count) changes
2. **Periodic Trigger**: Checks every hour on the hour; triggers if interval matches and incomplete tasks exist

## Notes

- When check interval is set to 0, notifications only occur on Todo state changes
- Periodic reminders only trigger when there are incomplete tasks
- Time conditions apply to all trigger methods

## Changelog

### v1.1.0 (2026-01-29)
- Fixed Jinja2 template bug (using `expand()` function)
- Updated to new Home Assistant syntax (`triggers`/`conditions`/`actions`)
- Changed `service` to `action`
- Added `hours: "*"` to time_pattern trigger
- Added action aliases for better readability

### v1.0.0
- Initial release

## Author

WOOW TECH CO., LTD.

## License

This blueprint is released under the MIT License.
