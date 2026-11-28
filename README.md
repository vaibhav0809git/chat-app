# chat-app

A web-based private chat app built with HTML, CSS, JavaScript, and WebSockets.

## Technologies

- HTML
- CSS
- JavaScript
- WebSockets

## Project Structure

```
chat-app/
├── client/         # Frontend: HTML, CSS, and JavaScript
├── server/         # WebSocket server
├── LICENSE
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) and npm
- A modern web browser (Chrome, Firefox, Edge, or Safari)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/vaibhav0809git/chat-app.git
   ```
2. Go into the project folder:
   ```bash
   cd chat-app
   ```
3. Install the dependencies:
   ```bash
   npm install
   ```

### Running the App

1. Start the server:
   ```bash
   npm start
   ```
2. Open the client in your browser. If the server serves the files, go to `http://localhost:3000`. Otherwise, open `client/index.html` directly.
3. Open a second browser window or tab to test a private chat between two users.

## How It Works

1. The client connects to the WebSocket server.
2. When a user sends a message, the client sends it to the server over the socket.
3. The server delivers the message only to the intended recipient, keeping the chat private.
4. The recipient's browser displays the message immediately.

## Future Improvements

- User login and authentication
- Saving message history in a database
- Typing indicators and online status
- File and emoji sharing

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

**Vaibhav**
- GitHub: [@vaibhav0809git](https://github.com/vaibhav0809git)
