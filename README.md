# D039 四大名著知识图谱问答系统
> 完整项目收费，可联系QQ: 81040295 微信: mmdsj186011 注明从github来的，谢谢！
也可以关注我的B站： 麦麦大数据 https://space.bilibili.com/1583208775


up主B站：  **麦麦大数据**
关注B站，有好处！
编号:  D039
## 视频
[视频链接](https://www.bilibili.com/video/BV1P59iYUEy9/)
## 1 系统简介
本系统是一个基于Vue+Django构建的四大名著知识图谱问答系统，其核心功能围绕四大名著的知识图谱展示、问答和用户管理展开。主要包括：知识问答模块，通过知识图谱检索技术，支持多跳查询并显示推理路径，为用户提供准确的回答；知识图谱管理模块，基于Neo4j数据库对四大名著的知识图谱进行详细数据检索和管理；数据可视化模块，提供三元组、实体数的展示，以及系统热度、用户分析的直观可视化；词云分析模块，基于人物被问到的次数生成词云，展示问答命中情况；以及用户管理模块，包含登录与注册功能，和个人设置（允许用户修改个人信息、头像及密码），确保系统的安全性和个性化体验。
## 2 功能设计
该系统采用典型的B/S（浏览器/服务器）架构模式。用户通过浏览器访问Vue前端界面，该前端由HTML、CSS、JavaScript以及Vue.js生态系统中的Vuex（用于状态管理）、Vue Router（用于路由导航）和Echarts（用于数据可视化）等组件构建。前端通过API请求与Django后端进行数据交互，Django后端则负责业务逻辑处理，并利用Neo4j（用于知识图谱存储与管理）和MySQL数据库（用于用户信息及其他持久化数据存储）进行数据管理。此外，系统还包含数据集导入和图谱构建模块，负责将四大名著的基础数据导入并构建知识图谱，为整个系统提供数据支撑。
### 2.1系统架构图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d47a359babf44e709ec139ea49eeff2c.png)
### 2.2 功能模块图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6b4921edc24f4bf7a80390ee9755d628.png)
## 3 功能展示
### 3.1 登录 & 注册
登录界面背景是一个视频，展示和本文系统主题相匹配的内容，登录和注册界面在一个界面下，通过按钮来切换，注册界面输入用户名和密码，会检查这个用户是否存在，登录界面则要检查用户名是否存在以及用户名密码是否正确：  
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/de9117e300564d699e5030beade0eeaa.png)
### 3.2 知识图谱构造
如果通过校验，则可以进入主页，在主页是一个左侧菜单，右侧操作面板的布局，右上角是登录用户的头像和退出按钮：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/eb95ca7204594dd3963ca67346491712.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4747b97758fa4b859af53e422ae02586.png)
### 3.3 知识图谱可视化
知识图谱可视化支持搜索，以下是**三国知识图谱**：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/876cc81eabe94d2d82393073a13241ac.png)
其他的四大名著知识图谱，**西游记图谱**：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/826e69bc1bdf46668841d5b54c0c4e5d.png)
**红楼梦图谱**：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ad39a578ebdc433f811588ddaf03d4ef.png)
**水浒传图谱**：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/059fabdf57b84fd88e18e4a8bb291b34.png)
### 3.4 四大名著展示
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/efdfcfc76ba64438a69bb01bdcca1e4e.png)
点击可以查看书籍介绍：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9636c40f5fc14572b7848ddb060051c2.png)
### 3.4 智能问答
基于AC自动机算法实现的问答系统实现，可以根据知识图谱，咨询人物和人物关系具体在后面有代码介绍：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2a0ff3add08b4e8d81c9a3f7ffbcb07e.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ac426e2db6d54433a2b3050e325f0f75.png)
### 3.6 数据大屏
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e8d6799e08f34872abab1b9dff052fc0.png)
### 3.7 统计问答的词云
命中人物的词云统计：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1e3351af9de64853ab489f229fc9d658.png)
### 3.8 知识管理
可以增删改查neo4j数据库，**节点管理**：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9fb8315df2834610a200566fc8b509b8.png)
节点修改：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/236aec6af81047179dde29905057ab4a.png)
**关系管理**：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6e605f20df3f4a788203e5f4f7a73458.png)
### 3.9 个人设置
个人设置方面包含了**用户信息修改**、**密码修改**功能。
用户信息修改中可以上传头像，完成用户的头像个性化设置，也可以修改用户其他信息。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9679193dbc244b8183ced30e8ea54124.png)
修改密码需要输入用户旧密码和新密码，验证旧密码成功后，就可以完成密码修改。
## 4程序代码
### 4.1 代码说明
代码介绍：关键在于利用AC自动机的高效字符串匹配能力来快速识别用户问句中的人物，随后通过Neo4j强大的图查询能力获取人物之间的关系路径。这种结合使得系统能够在复杂的自然语言问题中找到直观的关系链，并以清晰的推理路径形式展现给用户。
### 4.2 流程图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/fe6ab69277194c52a8b15f53377b3950.png)

### 4.3 代码实例
```python
from collections import deque

# AC自动机节点定义
class ACNode:
    def __init__(self):
        self.children = {}
        self.fail = None
        self.keyword = False  # 是否为关键字（人物名）

# 构建AC自动机
class AC:
    def __init__(self, keywords):
        self.root = ACNode()
        self.keywords = keywords
        self.build_trie()
        self.build_fail()

    def build_trie(self):
        for word in self.keywords:
            node = self.root
            for char in word:
                if char not in node.children:
                    node.children[char] = ACNode()
                node = node.children[char]
            node.keyword = True

    def build_fail(self):
        queue = deque()
        self.root.fail = None
        queue.append(self.root)
        while queue:
            current_node = queue.popleft()
            for char, child in current_node.children.items():
                if current_node == self.root:
                    child.fail = self.root
                else:
                    p = current_node.fail
                    while p is not None:
                        if char in p.children:
                            child.fail = p.children[char]
                            break
                        p = p.fail
                    if p is None:
                        child.fail = self.root
                queue.append(child)

# Neo4j查询模块
class Neo4jQuery:
    def __init__(self, uri, auth):
        self.driver = GraphDatabase.driver(uri, auth=auth)

    def close(self):
        self.driver.close()

    def query_relation(self, start, end):
        with self.driver.session() as session:
            result = session.read_transaction(
                lambda tx: tx.run(
                    "MATCH p=(a:Person {name: $start})-[*]->(b:Person {name: $end}) RETURN p",
                    {"start": start, "end": end}
                )
            )
            return [record["p"] for record in result]

# 主程序
def main():
    # 1. 准备四大名著人物数据（假设已存储在列表中）
    characters = ["鲁智深", "武松", "林冲", "唐僧", "孙悟空", "猪八戒", "贾宝玉", "林黛玉"]
    
    # 2. 构建AC自动机
    ac = AC(characters)
    
    # 3. 连接Neo4j数据库
    neo4j = Neo4jQuery("bolt://localhost:7687", ("neo4j", "password"))
    
    # 4. 用户输入处理
    while True:
        question = input("请输入问题（如“鲁智深和武松的关系”）：")
        start_node = None
        end_node = None
        current = ac.root
        for char in question:
            while current != ac.root and char not in current.children:
                current = current.fail
            if char in current.children:
                current = current.children[char]
                if current.keyword:
                    end_node = current.keyword
                    start_node = question.split()[0]
                    break
            else:
                current = ac.root
        if start_node and end_node:
            result = neo4j.query_relation(start_node, end_node)
            print("推理路径：")
            for path in result:
                print(path)
        else:
            print("未识别到有效的人物关系问题。")

if __name__ == "__main__":
    main()


```
