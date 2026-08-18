# We chose node-14 since currently firebase functions work on node-14
# As from now node-16 is currently in beta for firebase functions
# But if you want to run the beta you can change node:14-alpine to node:16-alpine
# https://firebase.google.com/docs/functions/manage-functions#set_nodejs_version
FROM eclipse-temurin:11-jdk

# Instala Node.js
RUN curl -sL https://deb.nodesource.com/setup_18.x | bash - && \
    apt-get install -y nodejs && \
    rm -rf /var/lib/apt/lists/*

# Install the firebase cli
RUN npm install -g firebase-tools

# Install and setup all the Firebase emulators
RUN firebase setup:emulators:database
RUN firebase setup:emulators:firestore
RUN firebase setup:emulators:storage
RUN firebase setup:emulators:ui

# Mount the repository to /app when running the container
WORKDIR /app

# Create a non-root user for running the emulator
RUN useradd -m -u 1001 firebase

# Copy emulator config and the root rules referenced by firebase.json
COPY firebase.json /app/firebase.json
COPY firestore.indexes.json /app/firestore.indexes.json
COPY firestore.rules /app/firestore.rules
COPY storage.rules /app/storage.rules

# Ensure the firebase user can write logs and access the mounted app directory
RUN mkdir -p /app/firebase-emulator && \
    touch /app/firebase-emulator/firebase-debug.log && \
    chown -R firebase:firebase /home/firebase /app

# Expose the emulator ports
# If you use non standard ports change them to the ones in your firebase.json
#       AUTH  FUNC   STORE   FIRE    UI   emulator ports
EXPOSE 9099 5001 8081 5002 5003 9199 4000 4400 4500 9150 5007

# When startup of the container is complete this is the command that will be executed
# In our case we want to start the firebase emulator suite
USER firebase
CMD ["firebase", "emulators:start", "--project", "demo-ruxailab-rbac", "--config", "/app/firebase.json"]
