If you want to configure scholars archive to use CAS, first you must copy over the local_env.example.yml to simply local_env.example.yml. 
```
mv config/local_env.example.yml config/local_env.yml
```
This will cause the application to notice that you have local environment variables that are accessible.

Next what you will want to do is add the CAS urls for OSU to `SCHOLARSARCHIVE_CAS_BASE_URL` and `SCHOLARSARCHIVE_CAS_VALIDATE_URL` These urls are `'https://login.oregonstate.edu/cas'` and `'https://login.oregonstate.edu/cas/samlValidate'` respectively. Next you will want to comment every other local env configuration variable out in the file. This will then enable CAS into your system and it should be ready to roll.