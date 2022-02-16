# General

## Roles in the system
For each [deployment](https://github.com/impfen/kubernetes/wiki#policy-for-deployments)
there are three roles, for each role the is an app: 
- [`user`](https://github.com/impfen/apps-inoeg/tree/main/apps/user) (to book appointments, freely available)
- [`provider`](https://github.com/impfen/apps-inoeg/tree/main/apps/provider) (to offer appointments, has to register, has to download login information from the platform, and has to be verified by the [`mediator`](https://github.com/impfen/apps-inoeg/tree/main/apps/mediator))
- [`mediator`](https://github.com/impfen/apps-inoeg/tree/main/apps/mediator) (to verify providers, login details are not distributed via platform but alternate route, [download test-credentials](https://raw.githubusercontent.com/impfen/kubernetes/main/settings/dev/secret-mediator-keys))

## Basic usage
Envisioned process _(links are for test instance)_:
1. A vaccination site registers on the platform [register as vaccination site](https://provider.test.impfterm.in)
2. A [mediator](https://mediator.test.impfterm.in) 
    1. logs in, using the [test-credentials](https://raw.githubusercontent.com/impfen/kubernetes/main/settings/dev/secret-mediator-keys) 
    1. confirms vaccination site[s]
3. A confirmed [vaccination site](https://provider.test.impfterm.in) then adds appointments (only possible for confirmed vaccination sites)
4. [users](https://test.impfterm.in) 
    1. can find vaccination appointments according to medical recommendations
    1. book an appointment
5. the [vaccination site](https://provider.test.impfterm.in) can [see in the schedule](https://provider.test.impfterm.in/schedule), that the appointment is booked

## Additional scenarios
### Cancel appointments
- [users](https://test.impfterm.in) can cancel appointments [this should be visible as "free" appointment from [vaccination site](https://provider.test.impfterm.in) view]
- [vaccination sites](https://provider.test.impfterm.in) can cancel appointments, [users](https://test.impfterm.in) should see this

### Change (contact) details of vaccination sites
- vaccination sites can [change their details](https://provider.dev-cd.impfterm.in/account/edit) (contact data etc).
- the new data has to be confirmed by a [mediator](https://mediator.test.impfterm.in) before th is shown to the [users](https://test.impfterm.in).

# Info about instances

For each role (mediator, provider, user) there are 3 instances: `dev-cd`, `test` and `demo`.
These are listed below.

## Mediator
This is the role that verifies providers when they register on the platform.
- https://mediator.dev-cd.impfterm.in
- https://mediator.test.impfterm.in
- https://mediator.demo.impfterm.in

### Log in as mediator
To log in as mediator in the testing/development environments 
1. Download the [`secret-mediator-keys.txt` containing the key material for testing](https://raw.githubusercontent.com/impfen/kubernetes/main/settings/dev/secret-mediator-keys). (this is static and the same for all 3 instances)
1. Go to the mediator-app from the deployment of your choice. (see above, `https://mediator...`)
1. Click the button to upload the file you just downloaded.
1. Now you can confirm the providers from the respective deployment.

### Mediators can (at least)
- log in
- log out
- confirm newly registered vaccination sites
- confirm change of vaccination site details


## Provider 
This is the role for vaccination sites, that offer appointments.
- https://provider.dev-cd.impfterm.in
- https://provider.test.impfterm.in
- https://provider.demo.impfterm.in

When you create a provider for testing, it needs to be verified (with the mediator-app, [see above](#mediator--verify-providers))

### Providers can (at least)
- register
- log in (using keys and code)
- log out
- download their keys (and copy their code)
- change their contact details
- add appointments (after they have been confirmed by the [mediator](#mediator--verify-providers)
   - add single appointments
   - add appointments batch wise (appointment series)
- cancel appointments
   - cancel single appointments
   - cancel appointments batch wise (appointment series)
- look at booked appointments and see the user's booking code

## User 
This is the role for persons looking for a vaccination appointment.
- https://dev-cd.impfterm.in
- https://test.impfterm.in
- https://demo.impfterm.in

### Users can (at least)
- fill out a short questionnaire so they see appointments according to current recommendations.
- select and book an appointment
- cancel an appointment, it is automatically available again
- see the appointment details of their booked appointment, as long as they don't log out actively
- see a notice that their appointment has been canceled in the appointment details, if the vaccination site cancels their appointment
- "log out" (remove data from local storage)
- "log in" again with a code (download and decrypt appointment data in local storage)

