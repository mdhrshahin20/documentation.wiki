# Developer Guide: Adding New Settings

This architecture is **configuration-driven**. You only edit one file: `settingsConfig.js`

## 🚀 Quick Start: Add a New Setting in 3 Steps

### 1. Add a new tab (optional)
```javascript
tabs: [
  { id: "general", title: "General" },
  { id: "notifications", title: "Notifications" }, // NEW TAB
]
```

### 2. Add a new section with fields
```javascript
sections: [
  // ... existing sections
  {
    id: "email-settings",           // Unique ID
    tab: "notifications",            // Which tab it belongs to
    title: "Email Settings",         // Section title
    description: "Configure email notifications",  // Description
    fields: [
      {
        key: "notifications.emailEnabled",  // Path in settings object
        label: "Enable Email Notifications",
        type: "toggle",              // Field type
      },
      {
        key: "notifications.emailFrequency",
        label: "Email Frequency",
        type: "select",
        options: [
          { value: "instant", label: "Instant" },
          { value: "daily", label: "Daily Digest" },
          { value: "weekly", label: "Weekly Summary" },
        ],
      },
      {
        key: "notifications.customMessage",
        label: "Custom Email Message",
        type: "textarea",
        rows: 4,
        placeholder: "Enter your custom message...",
        hint: "This will appear in all notification emails",
      },
    ],
  },
]
```

### 3. Add default values
```javascript
defaults: {
  // ... existing defaults
  notifications: {
    emailEnabled: true,
    emailFrequency: "instant",
    customMessage: "",
  },
}
```

**That's it!** The UI automatically generates.

---

## 📋 Available Field Types

### Text Input
```javascript
{
  key: "business.name",
  label: "Business Name",
  type: "text",
  placeholder: "Enter name...",
  hint: "This appears on invoices",  // Optional helper text
  disabled: false,                    // Optional
}
```

### Textarea
```javascript
{
  key: "business.description",
  label: "Description",
  type: "textarea",
  rows: 6,                           // Number of rows
  placeholder: "Enter description...",
  fullWidth: true,                   // Spans full width
}
```

### Number Input
```javascript
{
  key: "pricing.taxRate",
  label: "Tax Rate (%)",
  type: "number",
  min: 0,
  max: 100,
  step: 0.5,                        // Increment step
}
```

### Select Dropdown
```javascript
{
  key: "region.timezone",
  label: "Timezone",
  type: "select",
  options: [
    { value: "EST", label: "Eastern Time" },
    { value: "PST", label: "Pacific Time" },
    { value: "UTC", label: "UTC" },
  ],
}
```

### Toggle Switch
```javascript
{
  key: "features.darkMode",
  label: "Enable Dark Mode",
  type: "toggle",
  hint: "Reduces eye strain",       // Optional
}
```

---

## 🎨 Layout Options

### Grid Layout (side-by-side fields)
```javascript
fields: [
  {
    key: "user.firstName",
    label: "First Name",
    type: "text",
    gridColumn: 1,  // Put in first column
  },
  {
    key: "user.lastName",
    label: "Last Name",
    type: "text",
    gridColumn: 1,  // Put in second column
  },
]
```

### Full Width Field
```javascript
{
  key: "business.address",
  label: "Full Address",
  type: "textarea",
  fullWidth: true,  // Spans entire row
}
```

---

## 🔄 Data Transformations

For complex data types (like comma-separated values):

```javascript
{
  key: "tags.list",
  label: "Tags (comma separated)",
  type: "text",
  placeholder: "tag1, tag2, tag3",
  transform: {
    // Convert array to string for display
    toDisplay: (val) => Array.isArray(val) ? val.join(", ") : "",
    
    // Convert string to array for storage
    toStore: (val) => val.split(",").map(s => s.trim()).filter(Boolean),
  },
}
```

---

## 🎯 Custom Content Sections

For sections that need custom JSX (not just form fields):

```javascript
{
  id: "upgrade-banner",
  tab: "general",
  title: "Premium Features",
  description: "Unlock advanced capabilities",
  component: "custom",
  render: () => (
    <div className="rounded-lg bg-blue-50 p-4">
      <h3 className="font-semibold">Upgrade to Pro</h3>
      <p>Get access to advanced analytics and priority support</p>
      <button className="mt-2 rounded bg-blue-600 px-4 py-2 text-white">
        Upgrade Now
      </button>
    </div>
  ),
}
```

---

## 📦 Example: Adding SMS Notifications

```javascript
// 1. Add to tabs (if new tab)
tabs: [
  // ... existing tabs
  { id: "notifications", title: "Notifications" },
]

// 2. Add section
sections: [
  // ... existing sections
  {
    id: "sms-notifications",
    tab: "notifications",
    title: "SMS Notifications",
    description: "Configure text message alerts",
    fields: [
      {
        key: "sms.enabled",
        label: "Enable SMS Notifications",
        type: "toggle",
      },
      {
        key: "sms.phoneNumber",
        label: "Phone Number",
        type: "text",
        placeholder: "+1 (555) 123-4567",
        hint: "Include country code",
      },
      {
        key: "sms.events",
        label: "Send SMS for these events",
        type: "select",
        options: [
          { value: "all", label: "All Events" },
          { value: "urgent", label: "Urgent Only" },
          { value: "none", label: "None" },
        ],
      },
    ],
  },
]

// 3. Add defaults
defaults: {
  // ... existing defaults
  sms: {
    enabled: false,
    phoneNumber: "",
    events: "urgent",
  },
}
```

---

## ✅ Benefits of This Architecture

- **DRY**: No code duplication
- **Type-safe**: Settings structure is centralized
- **Maintainable**: Add/remove settings without touching component code
- **Consistent**: All fields render the same way
- **Scalable**: Add 100 settings without bloating the codebase
- **Developer-friendly**: Just edit one config file

---

## 🐛 Troubleshooting

**Field not showing?**
- Check that `key` path matches the structure in `defaults`
- Verify `tab` ID matches an existing tab
- Make sure `type` is valid

**Value not saving?**
- Check that the field `key` path is correct
- Look for console errors
- Verify `defaults` has the correct structure

**Layout looks wrong?**
- Use `gridColumn` for side-by-side fields
- Use `fullWidth: true` for spanning fields
- Toggles without `gridColumn` auto-stack vertically