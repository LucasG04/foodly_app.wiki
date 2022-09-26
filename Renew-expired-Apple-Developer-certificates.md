Clearing old certificates:
```bash
fastlane match nuke <type>
```

Re-create new certificates:
```bash
fastlane match <type>
```

Example with certificate type "distribution":
```bash
fastlane match nuke distribution
fastlane match distribution
```