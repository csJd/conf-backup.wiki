* Use English in shell: 
  ```sh
  export LC_ALL=en_US.UTF-8
  ```

* Enable key repeat in pycharm
  ```sh
  defaults delete -g ApplePressAndHoldEnabled
  defaults write com.jetbrains.pycharm ApplePressAndHoldEnabled -bool false
  ```

* Pycharm 配置文件位置，详见[此处](https://www.jetbrains.com/help/pycharm/project-and-ide-settings.html)
  * ideaVIM 失效时删除 SettingRepository 的 `vim_settings.xml` 文件可解决
