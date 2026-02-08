# Renew for appstore

Navigate to the `/ios` folder in this repo.

Run `fastlane match nuke distribution`

Run `fastlane match appstore --username <appleid_username>`

# Other

Clearing old certificates:
```bash
fastlane match nuke <type>
```

Re-create new certificates:
```bash
fastlane match <type>
```
