# 1. Base image
FROM node:20-alpine

# 2. Workdir inside container
WORKDIR /app

# 3. Install deps
COPY package*.json ./
RUN npm install --only=production

# 4. Copy source
COPY . .

# 5. Expose port
EXPOSE 5000

# 6. Start command
CMD ["npm", "start"]
