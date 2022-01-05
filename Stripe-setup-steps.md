### Login to Stripe and generate stripe key and secret from the stripe
![](https://awesomescreenshot.s3.amazonaws.com/image/1260979/19572518-d32e060e0473861358d8b5a91e6b06a9.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20220105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220105T084409Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=cd6f76edc8ee2cad129fd6da7ff5a3788f016945f6e2f553c7bd6f32c60cadc5)

* Update .env file in the project with Stripe key and secret
```
STRIPE_KEY=
STRIPE_SECRET=
```
* Setup webhooks with the following command. Replace {Domain} with project domain or IP
> - php artisan cashier:webhook --url "{Domain}/stripe/webhook"

* Fetch plans from Stripe to Local using the seeder
> - php artisan db:seed --class="SubscriptionPlansSeeder"

* Also make sure to enable customer portal in the stripe for payment checkouts.