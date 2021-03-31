GitHub Actions do not support debugging with ssh. There is a [workaround](https://dev.to/retyui/how-debugging-github-actions-with-ssh-273n?a=github_community). The idea is to run a script which starts ngrok proxy at port 22 and let us to connect to CI platform.
## Modify .github/workflows/ci.yml
* Add two steps after the test step you want to debug

      - name: Start SSH via Ngrok
        if: ${{ failure() }}
        run: curl -sL https://gist.githubusercontent.com/retyui/7115bb6acf151351a143ec8f96a7c561/raw/7099b9db76729dc5761da72aa8525f632d8875c9/debug-github-actions.sh | bash
        env:
          # After sign up on the https://ngrok.com/
          # You can find this token here: https://dashboard.ngrok.com/get-started/setup
          # To set secrets, follow https://docs.github.com/en/actions/reference/encrypted-secrets
          # secrets.NGROK_TOKEN is set in CI as a secret.
          NGROK_TOKEN: ${{ secrets.NGROK_TOKEN }}

          # This password you will use when authorizing via SSH. Any password can be set here
          # USER_PASS: myPass123
          # or use the one set as secret if you know it.
          USER_PASS: ${{ secrets.USER_PASS }}

      - name: Don't kill instace
        if: ${{ failure() }}
        run: sleep 1h # Prevent to killing instance after failure

## Submit a pull request
If the test you are debugging fails, check the step "Start SSH via Ngrok" and copy the command in the line

`To connect: ssh runner@...`

## Run ssh
Run the command in your term and you are connected to the CI platform. You can run tests step by step, check logs etc.