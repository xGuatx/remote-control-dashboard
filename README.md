# Remote Control Dashboard

Web page that groups the remote access tools of a PC: terminal, local AI and game streaming.

## Description

A small React application with three views:

- **Terminal**: embeds a web terminal such as [ttyd](https://github.com/tsl0922/ttyd), expected at `http://localhost:7681`
- **IA**: embeds [Ollama](https://ollama.com), expected at `http://localhost:11434`
- **Jeux**: link that opens Moonlight on the phone

These services are not included: start them separately.

## Prerequisites

- Node.js 20.19+
- npm or yarn

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/remote-control-dashboard.git
cd remote-control-dashboard

# Install dependencies
npm install

# Start development server
npm run dev
```

## Configuration

The addresses are set in `src/views/TerminalView.tsx` and `src/views/IAView.tsx`. `localhost` is the machine
that runs the browser: to use the dashboard from another device, put the address of the PC there.

## Usage

### Development

```bash
npm run dev
```

Access the dashboard at `http://localhost:5173`

### Production Build

```bash
npm run build
npm run preview
```

## Features

- Embedded web terminal
- Embedded Ollama page
- Moonlight shortcut

## Project Structure

```
remote-control-dashboard/
 src/
    components/     # React components
    views/          # Terminal, IA and games views
    App.tsx         # Main application
 index.html          # Page
 package.json        # Dependencies
```

## Tech Stack

- React 18
- TypeScript
- Vite
- TailwindCSS

## License

MIT License - See LICENSE file for details.

---

**Security Note**: This dashboard is intended for authorized device management only. Ensure proper authentication and network security measures are in place.
