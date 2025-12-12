# React Native Tutorial – Complete Curriculum

A comprehensive learning guide for mastering React Native with Expo. This project covers everything from setup to building real-world applications.

## Getting Started

### Prerequisites

- Node.js installed
- VS Code (recommended editor)
- Expo CLI: `npm install -g expo-cli`

### Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Start the app:

   ```bash
   npx expo start
   ```

3. Open in:
   - **Expo Go app** (easiest for beginners)
   - iOS Simulator
   - Android Emulator
   - Web browser

## Curriculum

### MODULE 1 — Introduction & Setup

**1. What is React Native?**

- React Native vs Flutter vs Web
- Real-world apps built with React Native
- Quick demo of sample applications

**2. Environment Setup + First App**

- Install Node and Expo CLI
- Install VS Code
- Create your first app with `npx create-expo-app myApp`
- Run the app in Expo Go

**3. File Structure + How React Native Works**

- Understanding the entry point and app structure
- Components folder organization
- Introduction to props
- Hot reload vs Fast refresh

---

### MODULE 2 — React Native Basics

**4. React Native Components: View, Text, StyleSheet**

- What are components and how they work
- Core components: `<View />`, `<Text />`
- Styling with StyleSheet
- Building a profile card layout

**5. Images, Buttons & Simple Components**

- Working with `<Image />`
- Interactive elements: Pressable & TouchableOpacity
- Using Expo Vector Icons
- Create a reusable `<CustomButton />` component

**6. Flexbox Deep Dive**

- flexDirection (row vs column)
- justifyContent and alignItems
- Spacing: gap, margin, padding
- Practical layout exercises

**7. State with useState**

- Understanding state in React
- Updating state and re-renders
- Build a counter app
- Toggle UI elements dynamically

**8. ScrollView & FlatList**

- ScrollView vs FlatList (when to use each)
- Rendering long lists efficiently
- Project: Display a list of courses or todo items

**9. Navigation Basics**

- Install and setup React Navigation
- Stack navigation between screens
- Bottom tab navigation
- Passing parameters between screens

---

### MODULE 3 — Intermediate Core Skills

**10. Forms & Inputs**

- Working with TextInput component
- Basic form validation
- Build a login form

**11. API Calls & Fetching Data**

- Using the Fetch API
- Managing loading and error states
- Display API responses with FlatList

**12. AsyncStorage**

- Saving small data locally
- Loading saved data on app startup
- Persisting user preferences

**13. Reusable Components + Folder Structure**

- Organizing `/components`, `/screens`, `/hooks`
- Best practices for clean code structure
- Preparing for larger projects

---

## Resources

- [Expo Documentation](https://docs.expo.dev/)
- [React Native Docs](https://reactnative.dev/)
- [Expo Modules & Packages](https://docs.expo.dev/guides/packages/)

## Reset Project

To start with a blank slate:

```bash
npm run reset-project
```

This moves the starter code to `app-example/` and creates a fresh `app/` directory.
