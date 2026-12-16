# Arduino Light Lab – Online Virtual Electronics

A functional web-based electronics simulation platform enabling students to practice, build, and test virtual Arduino circuits online.

## Features
- Visual circuit canvas with drag-and-drop components and interactive wire routing
- Built-in Arduino code editor and AVR hardware simulation (`avr8js`)
- Support for LEDs, resistors, servo motors, 16x2 LCD, OLED 128x64, ultrasonic, and turbidity sensors
- Project save/load support via Express.js and MongoDB backend

## Tech Stack
- **Frontend:** React.js, TypeScript, JavaScript, Vite, Tailwind CSS, shadcn-ui, HTML, CSS
- **Backend:** Node.js, Express.js, MongoDB (Mongoose), Arduino CLI compiler integration

## Getting Started

```sh
# Install frontend dependencies
npm install

# Start frontend dev server
npm run dev
```

For backend setup, see [backend/README.md](./backend/README.md).
