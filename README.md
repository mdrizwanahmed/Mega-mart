megamart/
├─ backend/
│  ├─ package.json
│  ├─ server.js
│  ├─ config/
│  │  └─ db.js
│  ├─ models/
│  │  ├─ User.js
│  │  ├─ Product.js
│  │  └─ Order.js
│  ├─ routes/
│  │  ├─ auth.js
│  │  ├─ products.js
│  │  ├─ orders.js
│  │  └─ payments.js
│  ├─ controllers/
│  │  └─ seed.js
│  └─ .env.example
├─ frontend/
│  ├─ package.json
│  ├─ public/
│  └─ src/
│     ├─ index.js
│     ├─ App.js
│     ├─ api/
│     │  └─ api.js
│     ├─ pages/
│     │  ├─ Home.js
│     │  ├─ ProductPage.js
│     │  ├─ CartPage.js
│     │  └─ CheckoutPage.js
│     ├─ components/
│     │  ├─ Navbar.js
│     │  ├─ ProductCard.js
│     │  └─ CartItem.js
│     └─ styles.css
└─ README.md





{
  "name": "megamart-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "seed": "node controllers/seed.js"
  },
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "body-parser": "^1.20.2",
    "cors": "^2.8.5",
    "dotenv": "^16.0.3",
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.0",
    "mongoose": "^7.0.0",
    "braintree": "^3.0.0"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}





PORT=5000
MONGO_URI=mongodb://localhost:27017/megamart
JWT_SECRET=your_jwt_secret_here
BRAINTREE_MERCHANT_ID=your_merchant_id
BRAINTREE_PUBLIC_KEY=your_public_key
BRAINTREE_PRIVATE_KEY=your_private_key




const mongoose = require('mongoose');

const connectDB = async (uri) => {
  try {
    await mongoose.connect(uri, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
    console.log('MongoDB connected');
  } catch (err) {
    console.error(err);
    process.exit(1);
  }
};

module.exports = connectDB;



const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  isAdmin: { type: Boolean, default: false }
}, { timestamps: true });

module.exports = mongoose.model('User', userSchema);



const mongoose = require('mongoose');

const productSchema = new mongoose.Schema({
  title: { type: String, required: true },
  category: { type: String, index: true },
  description: String,
  price: { type: Number, required: true },
  image: String,
  countInStock: { type: Number, default: 0 },
}, { timestamps: true });

module.exports = mongoose.model('Product', productSchema);





const mongoose = require('mongoose');

const orderSchema = new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  orderItems: [
    {
      product: { type: mongoose.Schema.Types.ObjectId, ref: 'Product' },
      qty: Number,
      price: Number,
      title: String
    }
  ],
  shippingAddress: { type: String },
  paymentResult: { id: String, status: String },
  totalPrice: Number,
  isPaid: { type: Boolean, default: false },
  paidAt: Date
}, { timestamps: true });

module.exports = mongoose.model('Order', orderSchema);




const express = require('express');
const router = express.Router();
const User = require('../models/User');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');

// register
router.post('/register', async (req, res) => {
  try {
    const { name, email, password } = req.body;
    let user = await User.findOne({ email });
    if (user) return res.status(400).json({ message: 'User exists' });
    const salt = await bcrypt.genSalt(10);
    const hashed = await bcrypt.hash(password, salt);
    user = new User({ name, email, password: hashed });
    await user.save();
    const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET, { expiresIn: '7d' });
    res.json({ token, user: { id: user._id, name: user.name, email: user.email } });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// login
router.post('/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    const user = await User.findOne({ email });
    if (!user) return res.status(400).json({ message: 'Invalid credentials' });
    const isMatch = await bcrypt.compare(password, user.password);
    if (!isMatch) return res.status(400).json({ message: 'Invalid credentials' });
    const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET, { expiresIn: '7d' });
    res.json({ token, user: { id: user._id, name: user.name, email: user.email } });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

module.exports = router;





const express = require('express');
const router = express.Router();
const Product = require('../models/Product');

// GET all with optional category filter and search
router.get('/', async (req, res) => {
  try {
    const { category, q } = req.query;
    const filter = {};
    if (category) filter.category = category;
    if (q) filter.title = new RegExp(q, 'i');
    const products = await Product.find(filter).sort({ createdAt: -1 });
    res.json(products);
  } catch (err) { res.status(500).json({ error: err.message }); }
});

// GET product by id
router.get('/:id', async (req, res) => {
  try {
    const p = await Product.findById(req.params.id);
    if (!p) return res.status(404).json({ message: 'Product not found' });
    res.json(p);
  } catch (err) { res.status(500).json({ error: err.message }); }
});

// Admin create product
router.post('/', async (req, res) => {
  try {
    const product = new Product(req.body);
    await product.save();
    res.status(201).json(product);
  } catch (err) { res.status(500).json({ error: err.message }); }
});

// Admin update
router.put('/:id', async (req, res) => {
  try {
    const product = await Product.findByIdAndUpdate(req.params.id, req.body, { new: true });
    res.json(product);
  } catch (err) { res.status(500).json({ error: err.message }); }
});

// Admin delete
router.delete('/:id', async (req, res) => {
  try {
    await Product.findByIdAndDelete(req.params.id);
    res.json({ message: 'Deleted' });
  } catch (err) { res.status(500).json({ error: err.message }); }
});

module.exports = router;



const express = require('express');
const router = express.Router();
const Order = require('../models/Order');

// create order
router.post('/', async (req, res) => {
  try {
    const order = new Order(req.body);
    await order.save();
    res.status(201).json(order);
  } catch (err) { res.status(500).json({ error: err.message }); }
});

// get orders for a user
router.get('/user/:userId', async (req, res) => {
  try {
    const orders = await Order.find({ user: req.params.userId }).populate('orderItems.product');
    res.json(orders);
  } catch (err) { res.status(500).json({ error: err.message }); }
});

module.exports = router;




const express = require('express');
const router = express.Router();
const braintree = require('braintree');

const gateway = new braintree.BraintreeGateway({
  environment: braintree.Environment.Sandbox,
  merchantId: process.env.BRAINTREE_MERCHANT_ID,
  publicKey: process.env.BRAINTREE_PUBLIC_KEY,
  privateKey: process.env.BRAINTREE_PRIVATE_KEY,
});

// Get client token
router.get('/token', async (req, res) => {
  try {
    const response = await gateway.clientToken.generate({});
    res.json({ clientToken: response.clientToken });
  } catch (err) { res.status(500).json({ error: err.message }); }
});

// Checkout (create transaction)
router.post('/checkout', async (req, res) => {
  try {
    const { nonce, amount } = req.body;
    const result = await gateway.transaction.sale({
      amount: amount,
      paymentMethodNonce: nonce,
      options: { submitForSettlement: true }
    });
    if (result.success) return res.json({ success: true, transaction: result.transaction });
    res.status(400).json({ success: false, message: result.message });
  } catch (err) { res.status(500).json({ error: err.message }); }
});

module.exports = router;








require('dotenv').config();
const express = require('express');
const connectDB = require('./config/db');
const cors = require('cors');
const bodyParser = require('body-parser');

const app = express();
app.use(cors());
app.use(bodyParser.json());

connectDB(process.env.MONGO_URI);

// routes
app.use('/api/auth', require('./routes/auth'));
app.use('/api/products', require('./routes/products'));
app.use('/api/orders', require('./routes/orders'));
app.use('/api/payments', require('./routes/payments'));

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server started on ${PORT}`));





require('dotenv').config();
const connectDB = require('../config/db');
const Product = require('../models/Product');

const products = [
  { title: 'Classic White T-Shirt', category: 'Clothing', description: '100% cotton.', price: 399, image: '', countInStock: 10 },
  { title: 'Noise-Cancelling Headphones', category: 'Electronics', description: 'Long battery life.', price: 2999, image: '', countInStock: 5 },
  { title: 'Running Shoes', category: 'Footwear', description: 'Lightweight.', price: 1999, image: '', countInStock: 20 }
];

(async function seed() {
  try {
    await connectDB(process.env.MONGO_URI);
    await Product.deleteMany({});
    await Product.insertMany(products);
    console.log('Seeded products');
    process.exit();
  } catch (err) {
    console.error(err);
    process.exit(1);
  }
})();




{
  "name": "megamart-frontend",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "axios": "^1.4.0",
    "bootstrap": "^5.3.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.12.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build"
  }
}





import React, { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import API from '../api/api';

export default function ProductPage() {
  const { id } = useParams();
  const [product, setProduct] = useState(null);
  const navigate = useNavigate();

  useEffect(() => {
    API.get(`/products/${id}`).then(res => setProduct(res.data)).catch(console.error);
  }, [id]);

  const addToCart = () => {
    const cart = JSON.parse(localStorage.getItem('cart') || '[]');
    cart.push({ productId: product._id, title: product.title, price: product.price, qty: 1 });
    localStorage.setItem('cart', JSON.stringify(cart));
    navigate('/cart');
  };

  if (!product) return <div>Loading...</div>;
  return (
    <div className="row">
      <div className="col-md-6">
        <img src={product.image || 'https://via.placeholder.com/600x400'} alt={product.title} className="img-fluid" />
      </div>
      <div className="col-md-6">
        <h3>{product.title}</h3>
        <p>{product.description}</p>
        <h4>₹{product.price}</h4>
        <button className="btn btn-success" onClick={addToCart}>Add to cart</button>
      </div>
    </div>
  );
}
