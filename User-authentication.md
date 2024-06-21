For user authentication, we want to reuse existing open-source components that provide support for full authentication flow including email/password, and social login.
The login flow will depend on import flows we want to support where users store their list of ingredients (eg. Google Keep) 

For look and feel, we are considering to use Tailwind Sign-in and
Registration: https://tailwindui.com/components/application-ui/forms/sign-in-forms

Google OAuth2 can be used as fallback as previously inplemented in a previous project https://github.com/nicmart-dev/linguistnow/wiki/Google-Authentication