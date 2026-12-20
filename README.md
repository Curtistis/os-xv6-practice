# 操作系统期末上机练习（xv6）

一个单文件网页练习：https://curtistis.github.io/os-xv6-practice/

- **真实编译运行**：点 **Compile & Run**（或 ⌘/Ctrl+Enter），代码会和测试程序拼成一个文件，送到 godbolt.org 上的 x86-64 gcc 13.2（Linux）编译并运行。xv6 内核题用 xv6 Makefile 的选项 `-Wall -Werror`（warning 也算 error），P1 用 `-Wall -Wextra -pthread`。测试程序用模拟的磁盘、buffer cache、inode、页表和物理内存，逐项打印 `[PASS]` / `[FAIL]`，死锁会报 TIMEOUT，段错误会报 CRASH。stackguard 是 xv6 用户程序，只用 RISC-V gcc 编译检查。
- **报错带中文解释**：gcc 的英文报错原样显示（和考场一样），下面加一句中文说明（漏分号、`->` 和 `.`、强转、未使用变量、优先级等）。报错位置可以点击跳转，编辑器里有红色波浪线。
- **编辑器**：括号和引号自动配对，回车自动缩进，打字时自动补全（Tab 接受），⌘/Ctrl+/ 注释，⌘/Ctrl+D 复制本行，⌘/Ctrl+⌫ 删除本行，Alt+Shift+↑↓ 移动行，⌘/Ctrl+Alt+L 整理缩进，⌘/Ctrl+F 查找，代码折叠。
- **英文题面**（考试是全英文），中文题面可以展开；提示、参考答案和解析是中文。
- **考试模式**：只留编译运行，隐藏提示、答案、关键点检查和中文题面。
- **练习题（30 道）** 覆盖四个 project；**找错快问（22 道）** 专练 C 语言常错点。

编译需要联网（godbolt.org）；在 claude.ai 里打开时页面不能联网，请用上面的 GitHub Pages 链接。也可以点 **Copy full source**，把完整源文件拿到本机 Linux / WSL 里按显示的命令编译。

写的代码和进度只保存在你自己的浏览器里（localStorage）。
