🌾 eFarming — Direct Farmer-to-Consumer Marketplace

eFarming is a full-stack Django web application that connects local farmers directly with customers, removing middlemen. Farmers list their produce, manage orders and track their farm from a personal dashboard. Customers browse farmers' shops, fill a cart, check out and track deliveries. An admin panel oversees the whole platform.

Built for Kerala, India (timezone Asia/Kolkata, currency ₹), but the structure works for any region.

✨ Features
👨‍🌾 Farmers
Register with phone, area and ID proof; account stays pending until an admin approves it
Personal dashboard with sales stats, charts (Chart.js), recent activity feed and farm task list
Add / edit / delete crops (name, category, price per kg, stock, photo, description)
Manage orders: Pending → Packed → Shipped → Delivered
Handle customer return requests (approve / reject) and cancellation requests (approval refunds the customer's wallet)
Request a soil pH test (photo, location, preferred slot); the admin enters the lab result and it appears on the farmer's profile
Subsidy & wallet: farmers with 5+ acres are eligible for a ₹5,000 subsidy credited by the admin
Receive messages from customers and send suggestions to the admin
🛒 Customers
Search farmers by name, area or crop; browse each farmer's shop
Cart with AJAX add/remove, a discount code applied via session, single-item and full-cart checkout
Order success page, printable bill / invoice, and order tracking
Request returns, manage address and profile, wallet balance (receives refunds)
Live username-availability check during registration
Chat messaging with the platform
🛡️ Admin (superuser)
Custom dashboard at /my-admin/ (separate from Django's /admin/)
Approve, reject, edit or delete farmers; delete customers, crops and suggestions
Grant subsidies and schedule the next subsidy date
Manage pH test requests and enter results
Edit site contact info (location, email, phone, working hours)
Maintenance mode with a custom announcement banner
Update own profile photo and password
🌱 Crop Recommendation
/crop-prediction/ takes N, P, K, pH, rainfall (and optional temperature) and suggests a crop (Rice, Maize, Tea/Coffee, Chickpea/Barley, Melon, Jute, Banana/Grapes, Tomato…).
This is a simple rule-based demo, not a trained ML model.
🧰 Tech Stack
Layer	Technology
Backend	Python, Django 6.0
Database	SQLite (db.sqlite3)
Frontend	Django templates, Bootstrap 5.3, Font Awesome 6.4, Animate.css, Chart.js, Google Fonts (Manrope, Playfair Display)
Media	Pillow (image uploads)
CI	GitHub Actions (flake8 + pytest, Python 3.9–3.11)
📁 Project Structure
efarming-project/
├── efarming_project/        # Project config
│   ├── settings.py
│   ├── urls.py              # All routes
│   ├── wsgi.py / asgi.py
├── main_app/                # Main application
│   ├── models.py            # Data models
│   ├── views.py             # All view logic
│   ├── forms.py             # Registration / profile / crop forms
│   ├── admin.py             # Django admin registrations
│   ├── migrations/          # 13 migrations
│   └── templates/main_app/  # HTML templates (dashboards, cart, invoice, ...)
├── media/                   # Uploaded images (crops, profiles, pH samples)
├── db.sqlite3               # Sample development database
├── manage.py
└── .github/workflows/       # CI pipeline
🗃️ Data Models
Model	Purpose
CustomerProfile	Customer details, address, wallet balance
FarmerProfile	Farmer details, approval flag, land area, wallet, soil pH, subsidy date
Crop	Produce listed by a farmer (category, price/kg, stock, image)
Order	Purchase with status workflow and return reason
CartItem	Items in a customer's cart
PHTestRequest	Soil test booking and its status
Payout, Dispute	Farmer payout requests and order disputes
ActivityLog, DailyStats	Dashboard activity feed and visitor counts
Suggestion, FarmerMessage, ChatMessage	Messaging and feedback
AdminProfile	Admin profile photo
SiteSettings, SiteSetting	Maintenance mode / public contact info
🚀 Getting Started
Prerequisites
Python 3.12+ (Django 6.0 requires it)
pip
Setup
bash
# 1. Clone
git clone https://github.com/<your-username>/efarming-project.git
cd efarming-project

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install "django>=6.0" pillow

# 4. Apply migrations
python manage.py migrate

# 5. Create an admin account
python manage.py createsuperuser

# 6. Run the server
python manage.py runserver

Open http://127.0.0.1:8000/

The repository ships with a sample db.sqlite3. To start clean, delete it before step 4.

Key URLs
URL	Description
/	Home, farmer search
/register/farmer/ · /register/customer/	Registration
/login/	Login (redirects by role)
/farmer-dashboard/	Farmer dashboard
/my-dashboard/	Customer dashboard
/cart/	Shopping cart
/my-orders/	Order history
/my-admin/	Custom admin dashboard (superuser only)
/admin/	Django admin
/crop-prediction/	Crop recommendation
Typical Workflow
A farmer registers → admin approves from /my-admin/
The farmer adds crops from the dashboard
A customer registers, browses the farmer's shop and adds items to the cart
Checkout creates orders; the farmer updates status through to delivery
Returns and cancellations are handled by the farmer; refunds go to the customer's wallet
⚠️ Known Issues & Recommended Improvements

This project works well as a demo or college project. Before any real deployment, address the following:

Missing pieces

crop_predict.html template is referenced by the crop_prediction view but is not in the repo, so the page will error until it is added.
No requirements.txt, although the CI workflow looks for one.
tests.py is empty, so the CI pytest step has nothing to run.
main.py is leftover PyCharm boilerplate and can be deleted.

Payments

There is no real payment gateway. confirm_payment and process_cart simply create the order.
Stock is decremented without checking availability, so stock can go negative.

Security

SECRET_KEY is hard-coded and DEBUG = True; move these to environment variables.
update_order_status, update_settings, apply_discount and delete_order-style views lack role/ownership checks, so any user could modify other farmers' orders or settings. Add @login_required and ownership checks.
apply_discount trusts the discount value sent by the browser; validate codes on the server.
download_bill and track_order should verify the order belongs to the requesting user.
ALLOWED_HOSTS is empty; set it for production.

Code quality

Duplicate definitions (register_customer, UserUpdateForm, CustomerProfileUpdateForm, request_return route) should be consolidated.
The 'Cancellation Requested' and 'Cancelled' statuses are used in logic but missing from Order.STATUS_CHOICES.
views.py is ~1,300 lines; consider splitting by role (farmer / customer / admin).
media/ (about 65 MB of test images) and db.sqlite3 should be in .gitignore instead of the repo.
The homepage adds a fixed +150 to the customer count for display; remove it for real figures.

Feature ideas

Payment integration (Razorpay / UPI), real weather API for the farmer widget
Product reviews and ratings (the homepage satisfaction rate is currently static)
ML-based crop recommendation, email/SMS notifications, REST API
