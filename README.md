# ProDex – AI-Powered Smart Product Aggregator

ProDex is a web application that enables users to discover products from multiple e-commerce platforms through a single interface. By supporting **text, voice, and image-based search**, ProDex simplifies product discovery and enhances the online shopping experience.

---

## Demo Video

🎥 Demo: https://drive.google.com/file/d/1XI8lI6PjPyFhi8p2VLxzC35XA0yX1IfL/view

---

## Features

### 🔍 Text Search
- Search for products using keywords.
- Retrieves results from multiple e-commerce platforms such as Amazon, Flipkart, Myntra, Ajio, and Etsy.
- Powered by SERP API for real-time product information.

### 🎙️ Voice Search
- Search products using voice commands.
- Converts speech into text using the WebKit Speech Recognition API.
- Provides a hands-free search experience.

### 🖼️ Image Search
- Upload an image to find visually similar products.
- Processes the image and generates a product description for search.

### 👗 Virtual Try-On
- Preview apparel items before purchasing.
- Users upload their photo and generate a virtual try-on image.
- Implemented using Google Vertex AI and Google Cloud Storage.

### ❤️ Wishlist
- Save favorite products for future reference.
- Access and manage saved products easily.

### 🤖 AI Chatbot Assistance
- Interactive chatbot for product discovery and shopping-related queries.
- Helps users navigate features and refine searches.

---

## Tech Stack

### Frontend
- HTML
- Tailwind CSS
- JavaScript

### Backend
- Python
- Flask

### APIs & Cloud Services
- SERP API (Product Search)
- Google Cloud Storage (Image Storage)
- Google Vertex AI (Virtual Try-On)

---

## Project Workflow

### 1. Product Search
Users initiate a search through:
- Text input
- Voice input
- Image upload

### 2. Query Processing
- **Text Search:** Sent directly to the backend.
- **Voice Search:** Converted into text using WebKit Speech Recognition and processed as a standard search query.
- **Image Search:** The uploaded image is analyzed and converted into a textual product description for searching.

### 3. Backend Processing
The Flask backend receives the processed query and prepares search parameters for product retrieval.

### 4. Multi-Platform Product Retrieval
The backend communicates with the SERP API to collect product listings from multiple e-commerce platforms, including:
- Amazon
- Flipkart
- Myntra
- Ajio
- Etsy

### 5. Filtering and Sorting
Users can refine search results using:
- Maximum price range
- Preferred shopping platforms
- Sorting options such as price and relevance

### 6. Results Display
The filtered products are returned to the frontend and displayed in a user-friendly interface.

### 7. Virtual Try-On
For apparel products:
1. The user uploads a personal photo.
2. The selected product image is processed.
3. Google Vertex AI generates a virtual try-on preview showing the user wearing the selected item.

---
