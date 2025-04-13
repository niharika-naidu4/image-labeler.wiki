## Explanation

### Overview
This app uses Node.js + Express to handle image uploads and integrates with the Google Cloud Vision API for label detection.

---

### Client-Side
The `public/index.html` contains an HTML form:
- `input type="file"` to select image
- Sends POST request to `/upload` with the image
- Accepts only images using `accept="image/*"`

---

### Server-Side (Node.js + Express)
The `server.js`:
- Uses `multer` to handle image uploads
- Stores files in `/tmp` (required for App Engine)
- Sends image to Vision API using the `@google-cloud/vision` client
- Deletes file after processing
- Returns a formatted HTML list of labels

---

### Deployment (Google App Engine)

Deployed using: gcloud app deploy

We use `app.yaml` to configure deployment:

```yaml
runtime: nodejs20
handlers:
  - url: /(.*\.(js|css|png|jpg|jpeg|gif|ico|html|svg|eot|ttf|woff|woff2))
    static_files: public/\1
    upload: public/.*
  - url: /
    static_files: public/index.html
    upload: public/index.html
  - url: /.*
    script: auto