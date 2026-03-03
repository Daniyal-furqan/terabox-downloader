# TeraBox Downloader Online

A full-stack, production-ready TeraBox downloading web tool. Built with Python FastAPI and a vanilla JavaScript, SEO-optimized frontend.

## Features
- **FastAPI Backend**: Secure, rate-limited, CORS configured.
- **Frontend**: Responsive, fast, glassmorphism UI, pure HTML/CSS/JS.
- **SEO Optimized**: H1 tags, meta descriptions, semantic HTML.
- **WordPress Ready**: Includes a specialized `/embed` endpoint and widget UI.

## Local Development
1. **Initialize Environment**:
    ```bash
    cd backend
    pip install -r requirements.txt
    ```
2. **Run Server**:
    ```bash
    uvicorn main:app --reload --host 127.0.0.1 --port 8000
    ```
3. **Access the App**:
    Open your browser to `http://127.0.0.1:8000`

## Production Deployment (Docker + Nginx)
The included `Dockerfile` and `nginx.conf` allow you to easily deploy using a standard Docker-Compose setup or Kubernetes.
Make sure to map the correct domain in `nginx.conf`.

1. **Build Image**:
    ```bash
    docker build -t terabox-downloader .
    ```
2. **Run Container**:
    ```bash
    docker run -d -p 8000:8000 terabox-downloader
    ```

## WordPress Embed
To embed the widget on your WordPress site, place the following code inside a Custom HTML block or Elementor HTML widget:

```html
<iframe src="https://yourdomain.com/embed" width="100%" height="600" style="border:none; border-radius: 12px; overflow:hidden;" title="TeraBox Downloader Widget"></iframe>
```
*Note: Ensure `https://yourdomain.com/embed` is changed to your actual deployed URL.*

## Security Notes
1. **SSRF Blocking**: The backend logic `is_valid_terabox_url()` strictly validates domains, preventing attackers from making internal network requests.
2. **Rate Limiting**: Configured using `slowapi` in FastAPI (e.g., 10 req/min for parsing) and `limit_req` in Nginx.
3. **Timeouts**: Nginx `proxy_read_timeout` is extended for video/large file streaming to prevent dropped connections.
4. **CORS Restrictions**: Currently set to `allow_origins=["*"]` for development. In production, update this in `backend/main.py` explicitly to your domains.
