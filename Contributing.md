The contributing process is as follows.
1. Fork repository
    ```
    git clone https://github.com/NMMES/nmmes-backend.git
    cd nmmes-backend
    ```
2. Install dependencies using either `npm install` or `yarn install`
2. Make changes to source code
3. Run unit tests and add any necessary unit test. All tests should pass, pull request will not be accepted if they do not.
    ```
    npm test
    ```
    You may check test coverage by running `npm run coverage`.
5. Commit and push changes
    ```
    git add .
    git commit
    git push
    ```
6. Submit pull request