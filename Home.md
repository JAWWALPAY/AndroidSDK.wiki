Welcome to the AndroidSDK wiki!
Add the library to your project dependencies  
Pass the following intents to the pay Activity: 
paymentKey : your generated payment key. 
IframeID : your IframeID. 
String paymentKey=" "; int IframeID; 
 
Intent pay_intent = new Intent(this, Pay.class); 
 
pay_intent.putExtra(IntentKeys.PAYMENT_KEY, paymentKey); 
 
pay_intent.putExtra(String.valueOf(IntentKeys.IFRAMEI D), IframeID); 
 
Finally start the activity for the passed intent values. 
 
startActivity(pay_intent); 