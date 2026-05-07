# GreenCart Grocery

**GreenCart Grocery** is a full-featured online grocery shopping platform built with the MERN stack. It offers users a seamless experience to browse products, manage their shopping cart, and securely complete purchases using the integrated Stripe payment gateway.

## Features

- **Product Management**: Browse a wide range of grocery items with detailed descriptions and pricing.
- **Shopping Cart**: Add, remove, and adjust quantities of items in the cart with real-time updates.
- **User Authentication**: Secure user registration and login functionality.
- **Payment Integration**: Seamless and secure payment processing using Stripe.
- **Order History**: Users can view their past orders and track current orders.
- **Responsive Design**: Optimized for both desktop and mobile devices.

## Technologies Used

- **Frontend**: React.js, Redux for state management, Axios for HTTP requests.
- **Backend**: Node.js, Express.js.
- **Database**: MongoDB.
- **Payment Gateway**: Stripe.

## Installation

To run this project locally:

1. **Clone the repository**:

   ```bash
   git clone https://github.com/Nachiket-072005/greencart-grocery.git
   ```

   

2. **Navigate to the project directory**:

   ```bash
   cd greencart-grocery
   ```

   

3. **Install dependencies for both frontend and backend**:

   ```bash
   # Navigate to the frontend directory
   cd server

   # Install backend dependencies
   npm install

   # Navigate to the frontend directory
   cd client

   # Install frontend dependencies
   npm install
   ```

   

4. **Set up environment variables**:

   Create a `.env` file in the root directory and add the following:

   ```env
   MONGO_URI=your_mongodb_connection_string
   STRIPE_SECRET_KEY=your_stripe_secret_key
   STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
   ```

   

5. **Start the development servers**:

   In the `server` directory, start the backend server:

   ```bash
   npm run server
   ```

   

   Then, in the `client` directory, start the frontend server:

   ```bash
   npm run dev
   ```

   

6. **Access the application**:

   Open your browser and navigate to `http://localhost:4000`.

## Usage

- **Browse Products**: Explore the available grocery items on the homepage.
- **Manage Cart**: Add items to your cart, adjust quantities, or remove items as needed.
- **Checkout**: Proceed to checkout, enter your payment details, and complete the purchase securely via Stripe.
- **Order Tracking**: View your order history and track the status of current orders.

## Screenshots

![Homepage](ss/homepage.png)

## Stripe Integration Details

The application integrates Stripe for payment processing. When a user initiates a purchase, the frontend communicates with the backend to create a Stripe checkout session. The user is then redirected to Stripe's hosted checkout page to complete the payment securely. Upon successful payment, Stripe sends a webhook event to the backend to confirm the transaction and update the order status in the database. For a detailed guide on integrating Stripe in a MERN application, refer to this [Medium article](https://medium.com/%40priyaeswaran/how-to-integrate-stripe-in-mern-apps-ffa3b8fd6a37).

## Contributing

Contributions are welcome! To contribute:

1. **Fork the repository**.
2. **Create a new branch**:

   ```bash
   git checkout -b feature/your-feature-name
   ```

   

3. **Make your changes and commit them**:

   ```bash
   git commit -m "Add your commit message here"
   ```

   

4. **Push to your fork**:

   ```bash
   git push origin feature/your-feature-name
   ```

   

5. **Submit a pull request**.

## License

This project is licensed under the [MIT License](LICENSE).
