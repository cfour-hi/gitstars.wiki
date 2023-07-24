## Fork 项目

![image](https://github.com/cfour-hi/gitstars/assets/8335856/2550b86b-8469-45d0-9b4e-d8f91cc680d1)

## 创建 Github OAuth App

进入 Settings - Developer Settings - OAuth Apps。

![No OAuth apeieation](https://github.com/cfour-hi/gitstars/assets/8335856/889537d1-ae6b-481a-b054-8802df9182e1)

点击 Register a new application 按钮创建 App。

![Register a new OAuth application](https://github.com/cfour-hi/gitstars/assets/8335856/64f37cca-6055-4d67-8a81-84159d1a9f8a)

先想好 Vercel 项目名称，上图的项目名称是 gitstars-cfour-hi，最终 Vercel Project 访问地址就是 [https://gitstars-cfour-hi.vercel.app](https://gitstars-cfour-hi.vercel.app)。

在 Homepage URL 和 Authorization callback URL 填写访问地址。 

创建完成后，会打开 App 设置页。

![Mivarxed](https://github.com/cfour-hi/gitstars/assets/8335856/6de209af-663a-4231-8069-54ce65995f71)

App 设置页会显示 Client ID，后续会添加到 Vercel Project 环境变量。

点击 Generate a new client secret 按钮，新增密钥。

![Qitstars](https://github.com/cfour-hi/gitstars/assets/8335856/64a87538-8754-4063-bf94-d17296afb370)

注意，密钥只会展示一次，所以请务必保存好。

同样，密钥后续也会添加到 Vercel Project 环境变量。

## 创建 Vercel Project

![Let's build something new](https://github.com/cfour-hi/gitstars/assets/8335856/680c557e-5936-4038-9eb2-9ad651c7ba7a)

添加 Github Account 之后会展示所有 Github Repositories。

找到 gitstars，点击 Import 按钮进入 Configure Project 页。

![Configure Project](https://github.com/cfour-hi/gitstars/assets/8335856/35feb006-61ff-4ea7-9cb6-184e475be143)

Project Name 填写之前想好的 Vercel 项目名称。

添加两个环境变量：

1. VITE_GITSTARS_CLIENT_ID
2. VITE_GITSTARS_CLIENT_SECRET

配置完成，点击底部 Deploy 按钮开始部署。

稍等片刻，部署成功会出现如下内容。

![Congratulations!](https://github.com/cfour-hi/gitstars/assets/8335856/cd930692-dccf-4286-8c5c-c35c316c21f1)

点击右上角 Continue to Dashboard 按钮进入 Vercel Project 详情页。

<img width="632" alt="gitstars-cfour-hi" src="https://github.com/cfour-hi/gitstars/assets/8335856/f659cf91-eeaa-4c11-9661-69c08e37f386">

打开 [https://gitstars-cfour-hi.vercel.app](https://gitstars-cfour-hi.vercel.app)

<img width="1552" alt="Pasted Graphic 22" src="https://github.com/cfour-hi/gitstars/assets/8335856/e015b9cb-08f5-4594-8c2f-ffc61ad50409">

Enjoy～ 🍻