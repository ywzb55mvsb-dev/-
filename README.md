# -
Вы можете заказывать вещи в школу например еду и тд вы можете платить чтобы мы что то сделали в вашей школе это будет анонимно(>^ω^&lt;) оплата наличкой в вашей школе от 10-13 лет  
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///school_food.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)

# ---------------- MODELS ----------------

class Food(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100))
    price = db.Column(db.Integer)

class Order(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    student_name = db.Column(db.String(100))
    food_id = db.Column(db.Integer, db.ForeignKey('food.id'))
    paid_cash = db.Column(db.Boolean, default=False)

# ---------------- INIT ----------------

@app.route('/init')
def init():
    db.create_all()

    # добавим еду (если пусто)
    if Food.query.count() == 0:
        db.session.add(Food(name="Сэндвич", price=500))
        db.session.add(Food(name="Сок", price=300))
        db.session.add(Food(name="Пицца кусок", price=800))
        db.session.commit()

    return "База создана"

# ---------------- FOOD ----------------

@app.route('/food', methods=['GET'])
def get_food():
    food = Food.query.all()
    return jsonify([
        {"id": f.id, "name": f.name, "price": f.price}
        for f in food
    ])

# ---------------- ORDER ----------------

@app.route('/order', methods=['POST'])
def create_order():
    data = request.json

    order = Order(
        student_name=data['student_name'],
        food_id=data['food_id'],
        paid_cash=False
    )

    db.session.add(order)
    db.session.commit()

    return jsonify({"message": "Заказ создан"}), 201

# ---------------- PAY CASH ----------------

@app.route('/pay/<int:order_id>', methods=['POST'])
def pay_cash(order_id):
    order = Order.query.get(order_id)

    if not order:
        return jsonify({"error": "Заказ не найден"}), 404

    order.paid_cash = True
    db.session.commit()

    return jsonify({"message": "Оплата наличкой подтверждена"})

# ---------------- ALL ORDERS ----------------

@app.route('/orders', methods=['GET'])
def get_orders():
    orders = Order.query.all()

    result = []
    for o in orders:
        food = Food.query.get(o.food_id)
        result.append({
            "id": o.id,
            "student": o.student_name,
            "food": food.name if food else "unknown",
            "paid_cash": o.paid_cash
        })

    return jsonify(result)

# ---------------- RUN ----------------

if __name__ == '__main__':
    app.run(debug=True)<img width="736" height="736" alt="IMG_4091" src="https://github.com/user-attachments/assets/24079d96-7b6b-4e09-8eaa-0398deacc57b" />
