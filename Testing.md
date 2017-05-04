## Setup

Override parameter:

    parameters:
        pm.googleauthenticator.class: PM\Bundle\GoogleAuthenticatorBundle\Test\GoogleAuthenticatorTestService

## Usage

To test a valid code response use `GoogleAuthenticatorTestService::CODE_VALID` or `123456`. A invalid code would be `GoogleAuthenticatorTestService::CODE_INVALID` or any other digits.
    