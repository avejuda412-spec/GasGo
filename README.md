# GasGo
rom flask import Flask, request, jsonify

app = Flask(__name__)

# Simulated database
database = {
    'users': [],
    'stores': [
        {'id': 1, 'name': 'Bay Gas', 'location': 'Port Elizabeth', 'price_9kg': 230, 'availability': True},
        {'id': 2, 'name': 'Gas Connection', 'location': 'Port Elizabeth', 'price_9kg': 240, 'availability': True},
        {'id': 3, 'name': 'Fennel', 'location': 'Port Elizabeth', 'price_9kg': 235, 'availability': False},
    ],
    'orders': []
}

# Helper functions
def create_order(store_id, customer_name, contact, pay_later=False):
    order = {
        'store_id': store_id,
        'customer': customer_name,
        'contact': contact,
        'pay_later': pay_later,
        'status': 'pending'
    }
    database['orders'].append(order)
    notify_store_owner(store_id, order)
    return order

def notify_store_owner(store_id, order):
    store = next((s for s in database['stores'] if s['id'] == store_id), None)
    if store:
        print(f"Notification: New order for {store['name']} from {order['customer']}, contact: {order['contact']}")

def list_available_gas():
    return [store for store in database['stores'] if store['availability']]

# Flask endpoints
@app.route('/stores', methods=['GET'])
def get_available_stores():
    return jsonify(list_available_gas())

@app.route('/order', methods=['POST'])
def place_order():
    data = request.get_json()
    required_fields = ['store_id', 'customer', 'contact']
    if not all(field in data for field in required_fields):
        return jsonify({'error': 'Missing required fields'}), 400
    order = create_order(
        store_id=data['store_id'],
        customer_name=data['customer'],
        contact=data['contact'],
        pay_later=data.get('pay_later', False)
    )
    return jsonify(order), 201

# Run the app
if __name__ == '__main__':
    app.run(debug=True)
GasGo Flask Backend

This is a simple Flask backend for the GasGo app, which allows users to view gas availability and place orders.

Setup Instructions:

1. Install Flask:
   pip install flask

2. Run the app:
   python app.py

3. API Endpoints:
   - GET /stores
     Returns a list of available gas stores.

   - POST /order
     Place an order by sending JSON with:
     {
       "store_id": 1,
       "customer": "Your Name",
       "contact": "Your Contact",
       "pay_later": true
     }

The app runs on http://localhost:5000 by default.
