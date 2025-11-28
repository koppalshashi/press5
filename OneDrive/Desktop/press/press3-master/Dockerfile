# 1. Base image
FROM node:18

# 2. Set working directory in container
WORKDIR /app

# 3. Copy package.json and package-lock.json
COPY package*.json ./

# 4. Install dependencies
RUN npm install

# 5. Copy the entire project
COPY . .

# 6. Set environment variable (optional)
ENV PORT=8080

# 7. Expose port
EXPOSE 8080

# 8. Start your server
CMD ["node", "server.js"]
