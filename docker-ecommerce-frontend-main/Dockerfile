# Stage 1: Build the app using Node.js
FROM node:18-alpine as build

# Set working directory inside container
WORKDIR /app

# Copy package.json and package-lock.json first (to install deps)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the frontend code
COPY . .

# Build the production version of the app
RUN npm run build

# Stage 2: Use Nginx to serve the built files
FROM nginx:alpine

# Copy built files from the previous stage to Nginx's public folder
COPY --from=build /app/dist /usr/share/nginx/html

# Expose port 80 to the outside world
EXPOSE 80

# Start Nginx server
CMD ["nginx", "-g", "daemon off;"]
