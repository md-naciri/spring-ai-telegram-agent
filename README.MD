# Spring AI Telegram agent

A Telegram bot that answers through an AI agent built with Spring AI. The agent doesn't only chat: it can call tools exposed by a separate MCP server, so it can fetch real data before answering.

## How it fits together

```
Telegram user ──> TelegramBot ──> AIAgent (Spring AI ChatClient + chat memory)
                                      │
                                      └── MCP client ──> mcp-server (tools: getEmployee, getAllEmployees)
```

- `mcp-server/`: a Spring Boot MCP server exposing tools (employee lookup in this example)
- `src/`: the bot itself
  - `AIAgent`: ChatClient with a system prompt, per-conversation memory and the MCP tool callbacks
  - `TelegramBot`: receives messages and sends back the agent's answer
  - `ChatController`: a small REST endpoint to test the agent without Telegram

## Stack

Java, Spring Boot, Spring AI (OpenAI), Model Context Protocol, TelegramBots.

## Run it

1. Start the MCP server: `cd mcp-server && ./mvnw spring-boot:run`
2. Put your OpenAI key and Telegram bot token in `src/main/resources/application.properties`
3. Start the bot: `./mvnw spring-boot:run`
