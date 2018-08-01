# abstract class AbstractPaymentGateway implements [PaymentGatewayInterface](https://github.com/lovata/oc-shopaholic-plugin/wiki/PaymentGatewayInterface)

AbstractPaymentGateway class makes it easy to add integration with your custom payment gateways.

Example of your PaymentGateway class:

```php

<?php namespace VendorNema\PluginName\Classes\Helpers;

use Lovata\OrdersShopaholic\Classes\Helper\AbstractPaymentGateway;

class PaymentGateway extends AbstractPaymentGateway
{
    /** @var array - response from payment gateway */
    protected $arResponse = [];
    protected $arRequestData = [];
    protected $sRedirectURL = '';
    protected $sMessage = '';
    
    protected $obResponse;
    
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
    */
    protected function preparePurchaseData()
    {
        $this->arRequestData = [
            'currency'   => $this->obPaymentMethod->gateway_currency,            
            'secred_key' => $this->getGatewayProperty('secred_key'),            
            'total_cost' => $this->obOrder->total_price_value,            
            'user_name'  => $this->getOrderProperty('name'),            
        ];
    }
    
    /**
    * Validate request data
    * @return bool 
    */
    protected function validatePurchaseData()
    {
        if (empty($this->arRequestData['currency'])) {
            $this->sMessage = 'Currency is required';
            return false;
        }
        
        return true;
    }
    
    /**
    * Send request to payment gateway
    */
    protected function sendPurchaseData()
    {
        //Send request to payment gateway
        $this->obResponse = ...;
        
    }
    
    /**
    * Process response from payment gateway 
    */
    protected function processPurchaseResponse()
    {
        //Set redirect URL or error message
        if ($this->obResponse->...) {
            $this->sRedirectURL = $this->obResponse->...;
            $this->bIsRedirect = true;
            
            $this->setWaitPaymentStatus();
        } elseif ($this->obResponse->...) {
            //Payment is success
            $this->bIsSuccessful = true;
            
            $this->setSuccessStatus();
        } else {
            $this->sMessage = $this->obResponse->...;
        }
    }
}

```