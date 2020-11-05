# Code structure
Murmur consists of multiple Django apps. Followings are our custom apps:
* [http_handler](https://github.com/haystack/murmur/tree/master/http_handler): Contains codes for the Murmur web interface, such as javascript, CSS, and images.
* [schema](https://github.com/haystack/murmur/tree/master/schema): Defines schema of the Murmur database.
* [browser](https://github.com/haystack/murmur/tree/master/browser): Renders the Murmur web interfaces.
* [smtp_handler](https://github.com/haystack/murmur/tree/master/smtp_handler): Contains codes for the so-called Murmur email interface. This code triggers when a user sends an email to one of Murmur mailing lists.
* [gmail_setup](https://github.com/haystack/murmur/tree/master/gmail_setup): Google integration.
* [registration](https://github.com/haystack/murmur/tree/master/registration) is a 3rd-party Django app, so you don't need to edit this code most of the times, but if you have any issue regarding Murmur accounts (e.g., account creation, password reset), this code is a place to look.

⭐ [engine](https://github.com/haystack/murmur/tree/master/engine) is not a Django app, but just a folder that includes the backend code of Murmur. 