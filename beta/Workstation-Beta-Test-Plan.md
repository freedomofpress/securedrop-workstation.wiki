# SecureDrop Workstation test scenarios

## Qubes scenarios

## Updater scenarios

## Client scenarios

### Scenario: Online mode

Prerequisites:

- server is available and contains source test data
- access to sd-gpg keyring has not been previously granted
- client data directory is empty

#### Login

- [ ] when application is started, login window is displayed
- [ ] show/hide password functionality works
- [ ] incorrect password cannot log in
- [ ] invalid 2FA token cannot log in
- [ ] 2FA immediate reuse cannot log in
- [ ] valid credentials and 2FA can log in

#### Sources

- after valid login:
  - [ ] source data is downloaded and source list is populated
  - [ ] user is prompted for GPG key access
  - [ ] submissions and replies are decrypted
- when a source is selectd in source list:
  - [ ] message panel is populated with source conversation 
  - [ ] a source message containing HTML is displayed as unformatted text
  - [ ] source submissions have an active **Download** button
  - [ ] source submission compressed file size is displayed accurately

#### Replies

- when a source is selected in the source list:
  - [ ] a reply can be added to the conversations
  - [ ] a reply containing HTML is displayed as unformatted text
  - [ ] two replies added immediately after each other are ordered correctly
 
#### Submissions

##### Preview

##### Export

##### Print

### Scenario: Offline mode without existing data

### Offline with data

