# Assignment: OrderHub

- Track: Backend - Java Track  |  Module: Module 10

## Brief (from Airtribe)

<h2>Problem statement</h2><p>Slice of Heaven, a single pizza shop, needs the backend for its ordering system. Build it as a Java console application with no database or real payment gateway.</p><p><br><br><strong>Menu</strong></p><ul><li><p>A pizza needs a size (small 200, medium 300, large 400 INR) and a crust (thin, thick, cheese burst). Cheese burst adds 80.</p></li><li><p>Optional: extra cheese (+60), toppings (+40 each), gluten-free (+50) and spice level 0–3. A built pizza cannot be changed.</p></li><li><p>Presets are all medium: Margherita (thin, extra cheese), Pepperoni (thick, extra cheese, pepperoni, spice 2), Veggie (thin, capsicum, onion, spice 1).</p></li><li><p>The Italian combo is Margherita + garlic bread (120). The Mexican combo is Pepperoni + nachos (150). Combo items must never be mixed.</p></li></ul><p><br><br><strong>Billing and checkout</strong></p><ul><li><p>Offers: festive 10% off, or a flat 150 off when the subtotal is 1,000 or more. Only the best single offer applies.</p></li><li><p>Tax is 5% of the subtotal before discount. Money is shown to two decimals.</p></li><li><p>The customer picks UPI or card at checkout (simulated).</p></li><li><p>Before any payment, reject the order if the total is above 10,000, the country is blocked, or the user is past 5 orders in an hour.</p></li></ul><p><br><br><strong>Order life cycle.</strong> Any other action is an error.</p><img src="https://space-mycohort-web.sgp1.digitaloceanspaces.com/2026/12/24/YC2ZW68FROCWPKWU.png" style="max-width: 100%; margin: 0.5rem 0px; border-radius: 0.26456rem; border: 4px solid var(--surface-hover, #eee);"><p></p><p><strong>Notifications and refunds</strong></p><ul><li><p>Inventory, analytics and notification services react to every status change. Any of them can unsubscribe.</p></li><li><p>Messages go by email, SMS or push, switchable while the program runs. Each carries a timestamp and the shop’s signature. Orders whose items total 5,000 or more are also marked urgent.</p></li><li><p>Refunds escalate: executive (up to 200), senior executive (up to 1,000), manager (up to 5,000).</p></li></ul><h2>Objectives</h2><p>You will practise turning requirements into clean, extensible low-level design. By the end you should be able to:</p><ul><li><p>Apply Singleton, Builder, Factory and Abstract Factory to object creation.</p></li><li><p>Apply Strategy, Observer, State, Decorator and Chain of Responsibility to behaviour.</p></li><li><p>Follow the SOLID principles.</p></li><li><p>Explain why each pattern fits, and where you chose not to use one.</p></li><li><p>Add a new offer, channel or fraud check without editing the code that uses it.</p></li></ul><h2><br>Steps</h2><p>Work in this order and run your code after each step.</p><ol><li><p><strong>Plan the contracts.</strong> List the entities, interfaces and relationships before coding.</p></li><li><p><strong>Settings.</strong> Write AppSettings (shop name, currency, tax rate, limits) as a thread-safe lazy Singleton.</p></li><li><p><strong>Menu.</strong> Complete the Pizza builder, then add the preset factory and the two combo factories.</p></li><li><p><strong>Billing.</strong> Write the offers, bill calculator and formatter. Send receipts to the console or a file through one interface.</p></li></ol><ul><li><p>Check: both combos plus a large cheese burst pizza with olives gives subtotal 1550.00, festive discount 155.00, tax 77.50, total 1472.50.</p></li></ul><ol start="5"><li><p><strong>Fraud checks.</strong> Chain the amount, location and frequency checks. Stop at the first check that fails.</p></li><li><p><strong>Order states.</strong> Implement the life cycle table. Only checkout may place an order.</p></li></ol><ul><li><p>Check: a rejected or unpaid order stays in Draft and nobody is notified.</p></li></ul><ol start="7"><li><p><strong>Notifications.</strong> Add observers, channels and stackable message decorators.</p></li><li><p><strong>Refunds.</strong> Build the escalation chain.</p></li><li><p><strong>Wire it up.</strong> In Main, demonstrate a successful order, a channel switch, an unsubscribe, a blocked order, an illegal action and four refunds.</p></li><li><p><strong>Review.</strong> Run every scenario from Main, then check your classes against SOLID.</p></li></ol><h2><br><br>Starter code</h2><p>Use these three snippets as your starting point. Put each public type in its own file. Everything else is yours to design.</p><p><br><strong>Contracts</strong></p><pre><code>public interface MenuItem {
&nbsp; &nbsp; String getName();
&nbsp; &nbsp; double getPrice();
}

public interface DiscountRule {
&nbsp; &nbsp; String getName();
&nbsp; &nbsp; double discountOn(double subtotal);
}

public interface PaymentStrategy {
&nbsp; &nbsp; boolean pay(double amount);
}

public interface OrderObserver {
&nbsp; &nbsp; void onStatusChanged(Order order); &nbsp; // you write Order
}
</code></pre><p><br><strong>Pizza builder</strong></p><pre><code>
public class Pizza implements MenuItem {
&nbsp; &nbsp; public enum Size { SMALL, MEDIUM, LARGE }
&nbsp; &nbsp; public enum Crust { THIN, THICK, CHEESE_BURST }

&nbsp; &nbsp; // TODO: private fields, private constructor, getName() and getPrice()

&nbsp; &nbsp; public static class Builder {
&nbsp; &nbsp; &nbsp; &nbsp; public Builder(Size size, Crust crust) { /* TODO */ }
&nbsp; &nbsp; &nbsp; &nbsp; // TODO: setters for optional fields, and build()
&nbsp; &nbsp; }
}</code></pre><p><br><br><strong>Fraud check chain</strong></p><pre><code>
public abstract class FraudCheck {
&nbsp; &nbsp; protected FraudCheck next;

&nbsp; &nbsp; public void setNext(FraudCheck next) {
&nbsp; &nbsp; &nbsp; &nbsp; this.next = next;
&nbsp; &nbsp; }

&nbsp; &nbsp; public boolean passes(Order order) {
&nbsp; &nbsp; &nbsp; &nbsp; // TODO: check this link, then pass to the next one
&nbsp; &nbsp; &nbsp; &nbsp; return false;
&nbsp; &nbsp; }

&nbsp; &nbsp; protected abstract boolean isAllowed(Order order);
}</code></pre><pre><code></code></pre>
