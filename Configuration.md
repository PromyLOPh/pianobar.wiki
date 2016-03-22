## Configuration

The configuration file for pianobar is stored in `~/.config/pianobar/config`, you can find a commented template/example file in the [contrib](https://github.com/PromyLOPh/pianobar/blob/master/contrib/config-example) folder.

The basic configuration to get started with pianobar is your user name and password.

    # User
    user = your@user.name
    
    password = password
    # or
    #password_command = gpg --decrypt ~/password

    # Proxy (for those who are not living in the USA)
    #control_proxy = http://127.0.0.1:9090/