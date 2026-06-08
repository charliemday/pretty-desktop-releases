# Pretty Prompt Mac App Releases AppCast

## Description

This repository hosts the AppCast feed and release assets used to distribute updates for the Pretty Prompt macOS application. The AppCast is consumed by the application's update framework to notify users of new releases, provide release notes, and deliver signed update packages. Maintaining this repository accurately ensures that users receive secure, reliable, and timely updates through the application's built-in update mechanism.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/PrettyPrompt/pretty-prompt-appcast.git
   ```

2. Navigate to the repository directory:

   ```bash
   cd pretty-prompt-appcast
   ```

3. Ensure the required release artifacts have been generated from the macOS application build process:

   ```bash
   ls Releases/
   ```

4. Update the AppCast metadata with the latest release information:

   ```bash
   ./scripts/update-appcast.sh
   ```

5. Validate the generated AppCast before publishing:

   ```bash
   ./scripts/validate-appcast.sh
   ```

## Usage

Generate a new AppCast entry for a release:

```bash
./scripts/create-release.sh --version 1.0.0 --file PrettyPrompt.zip
```

Validate the AppCast feed:

```bash
./scripts/validate-appcast.sh
```

Preview the AppCast XML output:

```bash
cat appcast.xml
```

Publish the updated AppCast and release assets:

```bash
git add .
git commit -m "Release version 1.0.0"
git push origin main
```

## Contributing

Contributions should focus on improving the reliability, accuracy, and maintainability of the release process. Before submitting changes, verify that the AppCast remains valid and that release assets are correctly referenced. Use descriptive commit messages, document any modifications to release workflows, and open a pull request that clearly explains the purpose and impact of the proposed changes.
