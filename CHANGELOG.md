<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# DmsToolsPlugin Changelog
## [1.3.9]
### Changed
- 升级版本
- Change since/until build to `254-261.*` (2024.3 - 2025.4)
-
-
## [1.3.8]
### Changed
- 升级版本
- Change since/until build to `243-254.*` (2024.3 - 2025.4)
- 
- 
## [1.3.7]
### Changed
- 升级版本
- Update `platformVersion` to `2024.3` for compatibility with Apple M1
- Change since/until build to `243-252.*` (2024.3 - 2025.2)
- Upgrade Gradle Wrapper to `8.2.1`
- Dependencies - upgrade `org.jetbrains.intellij` to `1.13.3`
- Dependencies (GitHub Actions) - upgrade `JetBrains/qodana-action` to `4.2.5`
- 
- set JAVA_HOME=D:\jdk17
- 
- # 清缓存
- C:\Users\Administrator\.gradle
- D:\gradle-8.6\caches
- 
- # 命令
- cd F:\Ebook\IDEA\DmsToolsPlugin
- gradlew -v
- gradlew build --stacktrace --refresh-dependencies
- 
- # 启动插件开发环境
- gradlew runIde
- # 构建最终 jar 包
- gradlew build
- 
- # 查看废弃功能警告（用于排查未来兼容性问题）
- gradlew build --warning-mode all
- # 查看构建出的 .class 文件版本
- javap -v build/classes/java/main/cn/bugstack/guide/idea/plugin/action/DmsCpToolAction.class | grep "major version"

## [1.3.6]
### Changed
- 升级版本

## [1.3.5]
### Changed
- 升级版本

## [1.3.4]
### Changed
- 升级版本

## [1.3.1]
### Changed
- 添加了多项目选择

## [1.3.0]
### Changed
- Update `platformVersion` to `2021.1.3` for compatibility with Apple M1
- Change since/until build to `211-213.*` (2021.1 - 2021.3)
- Upgrade Gradle Wrapper to `7.4`
- Dependencies - upgrade `org.jetbrains.intellij` to `1.4.0`
- Dependencies (GitHub Actions) - upgrade `JetBrains/qodana-action` to `4.2.5`

## [1.2.0]
### Added
- Initial project scaffold
- GitHub Actions to automate testing and deployment
- Kotlin support
