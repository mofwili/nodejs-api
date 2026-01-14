# -------------------
# Build stage
# -------------------
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY src/ ./src/

# -------------------
# Final image
# -------------------
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app /app
EXPOSE 3000
USER node
CMD ["node", "src/index.js"]
