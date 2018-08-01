# PaymentGatewayInterface interface

Your payment gateway class must implement PaymentGatewayInterface interface.

Example of your PaymentGateway class:

```php

<?php namespace VendorNema\PluginName\Classes\Helpers;

use Lovata\OrdersShopaholic\Interfaces\PaymentGatewayInterface;

class PaymentGateway implements PaymentGatewayInterface
{
    /** @var array - response from payment gateway */
    protected $arResponse = [];
    protected $arRequestData = [];
    protected $sRedirectURL = '';
    protected $sMessage = '';
    protected $bIsRedirect = false;
    protected $bIsSuccessful = false;
    
    protected $obResponse;
    
    /**
    * Return true, if response has redirect URL
    * @return bool
    */
    public function isRedirect() : bool
    {
        return $this->bIsRedirect;
    }
    
    /**
    * Return true, if purchase is successful
    * @return bool
    */
    public function isSuccessful() : bool
    {
        return $this->bIsSuccessful;
    }
    
    /**
    * Get response array
    * @return array
    */
    public function getResponse() : array
    {
        return $this->arResponse;
    }
    
    /**
    * Get redirect URL
    * @return string
    */
    public function getRedirectURL() : string
    {
        return $this->sRedirectURL;
    }
    
    /**
    * Get error message from payment gateway
    * @return string
    */
    public function getMessage() : string
    {
        return $this->sMessage;
    }
    
    /**
    * Prepare data for request in payment gateway
    * @param \Lovata\OrdersShopaholic\Models\Order $obOrder
    */
    public function purchase($obOrder)
    {
        $this->obOrder = $obOrder;
        $this->obPaymentMethod = $obOrder->payment_method;
        
        $this->arRequestData = [
            'currency'   => $this->obPaymentMethod->gateway_currency,            
            'secred_key' => $this->getGatewayProperty('secred_key'),            
            'total_cost' => $this->obOrder->total_price_value,            
            'user_name'  => $this->getOrderProperty('name'),            
        ];
        
         //Send request to payment gateway
        $this->obResponse = ...;
        
         //Set redirect URL or error message
        if ($this->obResponse->...) {
            $this->sRedirectURL = $this->obResponse->...;
            $this->bIsRedirect = true;
        } elseif ($this->obResponse->...) {
            //Payment is success
            $this->bIsSuccessful = true;
        } else {
            $this->sMessage = $this->obResponse->...;
        }
    }
}

```