This script creates a symlink to `workflowy` and keeps it in sync even after a version update.

```bash
#!/bin/bash

APP_DIR=~
APP_NAME=workflowy

# create symlink to the latest version
sudo ln -sf $APP_DIR/`ls $APP_DIR | grep -i ${APP_NAME}-` /usr/local/bin/$APP_NAME
```
