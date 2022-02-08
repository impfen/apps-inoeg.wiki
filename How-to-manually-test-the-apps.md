# How to manually test the apps

For each [deployment](https://github.com/impfen/kubernetes/wiki#policy-for-deployments)
there are three apps: 
- `user` (to book appointments)
- `provider` (to offer appointments)
- `mediator` (to verify providers)

## User (book appointments)
Can be found here
- https://dev-cd.impfterm.in
- https://test.impfterm.in
- https://demo.impfterm.in

## Provider (offer appointments)
- https://provider.dev-cd.impfterm.in
- https://provider.test.impfterm.in
- https://provider.demo.impfterm.in

When you create a provider for testing, it needs to be verified (with the mediator-app, see below)

## Mediator  (verify providers)
- https://mediator.dev-cd.impfterm.in
- https://mediator.test.impfterm.in
- https://mediator.demo.impfterm.in

### Log in as mediator
To log in as mediator, 
1. Download the [`secret-mediator-keys.txt` containing the key material for testing](https://raw.githubusercontent.com/impfen/kubernetes/main/settings/dev/secret-mediator-keys).
1. Go to the mediator-app from the deployment of your choice. (see above, `https://mediator...`)
1. Click the button to upload the file you just downloaded.
1. Now you can confirm the providers from the respective deployment.