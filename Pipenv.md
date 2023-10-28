以下是使用pipenv的简易入门向导：

安装pipenv：首先，确保已经安装了Python和pip。然后，在命令行中运行以下命令来安装pipenv：
复制
pip install pipenv
创建项目目录并进入：在适当的位置创建一个新的项目目录，并进入该目录：
复制
mkdir my_project
cd my_project
初始化虚拟环境并安装依赖：在项目目录中运行以下命令，使用pipenv初始化虚拟环境并安装项目的依赖：
复制
pipenv install
这将创建一个新的虚拟环境，并在当前目录下生成Pipfile和Pipfile.lock文件。

激活虚拟环境：运行以下命令来激活虚拟环境：
复制
pipenv shell
这将进入虚拟环境，你会注意到命令行的前缀会变成类似于(my_project) $的形式，表示你已经在虚拟环境中。

安装包：在虚拟环境中，可以使用pipenv安装所需的包。例如，运行以下命令来安装一个包：
复制
pipenv install requests
这将安装requests包并将其记录在Pipfile和Pipfile.lock文件中。

运行Python脚本：在激活的虚拟环境中，可以运行Python脚本。例如，创建一个名为main.py的文件，其中包含以下代码：
python
复制
import requests

response = requests.get("https://www.example.com")
print(response.text)
然后，在命令行中运行以下命令来运行脚本：

复制
python main.py
退出虚拟环境：当你完成项目开发或者不再需要虚拟环境时，可以使用以下命令退出虚拟环境：
awk
复制
exit
这将退出虚拟环境并返回到系统的默认Python环境。

这是一个简单的pipenv入门向导，帮助你开始在项目中使用pipenv进行虚拟环境和包依赖管理。你可以根据自己的项目需求进一步探索pipenv的更多功能和命令。