## MondidoGateway Documentation for ActiveMerchant

### Topics
* 1. Introduction
* 2. Code Example: purchase
* 3. Features
  * 3.1 Methods
  * 3.2 Security
* 4. FAQ
  * 4.1 How ActiveMerchant differs from Mondido SDK

### 1. Introduction
[ActiveMerchant](https://github.com/Shopify/active_merchant) is library extracted from Shopify that let developers easily switch from one payment gateway to another. That said, we've added Mondido to ActiveMerchant, and as many gateways there, we have our peculiarities that are documented here.

### 2. Code Example: purchase
The simplest purchase can be achieve with the following code:

```ruby
# Use the Mondido test servers
ActiveMerchant::Billing::Base.mode = :test

gateway = ActiveMerchant::Billing::MondidoGateway.new(
    :merchant_id => "123",
    :api_token => "23182e1890e182hfwh9f121e",
    :hash_secret => "$2a$45$s0OIscLdJdxojBUK1fS7t.",
    :public_key => File.read('my-public-key.pem') # optional
    # We also provided support for Certificate and Public Key Pinning:
    # See "Security" in this wiki for more details.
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

### 3. Features
Through Mondido ActiveMerchant you'll be able to do:
- Purchase
- Authorization
- Capture
- Void
- Refund
- Recurring Payments [will be deprecated on ActiveMerchant]
- Store Card
- Unstore Card

### 3.1 Methods
Test

### 3.2 Security
Test

### 4. FAQ
Test
