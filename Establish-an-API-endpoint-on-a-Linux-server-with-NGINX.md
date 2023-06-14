Here are the instructions to establish an API endpoint on a Linux server with NGINX:

1. Install NGINX:
   - Update the package repository: `sudo apt update`
   - Install NGINX: `sudo apt install nginx`
   - Start NGINX: `sudo systemctl start nginx`
   - Verify the NGINX status: `sudo systemctl status nginx`

2. Configure NGINX for API endpoint:
   - Navigate to the NGINX configuration directory: `cd /etc/nginx/conf.d/`
   - Create a new configuration file for your API: `sudo nano api.conf`
   - Add the following configuration to the file:

     ```nginx
     server {
         listen 80;
         server_name api.example.com;  # Replace with your desired API domain or IP address

         location / {
             proxy_pass http://localhost:8000;  # Replace with your API server address and port
             proxy_set_header Host $host;
             proxy_set_header X-Real-IP $remote_addr;
             proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
             proxy_set_header X-Forwarded-Proto $scheme;
         }
     }
     ```

   - Save and close the file (Ctrl + O, Ctrl + X in nano).

3. Test NGINX configuration:
   - Check if the configuration syntax is correct: `sudo nginx -t`
   - If the syntax is correct, reload NGINX to apply the new configuration: `sudo systemctl reload nginx`
   - Verify that NGINX is running without errors: `sudo systemctl status nginx`

4. Configure your API server:
   - Ensure that your API server is running on the specified address and port (e.g., `http://localhost:8000`).
   - Adjust the API server configuration to accept requests from NGINX reverse proxy (if necessary).

5. Configure DNS (Domain Name System):
   - If you want to access your API using a domain name, configure the DNS settings for the desired domain to point to your server's IP address.

6. Test the API endpoint:
   - Open a web browser or use a tool like cURL or Postman to access your API using the configured domain name or server IP address.
   - For example, if you configured `api.example.com` as your API domain, you can visit `http://api.example.com` in a browser or send requests to that address.

That's it! You have now successfully established an API endpoint on your Linux server using NGINX. Requests made to the configured domain or IP address will be proxied to your API server.