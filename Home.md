# Install Ansible Using Homebrew on MacOS 10.13.x High Sierra

1. Install XCode Command Line Tools first
`xcode-select --install`
or use package from:
[Apple Developer](https://download.developer.apple.com/Developer_Tools/Command_Line_Tools_macOS_10.13_for_Xcode_10.1/Command_Line_Tools_macOS_10.13_for_Xcode_10.1.dmg)

2. Install Homebrew
`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

3. Install Rust 1.50 (it's the only version which compiles on 10.13 without any additional steps)

3.1. Launch formula editor

`brew edit rust`

3.2. Replace all content with the following snapshot:

[rust.rb](https://raw.githubusercontent.com/Homebrew/homebrew-core/fdeb63c2b4ca98d17eb79b737c3be8aa42c00fc1/Formula/rust.rb)

3.3. Save and launch installation as usual

`brew install ansible`

