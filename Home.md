### NOTES

- create accounts for student to prevent fellow to input student id only and make attendance for the other
  - better alt: qr code, web camera is less expensive compared to barcode scanner?

##### IDEAS

- [ ] **Pick:**
  - [ ] If session storage does not contain lab-monitoring-app `user`, ask the user to pick: admin, teacher, student
  - [ ] Every page is viewable and assigns the user respectively according to the role for that page (admin, teacher, student); if user chooses to log in, then login and replace
  - [ ] **and then** Utilize free apis to provide random data 
- [ ] Lab report that shows default table **AND** a button that can call an api and replace the default table with interesting/ new data (better if related to labs and whatnot) 

##### README

- [x] add app screenshot
- [ ] auth0 callback logout urls, add same setting as yours

- [ ] trust the reader/ developer to figure things out

##### FRONTEND

- [ ] feature to monitor the vacancy and schedules of the laboratories in the UE CCSS building
- [ ] main layout
  - [ ] rnd logo - add link
  - [ ] lab monitoring - add link to index
- [x] home page (index)
  - [x] rnd background with short description etc
- [ ] teacher dashboard

  - [ ] **CURRENT** restrict access
    - [vue-js-permissions-on-routes](https://stackoverflow.com/questions/53840663/vue-js-permissions-on-routes)
    - [vue nav guards official doc](https://router.vuejs.org/guide/advanced/navigation-guards.html#global-before-guards)
    - [complete-guide-to-vue-user-authentication](https://auth0.com/blog/complete-guide-to-vue-user-authentication/#Protecting-Routes)
    - [the-prototype-this-auth-in-vue-main-js-always-null](https://community.auth0.com/t/the-prototype-this-auth-in-vue-main-js-always-null/31993)
  - [ ] lab report
  - [ ] my courses 

    - **idea: ** all update operations must require 6 digit PIN to prevent students from messing around with settings

    - [ ] import course schedules [quasar-uploader](https://quasar.dev/vue-components/uploader)
    - [ ] import student list
    - [ ] update courses' info
  - [ ] monitor lab
    - [ ] select course schedule
      - [ ] allow terminal access
      - [ ] lock terminal
    - [ ] download monitoring sheet
- [x] student dashboard

  - might not be necessary (todo consult requirements)
- delay appearance of email verification banner (look into it, [component rendering delay](https://stackoverflow.com/questions/55581316/delay-the-rendering-of-a-component-in-vue)? timeout? [lazy rendering](https://medium.com/js-dojo/lazy-rendering-in-vue-to-improve-performance-dcccd445d5f) ?)


##### BACKEND

- [ ] display the page unauthorized when user fails sign in via [whitelist rule](https://manage.auth0.com/dashboard/us/dev-y19lra5e/rules/rul_MQdoXGX0DX2limGK) 
  - [ ] [auth0-redirect](https://auth0.com/docs/authenticate/login/redirect-users-after-login) 

- [ ] auth0 management api [doc](https://auth0.com/docs/api/management/v2) [dashboard](https://manage.auth0.com/dashboard/us/dev-y19lra5e/apis/6268d29166c81f004004b213/test) [tuto](https://serversncode.com/getting-users-information-from-auth0/) 
  - [ ] SKIP PUBLIC, ORIGINAL API
- [ ] add [rule](https://manage.auth0.com/dashboard/us/dev-y19lra5e/rules/new) for setting roles to admin, teacher, and student based on some criteria that shall be consulted further
  - [ ] https://auth0.com/docs/customize/rules


##### EXPLO

- [reads](https://auth0.com/docs/authenticate/identity-providers/social-identity-providers/devkeys)

