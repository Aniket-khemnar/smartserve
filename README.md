# SmartServe – Waiter-Driven Hotel Food Ordering & Management SaaS

## Project Overview

SmartServe is a comprehensive hotel food ordering and management system designed for premium hotel operations. The system follows a waiter-driven model where customers do not interact directly with the system. Waiters handle all interactions, from greeting customers to taking orders and managing the entire dining experience.

## Core Features

### 🏨 Hotel Management
- Multi-hotel support (SaaS model)
- Floor and zone management
- Table management with status tracking (AVAILABLE, RESERVED, OCCUPIED, CLEANING)
- Booking system for reservations

### 👨‍🍳 Waiter Web App
- **Dashboard**: View assigned tables, active sessions, and pending orders
- **Order Management**: 
  - Create orders with menu items
  - Customize orders with portion sizes and add-ons
  - Add special notes (e.g., "Less spicy", "No garlic")
  - Modify or cancel orders (with audit logging)
  - Track order status in real-time
- **Table Management**: View assigned tables and zones
- **Notifications**: Receive real-time notifications for order updates

### 🍳 Kitchen Display System (KDS)
- **Dashboard**: View all orders sorted by time and priority
- **Order Processing**:
  - Accept/reject orders
  - Mark orders as cooking
  - Report delays
  - Mark orders as ready
- **Real-time Updates**: Live order status tracking

### 👔 Admin Panel
- **Hotel Setup**: Manage floors, tables, zones
- **Menu Management**: 
  - Categories and items
  - Pricing with GST slabs
  - Portion sizes and add-ons
  - Availability control
- **Staff Management**: 
  - Create waiter accounts
  - Assign tables/zones to waiters
  - Manage shift schedules
- **Booking Management**: Handle reservations and walk-ins
- **Live Monitoring**: 
  - Active tables and orders
  - Waiter workload tracking
  - Kitchen order status
- **Reports**: Revenue and order statistics
- **Billing**: Generate bills, process payments

### 💰 Billing System
- Automatic bill generation from table sessions
- GST/tax calculation
- Service charge and discounts
- Multiple payment methods (Cash, Card, UPI, Wallet)
- Split payments support
- Invoice generation

### 📊 Feedback System
- Customer feedback linked to bills
- Ratings for food, service, ambiance
- Staff rating (waiter)
- Anonymous feedback option

### 🔔 Notifications
- Real-time notifications for:
  - Order placed/accepted/ready
  - Order delays
  - Bill generated
  - Payment received
  - Table assignments

### 📝 Audit Logging
- Complete audit trail for:
  - Order creation
  - Order modifications
  - Item additions/removals
  - Order cancellations
  - Status changes

## Technology Stack

- **Backend**: Django 3.0+
- **API**: Django REST Framework
- **Database**: MySQL (configurable)
- **Authentication**: JWT (Simple JWT)
- **API Documentation**: drf-yasg (Swagger)

## Project Structure

```
smartserve/
├── core/              # Common models and utilities
├── users/             # User management and authentication
├── hotel/             # Hotel, table, booking, session management
├── menu/              # Menu items, categories, add-ons, GST
├── orders/            # Order management and audit logs
├── kitchen/           # Kitchen display system
├── billing/           # Billing and payment management
├── notifications/     # Notification system
├── feedback/          # Customer feedback
├── dashboard/         # Admin dashboard and reports
└── accounts/          # Account management
```

## Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd smartserve
```

2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install django djangorestframework djangorestframework-simplejwt drf-yasg mysqlclient
```

4. **Configure database**
Update `smartserve/settings.py` with your database credentials:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'smartserve',
        'USER': 'your_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

5. **Run migrations**
```bash
python manage.py makemigrations
python manage.py migrate
```

6. **Create superuser**
```bash
python manage.py createsuperuser
```

7. **Run server**
```bash
python manage.py runserver
```

## API Endpoints

### Authentication
- `POST /api/token/` - Get JWT token
- `POST /api/token/refresh/` - Refresh JWT token

### Waiter APIs
- `GET /api/waiter/orders/dashboard/` - Waiter dashboard
- `GET /api/waiter/orders/assigned_tables/` - Get assigned tables
- `POST /api/waiter/orders/create_order/` - Create new order
- `POST /api/waiter/orders/{id}/modify_order/` - Modify order
- `POST /api/waiter/orders/{id}/mark_served/` - Mark order as served
- `GET /api/waiter/orders/ready_orders/` - Get ready orders

### Kitchen APIs
- `GET /api/kitchen/orders/dashboard/` - Kitchen dashboard
- `POST /api/kitchen/orders/{id}/accept_order/` - Accept order
- `POST /api/kitchen/orders/{id}/reject_order/` - Reject order
- `POST /api/kitchen/orders/{id}/start_cooking/` - Start cooking
- `POST /api/kitchen/orders/{id}/mark_ready/` - Mark order ready
- `POST /api/kitchen/orders/{id}/report_delay/` - Report delay

### Admin APIs
- `GET /api/admin/overview/` - Overview statistics
- `GET /api/admin/live_monitoring/` - Live monitoring
- `GET /api/admin/waiter_workload/` - Waiter workload
- `GET /api/admin/reports/` - Generate reports

### Billing APIs
- `POST /api/billing/bills/generate_bill/` - Generate bill
- `POST /api/billing/bills/{id}/add_payment/` - Add payment
- `POST /api/billing/bills/{id}/finalize/` - Finalize bill

### Menu APIs
- `GET /api/menu/items/` - List menu items
- `GET /api/menu/categories/` - List categories

### Notifications
- `GET /api/notifications/` - List notifications
- `POST /api/notifications/{id}/mark_read/` - Mark as read
- `GET /api/notifications/unread_count/` - Unread count

## API Documentation

Access Swagger documentation at:
```
http://localhost:8000/swagger/
```

## User Roles

1. **WAITER**: Take orders, manage tables, serve customers
2. **KITCHEN**: Process orders, update order status
3. **ADMIN**: Hotel administration, staff management, reports
4. **MANAGER**: Reports and monitoring
5. **SAAS_ADMIN**: Multi-hotel control

## Order Lifecycle

1. **Booking/Walk-in** → Table assigned
2. **Table Occupied** → TableSession created
3. **Waiter Takes Order** → Order created (PLACED)
4. **Kitchen Accepts** → Order status: ACCEPTED
5. **Kitchen Starts Cooking** → Order status: COOKING
6. **Order Ready** → Order status: READY
7. **Waiter Serves** → Order status: SERVED
8. **Bill Requested** → Bill generated
9. **Payment Done** → Bill finalized
10. **Session Closed** → Table status: CLEANING → AVAILABLE

## Edge Cases Handled

- ✅ Customer changes mind (order modification)
- ✅ Item out of stock (availability management)
- ✅ Table shift mid-meal (session management)
- ✅ Partial payment (split payments)
- ✅ Waiter shift change (assignment management)
- ✅ Power/network issue recovery (audit logs)

## Security Features

- Role-based access control
- JWT authentication
- Order modification audit logs
- Payment reconciliation logs
- Secure API endpoints

## Future Enhancements

- Real-time WebSocket notifications
- Mobile app for waiters
- Advanced analytics and reporting
- Integration with POS systems
- Customer loyalty programs
- Inventory management

## License

[Your License Here]

## Contributors

[Your Name/Team]
