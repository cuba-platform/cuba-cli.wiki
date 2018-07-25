This section describes how to install and run cuba-cli.

Download the archive with cuba-cli build for your operation system and follow the instructions below.

### Windows

1. Unpack the `cuba-cli-1.0-SNAPSHOT-windows.zip` archive 

2. Add the path to the `cuba-cli-1.0-SNAPSHOT` folder to the `PATH` variable:

 _System > Advanced System Settings > Advanced > Environment Variables > Path > Edit_

3. Open a terminal and run the `cuba-cli` command to start cuba-cli

### Linux

1. Unpack the `cuba-cli-1.0.0-linux.tar.gz` archive
```
tar -xf cuba-cli-1.0.0-linux.tar.gz -C ~/
cd ~/cuba-cli-1.0.0
```

2. Create local ~/.haulmont/bin folder if not exists
```
> mkdir -p ~/.haulmont/bin
```

4. Add the path to the `~/.haulmont/bin/` folder to the `PATH` variable and to your `~/.bashrc` file:
```
> nano ~/.bashrc
```
Add to the end of file:
```
PATH="$PATH:/home/$USER/.haulmont/bin/"
```

In order to update automatically the path for the remainder of the session, run:
```
> source ~/.bashrc
```

5. Add symlink to the cuba-cli
```
> ln -sf ~/cuba-cli-1.0.0/cuba-cli ~/.haulmont/bin/cuba-cli
```

6. Open a terminal and run the `cuba-cli` command to start cuba-cli

Now you can use `cuba-cli` from any directory.

### macOS

1. Unpack the `cuba-cli-1.0-SNAPSHOT-macos.zip` archive

2. Add the path to the `cuba-cli-1.0-SNAPSHOT` folder to the `PATH` variable and to your `~/.bash_profile` file:

`export PATH=$PATH:/path/to/dir`

3. Reopen a terminal to apply the changes and run the `cuba-cli` command to start cuba-cli