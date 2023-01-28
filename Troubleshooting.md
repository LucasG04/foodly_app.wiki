## CocoaPods Issues
1. Run `flutter clean`
2. Run `flutter pub get`
2. *Mac with intel chip*
    1. go to ios folder through terminal and do `pod repo update`
    2. `pod update` (on error try: `pod install`)
3. *Mac with M1 chip*
    1. go to ios folder through terminal and do `arch -x86_64 pod repo update`
    2. `arch -x86_64 pod update` (on error try: `arch -x86_64 pod install`)