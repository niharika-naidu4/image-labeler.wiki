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

### Frontend
- `index.html` includes a form that lets users upload an image
- The form sends the image to the backend via `/upload`

### Backend (`server.js`)
- Uses Express and Multer to handle file upload
- Sends image to Google Vision API for label detection
- Deletes file after use
- Responds with a simple HTML page showing detected labels

### Deployment
- App is deployed to Google App Engine using:
  ```bash
  gcloud app deploy
