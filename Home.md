## Deployed Application

Here is the live deployed version of our Image Labeling app:

👉 [https://image-labeler-456703.uc.r.appspot.com](https://image-labeler-456703.uc.r.appspot.com)

The app allows users to upload an image and receive labels detected using Google Cloud Vision API.

## Demonstration

### Upload Page
<img width="1469" alt="Screenshot 2025-04-12 at 9 40 44 PM" src="https://github.com/user-attachments/assets/6a372ce2-8851-4f4b-95f0-5572f456313a" />

### Label Results
<img width="1466" alt="Screenshot 2025-04-12 at 9 30 49 PM" src="https://github.com/user-attachments/assets/13e20386-3bdd-442c-99bb-740b72505aa3" />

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

### State of System

### Current Status
The application is fully functional.

### Tested Features
- ✅ Uploads images from browser
- ✅ Calls Google Vision API successfully
- ✅ Displays detected labels and confidence
- ✅ App Engine deployment confirmed live

### Known Issues
None at the moment


