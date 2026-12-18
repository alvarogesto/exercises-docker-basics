# Start from the ubuntu image
FROM ubuntu:24.04 

# Use /usr/src/app as our workdir. The following instructions will be executed in this location
WORKDIR /usr/src/app

# Update packages and install curl
RUN apt-get update && apt-get install -y curl

# Copy the script.sh file from this location to /usr/src/app/
COPY script.sh .

# Add execution permissions to the script
RUN chmod +x script.sh

# When running Docker run the script
CMD ["./script.sh"]