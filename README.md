
# EMI Calculator

An interactive and modern EMI (Equated Monthly Installment) Calculator built with React and Vite. This tool helps users estimate their monthly loan payments, total interest, and down payment for any asset purchase, such as a car, home, or gadget.

## Features

- **Real-time EMI Calculation:** Instantly see your monthly EMI as you adjust loan amount, interest rate, processing fee, down payment, and tenure.
- **Interactive Sliders & Inputs:** Easily modify values using sliders and input fields for a smooth user experience.
- **Breakdown Summary:** View a detailed breakdown of principal, total interest, and down payment.
- **Responsive UI:** Clean, modern, and mobile-friendly design.
- **Customizable Tenure:** Choose from multiple tenure options (12, 24, 36, 48, 60 months).

## How It Works

1. **Enter the total cost of the asset.**
2. **Set the interest rate and processing fee.**
3. **Adjust the down payment and EMI using sliders.**
4. **Select the desired tenure (in months).**
5. **View the calculated EMI, total interest, and payment breakdown instantly.**

> *Note: This calculator provides an indicative EMI. Actual values may vary based on lender policies.*

## Getting Started

1. **Install dependencies:**
	```bash
	npm install
	```
2. **Run the development server:**
	```bash
	npm run dev
	```
3. Open [http://localhost:5173](http://localhost:5173) in your browser to use the app.

## Project Structure

- `src/App.jsx` — Main application logic and UI
- `src/InputField.jsx`, `src/RangeInput.jsx` — Reusable input components
- `public/` — Static assets

## Technologies Used

- [React](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/) (for styling)

## License

This project is open source and available under the [MIT License](LICENSE).
