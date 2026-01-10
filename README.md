# LinkedIn_Clone

## Introduction

LinkedIn_Clone is a full-stack project that replicates the core features of the LinkedIn platform. It provides users with the ability to create professional profiles, connect with others, share posts, and interact in a social-business environment. The clone is designed for learning purposes, showcasing modern web development practices using popular technologies for both frontend and backend.

## Features

- User authentication (registration and login)
- Profile creation and management
- Posting text, images, and media updates
- Like and comment functionality on posts
- Friend (connection) requests and management
- Real-time chatting
- Real-time notifications
- UI resembling LinkedIn
- RESTful API backend
- Secure password handling
- Modular and scalable codebase

## Installation

Follow these steps to set up the project locally:

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB (local or cloud, e.g., MongoDB Atlas)
- (Optional) Git for cloning the repository

### Backend Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/ChiragSethi50/LinkedIn_Clone.git
   cd LinkedIn_Clone
   ```
2. Open a new terminal and navigate to the server directory:
   ```bash
   cd ../Backend/Server
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Create a `.env` file based on the provided example (if available). Set the following variables:
   ```
   CLIENT_URL = http://localhost:3000
   NOTIFICATIONS_URL = http://localhost:8081
   DB_URL = Mongo Uri
   DB_NAME = Mongo DB Name
   JWT_SECRET= your_jwt_secret_key
   PORT=8080
   ```
5. Start the backend server:
   ```bash
   npm run dev
   ```

6. Open a new terminal and navigate to the notification service directory:
   ```bash
   cd ../Backend/Notification_Microservice
   ```

7. Install dependencies:
   ```bash
   npm install
   ```
8. Start the service:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd ../frontend
   ```
2. Install frontend dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file (if required) to specify the backend API URL:
   ```
   REACT_APP_SERVER = 'http://localhost:8080'
   REACT_APP_MICROSERVICE_URL= 'http://localhost:8081'
   ```
4. Start the frontend application:
   ```bash
   npm start
   ```

The frontend will usually run on `http://localhost:3000` and connect to the backend API.

## Usage

After installation, you can use the LinkedIn_Clone as follows:

- Open your browser and go to `http://localhost:3000`
- Register a new account or log in with existing credentials
- Edit your user profile to add education, experience, and skills
- Make posts to share updates with your network
- Like and comment on posts from others
- Send and accept connection requests to build your network
- Use the search functionality to find users

### Basic User Flow

```mermaid
flowchart TD
    Landing[Landing Page] --> Register[Register]
    Landing --> Login[Login]
    Login --> Home[Feed Page]
    Register --> Home
    Home --> Profile[Edit Profile]
    Home --> Post[Create Post]
    Home --> Connections[Manage Connections]
    Connections --> Search[Search Users]
    Home --> Logout[Logout]
```


### Customization

- Update styling by editing frontend components (React files in `/frontend/src/components`).
- Extend backend logic by adding new routes or models in `/backend/src`.
- Adjust authentication and security settings as needed.

---

## License

This project is intended for educational and demonstration purposes. Check the repository for specific license details.

---

## Contribution

Contributions are welcome! Please fork the repository, create a feature branch, and submit pull requests for review.

---

## Contact

For questions or support, open an issue in the repository or contact the maintainer via their GitHub profile.
