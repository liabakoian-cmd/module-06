
# Use a minimal Node.js Alpine image
FROM node:22-alpine

# Set working directory
WORKDIR /app

# Copy only application files
COPY --chown=node:node app/ ./

# Run as non-root user
USER node

# Configure application port
ENV PORT=8083

# Document container port
EXPOSE 8083

# Start application
CMD ["node", "echo.js"]
