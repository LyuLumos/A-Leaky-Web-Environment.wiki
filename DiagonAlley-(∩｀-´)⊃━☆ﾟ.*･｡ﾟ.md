![logo](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/logo.png)

### 0x00 - 编辑日志

|   时间   |   版本号   |   编辑者   |   编辑明细   |
| ---- | ---- | ---- | ---- |
|   2021-7-25   |   v1.0   |   idchannov   |   初稿   |
|   -   |   -   |   -   |   -   |

### 0x01 - 术语与定义

- **电商系统**

    电子商务系统。广义上讲，电子商务系统是商务活动中各参与方和支持企业进行交易活动的电子技术手段的集合；狭义上讲，电子商务系统是指企业、消费者、银行、政府等在 Internet 和其他网络的基础上，以实现企业电子商务活动的目标，满足企业生产、销售、服务等生产和管理的需要，支持企业的对外业务协作，从运作、管理和决策等层次全面提高企业信息化水平，为企业提供具备商业智能的计算机网络系统；在本文档中，电子商务系统指本队所开发的基于电子商务应用场景的漏洞环境，即 ***DiagonAlley***。

- **商品**

    用于交换的劳动产品，在本文档中指 ***DiagonAlley*** 的交易对象。

### 0x02 - DiagonAlley 开发背景

得益于互联网技术的飞速发展，麻瓜世界中商品的交易变得十分高效而便捷。为了防止 COVID-19 在魔法世界中的扩大传播并且降低未成年巫师在对角巷中走丢及被黑巫师诱拐事件的发生频率，魔法部特委托在麻瓜世界研修互联网技术的特派巫师 <span style="color:blue;font-family:HGHUATI_CNKI">*Ravenclaw* - LyuLumos</span> 和 <span style="color:green;font-family:HGHUATI_CNKI">*Slytherin* - idchannov</span> 开发 ***DiagonAlley*** 电商交易门户，满足巫师们的购物需求。

### 0x03 - 关于 DiagonAlley

- **安装及运行**

    - From Source Code

        ```
        $ git clone https://github.com/LyuLumos/A-Leaky-Web-Environment.git
        $ cd DiagonAlley
        $ pip install -r requirements.txt
        $ flask run
        ```

    - From Docker

        ```
        $ docker pull registry.cn-hangzhou.aliyuncs.com/lyulumos/diagonalley:0.1
        $ docker run -it --rm -p 80:80 registry.cn-hangzhou.aliyuncs.com/lyulumos/diagonalley:0.1
        ```

- **系统角色**

    - 巫师：

        - Authorized：在魔法部注册登记、并且拥有统一分配的 `(WIZARD_ACCOUNT, PASSWORD)` 的巫师，可以浏览 ***DiagonAlley*** 的所有页面并且购买商品

        - Unauthorized：未在魔法部注册登记、无统一分配的 `(WIZARD_ACCOUNT, PASSWORD)` 的巫师，无法访问 ***DiagonAlley*** 并且购买魔法物品

    - 麻瓜：***DiagonAlley*** 禁止麻瓜访问，但仍有许多精通互联网攻击技术的麻瓜可以绕过网站的鉴权机制购买魔法物品😡

    ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/use-case-diagram.PNG)

- **前端界面设计**

    - 登陆界面

        ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/login-start.PNG)
        
        ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/login-start-tab.PNG)
        
        ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/login-account.PNG)

    - 商城界面

        - 导航栏与商品展示界面

            ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/main-page.PNG)

        - 页脚
            
            ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/main-page-footer.PNG)


    - 购物车界面

        - 购物车非空

            ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/shopping-cart.PNG)

        - 购物车空

            ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/shopping-cart-empty.PNG)

    - 商品抢购界面

        ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/final-buy-tab.PNG)

        ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/final-buy-product.PNG)

    - FLAG 界面

        ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/flag.PNG)

    - 错误界面

        ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/error-page.PNG)

- **后端功能实现**

    - 数据库设计：基于SQLite

        ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/DatabaseER.png)

    - 攻击路线设计

        ![img](https://github.com/LyuLumos/A-Leaky-Web-Environment/blob/main/doc_img/attack-path.PNG)

        - 登陆绕过

            ```
            # [core code] app.py
            cur = conn.cursor()
            cur.execute("select * from user where email={email} and passwd= '{passwd}'"
                    .format(email=em, passwd=pas))
            ans = cur.fetchall()
            ```

            |   攻击方式    | 是否可行 |
            | :-----------: | :------: |
            |   手动注入    |     ✔     |
            |    sqlmap     |     ✔     |
            |     CSRF      |     ❌     |
            |   dirsearch   |     ❌     |
            | Session 伪造  |     ❌     |
            | SSTI 获取密钥 |     ❌     |



        - Session 伪造提权

            ```
            # [core code] layout.html
            {% if session['auth']==1 %}
            <li><a href="/finalpro">抢购商品</a></li>
            {%endif%}
            ```

            |   密钥获取方式    | 是否可行 |
            | :-----------: | :------: |
            |   strings解密「活点地图」    |     ✔     |
            |    PixelJihad解密「入学通知书」     |     ✔     |
            |     SSTI      |     ❌     |

        - 请求参数篡改

            ```
            # [core code] app.py
            ans = request.args.get('Time') if request.args.get('Time') else "0"
            if int(ans) < int('1640966400'): # 2022.1.1 00:00:00
                return render_template('lost.html')
            else:
                return render_template('flag.html')
            ```

            |   攻击方式    | 是否可行 |
            | :-----------: | :------: |
            |   URL参数更改    |     ✔     |
            |    BurpSuite请求拦截     |     ✔     |
