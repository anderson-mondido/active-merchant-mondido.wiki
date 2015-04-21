## MondidoGateway Documentation for ActiveMerchant

### Topics
* 1. Introduction
* 2. Code Example: purchase
* 3. Features/Public Methods
* 4. FAQ
  * 4.1 How ActiveMerchant differs from Mondido SDK

### 1. Introduction
[ActiveMerchant](https://github.com/Shopify/active_merchant) is library extracted from Shopify that let developers easily switch from one payment gateway to another. That said, we've added Mondido to ActiveMerchant, and as many gateways there, we have our peculiarities that are documented here.

### 2. Code Example: purchase
The simplest purchase can be achieved with the following code:

```ruby
# Use the Mondido test servers
ActiveMerchant::Billing::Base.mode = :test

gateway = ActiveMerchant::Billing::MondidoGateway.new(
    :merchant_id => "123",
    :api_token => "23182e1890e182hfwh9f121e",
    :hash_secret => "$2a$45$s0OIscLdJdxojBUK1fS7t."
)

# ActiveMerchant accepts all amounts as Integer values in cents
amount = 1000  # $10.00

# If it's a Stored Card, you can pass a String containg the card Token
# instead of a CreditCard object, e.g., credit_card="54b9c601689"
credit_card = ActiveMerchant::Billing::CreditCard.new(
    :first_name         => 'Bob',
    :last_name          => 'Bobsen',
    :number             => '4111111111111111',
    :month              => '8',
    :year               => Time.now.year+1,
    :verification_value => '200' # also known as CVV2, CVC2, or CID
) 

options = {
	# One successful submission per order_id is allowed
	# Need to change after successful purchase
	:order_id => rand(1..1000000)
}

# Validating the card automatically detects the card type
if credit_card.validate.empty?
  # Capture $10 from the credit card
  response = gateway.purchase(amount, credit_card, options)

  if response.success?
    response = "Successfully charged $#{sprintf("%.2f", amount / 100)} " \
        + "to the credit card #{credit_card.display_number}"

    render body: response
  else
    raise StandardError, response.message
  end
end
```

### 3. Features/Public Methods  
Through Mondido ActiveMerchant you'll be able to do:
- 3.1 Purchase
- 3.2 Authorization
- 3.3 Capture
- 3.4 Void
- 3.5 Refund
- 3.6 Store Card
- 3.7 Unstore Card
- 3.8 Verify

**3.1 Purchase**  
Description: This is combined Authorize and Capture in one transaction.

```
purchase(money, payment, options)
    - money:            Integer with cents (e.g., 1000 means 10.00)
    - payment:          String with Card Token or CreditCard object
    - options:          Hash
```
Options available:  
For description of each, access our [API Docs](http://doc.mondido.com/api#transaction-create)
```
    :order_id           String * required (It's the payment_ref in Mondido API)
    :currency           String (default 'usd')
    :metadata           Hash
    :store_card         Boolean
    :plan_id            Integer
    :webhook            Hash
    :customer_ref       String
    :process            Boolean
```

**3.2 Authorization**  
Description: Validate the credit card and reserve the money for later collection

```
authorize(money, payment, options)
    The options are the same as purchase().  
```

**3.3 Capture**  
Description: References a previous “Authorize” and requests that the money be drawn down. It’s good practice (required) in many juristictions not to take a payment from a customer until the goods are shipped.

```
capture(money, authorization, options={})
    - money:            Integer with cents (e.g., 1000 means 10.00)
    - authorization:    Integer containing the ID of the authorized transaction
    - options:          Hash
```
No options available:  


**3.4 Void**  
Description: Entirely void a transaction. 

```
void(authorization, options={})
    - authorization:    Integer containing the ID of the authorized transaction
    - options:          Hash
```
Options available:  
```
    :reason             String * required
```

**3.5 Refund**  
Description: Refund money to a card.

```
refund(money, authorization, options={})
    - money:            Integer with cents (e.g., 1000 means 10.00)
    - authorization:    Integer containing the ID of the authorized transaction
    - options:          Hash
```
Options available:  
```
    :reason             String * required
```

**3.6 Store Card**  
Description: Store a Credit Card.

```
store(payment, options={})
    - payment:          CreditCard Object
    - options:          Hash
```
Options available:  
```
    :encrypted          String A comma separated string for the params that
                               you send encrypted. Default: encrypt everything.
    :customer_ref       String
    :customer_id        Integer
    :currency           String (default 'usd')
```

**3.7 Unstore Card**  
Description: Unstore a Credit Card.

```
unstore(id, options)
    - id:               Integer (Stored Card Id)
    - options:          Hash
```
No options available:  

**3.8 Verify**  
Description: Test a payment authorizing a value of 1.00, then void the transaction and refund the value.

```
verify(payment, options={})
    - payment:          CreditCard Object
    - options:          Hash
```
Options are the same as authorize() and void().

### 4. FAQ  
**4.1 How ActiveMerchant differs from Mondido SDK**  
ActiveMerchant aims to implement basically Purchase, Authorize, Capture, Refund and Void in a generic way that can be easy to switch between the gateways. It's great if you want simple transactions.  
  
However, if you want to leverage every API feature that Mondido offers for you, we strongly recommend you to check out our SDKs. The reasons for this are many: we own the SDK so we can push updates faster, the SDKs are more semantic in relation to our API so will be easier to hit the ground running and we also control deprecations.  

Have any questions? Ask support [at] mondido [dot] com.