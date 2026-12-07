🌾 eFarming
A direct-to-consumer marketplace that connects local farmers with customers — no middlemen, fair prices, fresh produce.

Show Image Show Image Show Image Show Image

🌱 About the Project

Small and local farmers often lose a large share of their income to intermediaries, while consumers pay more for produce that is less fresh. eFarming is a full-stack Django web application that closes this gap by letting farmers list their crops directly and letting customers buy them with transparent pricing and order tracking.

Beyond the marketplace, eFarming offers farmers practical agricultural support such as soil pH testing requests, weather updates, subsidy reminders, and a dashboard to monitor sales and visitors.

✨ Key Features

👨‍🌾 For Farmers
Registration with ID-proof upload and admin approval workflow
Crop management: add, edit, and remove listings with price per kg, stock, images, and descriptions
Dashboard with daily visitor statistics and an activity log
Order management with status updates (e.g., Pending → Delivered)
Payout requests and wallet balance tracking
Soil pH test booking with location, date/time, and photo upload
Profile with bio, land area, soil pH level, weather update, and next subsidy date
Inbox for customer messages and chat

🛒 For Customers
Browse and search fresh produce by category
Shopping cart with quantity management
Order placement, order tracking, and return requests with reasons
Dispute reporting for problematic orders
Profile with delivery address (state, city, area, pincode) and wallet balance
Direct chat and messaging with farmers

🛡️ For Administrators
Approve or reject farmer registrations
Monitor orders, disputes, and payouts
Manage soil test requests and assign agents
Site settings: contact details, working hours, announcements, and maintenance mode
Review farmer suggestions

🛠️ Tech Stack

Layer	Technology

Backend	  :Python, Django
Database  :SQLite (development)
Frontend  :Django Templates, HTML, CSS, JavaScript
Media	  :Django file/image uploads (Pillow)
IDE       :PyCharm

📂 Project Structure
Folder / File	        Description
efarming_project/	Project settings, URL configuration, WSGI/ASGI
main_app/	        Core application
main_app/models.py	Database models (crops, orders, profiles, etc.)
main_app/views.py	Request handling and business logic
main_app/urls.py	App-level URL routes
main_app/templates/	HTML templates
main_app/static/	CSS, JavaScript, and images
media/	                User uploads (crop images, ID proofs, profile photos)
db.sqlite3	        Development database
manage.py	        Django command-line utility
README.md	        Project documentation


🗄️ Data Model

The main_app application is built around the following core models:

Model	        Purpose

FarmerProfile	:Farmer details, approval status, land area, soil pH, wallet
CustomerProfile	:Customer contact, address, and wallet balance
AdminProfile	:Administrator profile
Crop	        :Produce listings (name, category, price/kg, stock, image)
CartItem	:Items a customer has added to their cart
Order	        :Purchases with quantity, total price, payment ID, and status
Dispute	        :Issues raised against an order
Payout	        :Farmer payout requests
PHTestRequest	:Soil pH test bookings and assigned agents
ChatMessage	:One-to-one messages between users
FarmerMessage	:Enquiries sent to farmers
Suggestion	:Feedback sent to the admin
DailyStats	:Daily visitor counts per farmer
ActivityLog	:Farmer dashboard activity feed
SiteSettings 	:Maintenance mode, announcements, contact info

🚀 Getting Started

Prerequisites

Python 3.10 or higher
pip and venv
Git


Installation

1.Clone the repository

git clone https://github.com/yourusername/efarming-project.git
cd efarming-project

2.Create and activate a virtual environment

# macOS / Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate

3.Install dependencies

pip install django pillow

(If a requirements.txt is available, use pip install -r requirements.txt instead.)

4.Apply database migrations

python manage.py migrate

5.Create an administrator account

python manage.py createsuperuser

6.Start the development server

python manage.py runserver

Open your browser at http://127.0.0.1:8000/

💡Usage

Role	      How to get started

Customer      Register, browse crops, add to cart, and place an order
Farmer	      Register, upload ID proof, wait for admin approval, then list your crops
Admin	      Log in at /admin/ to approve farmers and manage the platform


📄 License

This project is licensed under the MIT License. See the LICENSE file for details.
