For some partners a JWT token system is used to supply additional parameters about a booking.

## PHP

Use a library like https://github.com/firebase/php-jwt
We use the JWT `exp` parameter to expire tokens.
The value of this param should be a unix timestamp no longer than about 30/60 minutes in the future.
Our system will throw an error when the current time has passed the timestamp given in `exp`.

### Example

```php
$secret = "SECRET_GIVEN_BY_SALONIZED";
$token = array(
    "exp" => 1357000000,
    "custom_param_1" => "foo",
    "custom_param_2" => "bar"
);

$url = "https://salonized.salonized.com/bookings/new?token=" . $token;
```