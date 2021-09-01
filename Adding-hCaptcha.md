# What is hCaptcha?
You can read more about hCaptcha on there website [here](https://www.hcaptcha.com/)

# How do I get an hCaptcha account?

1) Visit their signup page [here](https://dashboard.hcaptcha.com/signup) to get a free account! 

2) Once youve created an account youll be greated with this page.

![Welcome to hCaptcha](https://i.imgur.com/c3ScDuj.png)

3) Copy down both the Sitekey and the Secret and use those in the respective environment variables inside Netlify (`REACT_APP_HCAPTCHA_SITE_KEY` and `REACT_APP_HCAPTCHA_SECRET_KEY`) 

4) Make sure to set `REACT_APP_ENABLE_HCAPTCHA` to `true`