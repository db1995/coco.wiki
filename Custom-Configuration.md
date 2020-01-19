Coco provides a lot of common default configuration, you can also change these configurations by modifying `application.yml`.

The configuration includes the following sections:
* **`max-customer-per-service`**: capability of one service at the same time, default is `2`.
* **`welcome`**: welcome words when customers coming，default is `Welcome! Any questions?`.
* **`auto-reply-after-work`**: auto-reply for all service off work, default is `Sorry, we are all off, you can leave your questions and we will respond to you.`.
* **`unified-service-name`**: unified customer service name, default is `Great Company`.
* **`always-display-unified-service-name`**: true means always display unified service name, false means display the specific name of service, default is `true`.
* **`service-down`**：auto-reply when customer service is offline，default is `Sorry, the service network is abnormal and disconnected`.