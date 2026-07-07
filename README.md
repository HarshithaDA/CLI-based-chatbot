This chatbot will allow users to interact with a collection of documents through a command-line interface. 

The system consists of two main components:

- An MCP client that handles user interactions
- A custom MCP server that manages document operations

The MCP server manages documents stored in memory. The server will provide two essential tools: one to read document contents and another to update them through find-and-replace operations.

The client is what allows the application to communicate with the MCP server and access its functionality.

The MCP client consists of two main components:

- MCP Client - A custom class created to make using the session easier
- Client Session - The actual connection to the server (part of the MCP Python SDK)


Reference:
Anthropic Course: Building with the Claude API

