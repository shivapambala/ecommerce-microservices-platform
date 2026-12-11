# ShopEase frontend — reviewed build

## Run locally
1. Start the Spring Boot backend on `http://localhost:8080`.
2. Run `npm start` in this folder.
3. Open `http://localhost:3000`.

## Fixes included
- Configurable API base URL and safer handling of non-JSON/empty API responses.
- Cart badge counts item quantities and refreshes from the server after add-to-cart.
- Auth/admin guards return booleans; protected pages stop initialization if access is denied.
- Escaping of untrusted values in storefront/cart/checkout output; toast messages use `textContent`.
- Responsive profile layout for smaller screens.

## Backend limitation to fix separately
The supplied backend `OrderService.checkout()` stores `deliveryOption` but calculates `totalAmount` from product line items only. The frontend cannot securely change the persisted order total. Add server-side delivery-fee calculation and validation before using paid delivery options in production.

## Production API URL
Load `config.example.js` (after replacing its example URL) before `js/api.js`, or define `window.ECOMMERCE_API_BASE` in your hosting configuration. Configure backend CORS to allow the frontend origin.
