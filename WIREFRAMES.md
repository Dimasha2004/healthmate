# HealthMate - UI/UX Wireframes

This document contains the wireframe designs for all three screens of the HealthMate application.

## 1. Dashboard Screen

The main screen that users see when they open the app, showing today's health summary.

![Dashboard Screen Wireframe](C:/Users/thiwa/.gemini/antigravity/brain/9f210dc1-482b-48e7-91c3-06687f2b1fdf/dashboard_wireframe_1764515543761.png)

**Screen Elements:**

- **Header**: Curved teal header with heart icon, "HealthMate" title, current date, and "Today's Health Summary" subtitle
- **Stat Cards**: Three cards displaying:
  - Steps (green) with walking icon
  - Calories (orange) with flame icon
  - Water (blue) with water drop icon, full width
- **Quick Actions**: Two buttons for "Add Health Record" and "View All Records"
- **Info Card**: Helpful message encouraging healthy habits

**User Flow:**

1. User launches app → Dashboard displays
2. User can view today's totals at a glance
3. User can tap quick action buttons to navigate
4. Pull down to refresh data

---

## 2. Add/Edit Record Screen

Form screen for creating new health records or editing existing ones.

![Add Record Screen Wireframe](C:/Users/thiwa/.gemini/antigravity/brain/9f210dc1-482b-48e7-91c3-06687f2b1fdf/add_record_wireframe_1764515566404.png)

**Screen Elements:**

- **App Bar**: Back button and "Add Health Record" title (or "Edit Record")
- **Date Selector**: Card with calendar icon, date label, and current selection
- **Input Cards**: Three color-coded cards with:
  - Icon matching the metric
  - Label (Steps Walked, Calories Burned, Water Intake)
  - Input field with placeholder
  - Validation messages (shown when invalid)
- **Save Button**: Large teal button at bottom

**User Flow:**

1. User taps "Add Health Record" from dashboard
2. User selects date (defaults to today)
3. User enters steps, calories, and water values
4. App validates inputs in real-time
5. User taps "Save Record" → Returns to dashboard

**Validation:**

- Empty fields show "Please enter [field]" error
- Out-of-range values show specific error messages
- Invalid inputs prevent saving

---

## 3. Record List Screen

Screen displaying all health records with search and filter capabilities.

![Record List Screen Wireframe](C:/Users/thiwa/.gemini/antigravity/brain/9f210dc1-482b-48e7-91c3-06687f2b1fdf/record_list_wireframe_1764515590791.png)

**Screen Elements:**

- **App Bar**: Title "Health Records", filter icon, clear filter button
- **Filter Indicator**: Teal banner showing active filter (e.g., "Showing: Nov 30, 2024")
- **Record Cards**: List of cards, each containing:
  - Calendar icon and date
  - "Today" badge for current date records
  - Three columns with metrics (steps, calories, water)
  - Color-coded icons and values
- **Floating Action Button**: Teal FAB with plus icon for quick add
- **Swipe Gesture**: Visual indicator for swipe-to-delete

**User Flow:**

1. User taps "View All Records" from dashboard
2. User sees chronological list (newest first)
3. User can:
   - Tap filter icon → Select date → View filtered records
   - Tap a record → Navigate to edit screen
   - Swipe record left → Delete with confirmation
   - Tap FAB → Add new record
   - Pull down → Refresh list

**Interactions:**

- **Tap**: Open edit screen
- **Swipe Left**: Reveal delete button
- **Filter**: Show only records for selected date
- **Clear Filter**: Return to showing all records

---

## Design Principles

### Color Coding

- **Green (#4CAF50)**: Steps - represents movement and activity
- **Orange (#FF5722)**: Calories - represents energy and fire
- **Blue (#2196F3)**: Water - naturally represents hydration
- **Teal (#00897B)**: Primary - health and medical theme

### Consistency

- All screens use the same color scheme
- Icons are consistent (steps = walking, calories = flame, water = drop)
- Card design is uniform across all screens
- Material Design elevation and shadows applied throughout

### User Experience

- **Minimal Taps**: Quick actions on dashboard reduce navigation
- **Visual Feedback**: Loading states, success/error messages
- **Intuitive Gestures**: Swipe to delete, pull to refresh
- **Clear Hierarchy**: Important actions are prominent (Save button, FAB)
- **Helpful Empty States**: Guide users when no data exists

### Accessibility

- Clear labels on all inputs
- Sufficient color contrast
- Icon + text combination (not relying on color alone)
- Touch targets meet minimum size requirements (48x48 dp)

---

## Material Design Components Used

- **Cards**: Elevated cards with rounded corners (12dp radius)
- **Buttons**: Elevated buttons with proper padding and touch targets
- **Text Fields**: Outlined text fields with floating labels
- **App Bar**: Standard Material app bar with actions
- **FAB**: Floating action button in primary color
- **Icons**: Material Icons font
- **Dialogs**: Confirmation dialogs for destructive actions
- **Snackbars**: Feedback messages for user actions

---

## Responsive Considerations

- All layouts use flexible containers
- Cards adapt to screen width
- Text scales appropriately
- Maintains proper spacing on different screen sizes
- Works on phones and tablets
- Portrait and landscape orientations supported

---

## Notes for Implementation

These wireframes were translated into Flutter code using:

- `Card` widgets for all card elements
- `Column` and `Row` for layout
- `TextFormField` with validators for inputs
- `FloatingActionButton` for FAB
- `Dismissible` widget for swipe-to-delete
- `RefreshIndicator` for pull-to-refresh
- Custom `StatCard` widget for reusability
