1. **Send a GET request**:
   ```
   curl -X GET http://example.com
   ```

2. **Send a POST request with JSON payload**:
   ```
   curl -X POST -H "Content-Type: application/json" -d '{"key": "value"}' http://example.com
   ```

3. **Set request headers**:
   ```
   curl -H "Authorization: Bearer token" -H "Content-Type: application/json" http://example.com
   ```

4. **Follow redirects**:
   ```
   curl -L http://example.com
   ```

5. **Download a file**:
   ```
   curl -O http://example.com/file.txt
   ```

6. **Specify a user agent**:
   ```
   curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3" http://example.com
   ```

7. **Set a timeout**:
   ```
   curl --max-time 5 http://example.com
   ```

8. **Send data in a form**:
   ```
   curl -X POST -F "name=value" -F "file=@/path/to/file" http://example.com
   ```

9. **Download a file with progress bar**:
   ```
   curl -o file.txt -# http://example.com/file.txt
   ```

10. **Save response headers to a file**:
    ```
    curl -D headers.txt http://example.com
    ```

These commands, along with the preferred switches, will help you utilize `curl` effectively for various HTTP requests and operations.