# Pomodoro Day Planner

A self-contained, single-file day planner with drag-and-drop scheduling, smart conflict resolution, and hourly audio reminders. No installation or dependencies required — just open `index.html` in your browser.

## Features

- **Drag & Drop Scheduling** — Drag tasks from the task list onto the time grid
- **Smart Conflict Resolution** — Unlocked tasks automatically shift to make room for new additions
- **Lock Tasks** — Pin important items in place so they can't be displaced
- **Inline Task Creation** — Click any time slot to create a task directly on the schedule
- **Hourly Reminders** — Optional audio chirps at :00 and :30 with 4 sound options
- **Persistent Storage** — Schedule survives page refreshes via localStorage
- **Configurable Hours** — Set your day's start and end time in settings
- **Current Time Indicator** — Red line shows exactly where you are in your day

## Quick Start

1. Open `index.html` in any modern browser — no server required
2. Your day starts at 6 AM and ends at 10 PM by default
3. Drag a task from the left panel to a time slot on the right to schedule it
4. Click any empty time slot to create a task directly at that time

## Usage Guide

### Task List (Left Panel)

| Action | How |
|--------|-----|
| Create a task | Click **+ Add Task**, enter name + duration, press **Save** or **Enter** |
| Schedule a task | Drag it to any time slot on the right |
| Remove from schedule | Click **×** on the planned task — it returns to the task list |

### Day Planner (Right Panel)

| Action | How |
|--------|-----|
| Schedule a task | Drop from task list, or click any empty slot |
| Move a task | Drag the planned task to a new time slot |
| Lock a task | Click **🔓** on the task — it turns orange and won't be displaced |
| Unlock a task | Click **🔒** on the locked task |
| Remove from schedule | Click **×** on the task |

### Settings (⚙️)

| Setting | Description |
|---------|-------------|
| Day Hours | Adjust start/end time to match your schedule |
| Reminders | Enable/disable audio chirps; choose sound and volume |
| Google Calendar ID | Placeholder for future calendar integration |

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Save task when in the task creation form |
| `Escape` | Cancel task creation |
| Click outside modal | Close settings |

## Browser Compatibility

Requires a modern browser with support for:

- HTML5 Drag and Drop API
- Web Audio API
- CSS Grid / Flexbox
- localStorage

Tested in: Chrome, Firefox, Safari, Edge

## Data Persistence

All data is stored in your browser's `localStorage` under three keys:

| Key | Contents |
|-----|----------|
| `pomodoroSettings` | User preferences (hours, reminders, volume) |
| `pomodoroTasks` | Unscheduled task list |
| `pomodoroPlanned` | Scheduled tasks with start times |

To reset everything to defaults, open DevTools → Application → Storage → Clear site data.

## Architecture

Zero-dependency, single-file application:

- **HTML** — Semantic structure for both panels and settings modal
- **CSS** — Grid/Flexbox layout, drag feedback, responsive design
- **JavaScript** — State management, rendering, drag-and-drop, audio synthesis
- **Audio** — Sounds generated programmatically via the Web Audio API (no audio files needed)

State is a plain JS object serialized to `localStorage` on every change.

## Tips

- **Lock important meetings first** before filling in flexible work blocks
- **Start with fixed commitments** — they act as anchors for the rest of your day
- **Use the inline creator** (click any time slot) for quick task entry without leaving the schedule
- **Enable reminders** to get a gentle audio nudge at the top and bottom of every hour

## Future Enhancements

- Full Google Calendar API integration
- Daily schedule templates (save/load preset day layouts)
- Task recurrence and repeating schedules
- Export to iCal / .ics format
- Dark mode
- Task completion tracking and daily analytics
- Mobile touch support
- Undo / redo
