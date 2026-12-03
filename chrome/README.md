# Chrome

[⬅︎ 返回上层](../#chrome)

## TOC

<!-- MarkdownTOC GFM -->

- [其他](#其他)
- [Chrome 主题](#chrome-主题)
- [Chrome 插件](#chrome-插件)
- [油猴脚本](#油猴脚本)

<!-- /MarkdownTOC -->

## 其他

- [chrome 自带网页截屏命令](https://www.zhihu.com/question/20075570/answer/206335744)
- [chrome-cli](https://github.com/prasmussen/chrome-cli): chrome 命令行工具
- [Get CRX](https://chromewebstore.google.com/detail/get-crx/dijpllakibenlejkbajahncialkbdkjc): Get source .crx extension file of any Chrome extension
  - https://crxextractor.com/

## Chrome 主题

- [Robot Theme, inspired by Android™](https://chromewebstore.google.com/detail/robot-theme-inspired-by-a/oeljdmeofcikjblcoehpmdnooimalbmj): 我用了 5 年
- [Material Redesign Dark Theme](https://chromewebstore.google.com/detail/material-redesign-dark-th/eakhnambppkkcdaefeaipbfhiaaifmli): 纯色暗系

## Chrome 插件

- [ZeroOmega](https://chromewebstore.google.com/detail/proxy-switchyomega-3-zero/pfnededegaaopdmhkdmcofjmoldfiped): 浏览器内的代理工具。[源码](https://github.com/zero-peak/ZeroOmega)
  - [SwitchyOmega-Whitelist](https://github.com/entr0pia/SwitchyOmega-Whitelist): 白名单规则。默认流量走代理，匹配规则的直连。
- [Tampermonkey](https://github.com/Tampermonkey/tampermonkey): 开源版油猴。开源前端脚本管理器。
- [漫步 Unsplash](https://chromewebstore.google.com/detail/%E6%BC%AB%E6%AD%A5-unsplash/jdjjjnfdkhpdppedhjgdcecmmcmklopm): 新标签页壁纸。太美了。但是免费版有限制，经我研究可破解。神秘代码 `chrome.storage.sync.set({isPaid: true})`。
- [Tabby Cat](https://chromewebstore.google.com/detail/tabby-cat/mefhakmgclhhfbdadeojlkbllmecialg): 新标签页壁纸，很多猫
- [vimium](https://github.com/philc/vimium): vim 风格操作浏览器
- [Requestly](https://requestly.com/): 拦截修改 HTTP 请求，非常灵活好用！
- [Free Download Manager](https://chromewebstore.google.com/detail/free-download-manager/ahmpjcflkgiildlgicmcieglgoilbfdp): 下载管理器。这是 FDM 浏览器插件。需要本地安装 FDM。
- [JavaScript Errors Notifier](https://chromewebstore.google.com/detail/javascript-errors-notifie/lplhclpeegjedapdliokcacmphgcnlnd): [源码](https://github.com/coinzdude/javascript-errors-notifier/)
- [JSONView](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc)
- [Isometric Contributions](https://chrome.google.com/webstore/detail/isometric-contributions/mjoedlfflcchnleknnceiplgaeoegien)
- [rikaikun](https://chromewebstore.google.com/detail/rikaikun/jipdnfibhldikgcjhfnomkfpcebammhp): 日语翻译工具
- [RSS Subscription Extension](https://chrome.google.com/webstore/detail/rss-subscription-extensio/nlbjncdgjeocebhnmkbbbdekmmmcbfjd)
- [Session Buddy](https://chrome.google.com/webstore/detail/session-buddy/edacconmaakjimmfgnblocblbcdcpbko): 手动或定时暂存所有标签页，很有用
- [Close All Tabs](https://chrome.google.com/webstore/detail/jcokdfogijmigonkhckmhldgofjmfdak): 一键关闭所有标签页
- [The Marvellous Suspender](https://chromewebstore.google.com/detail/noogafoofpebimajpfpamcfhoaifemoa): 定时释放页面内存，拯救你的内存被 Chrome 吃光。[源码](https://github.com/gioxx/MarvellousSuspender)
  - Fork 自 [The Great Suspender](https://github.com/deanoemcke/thegreatsuspender)，因为[这个原因](https://github.com/greatsuspender/thegreatsuspender/issues/1263)，TGS 有安全问题被 Google 封禁了。
- [show-remote-ip](https://chromewebstore.google.com/detail/show-remote-ip/abbfelabgbandnfajkpfdlljcehfgdng): 显示当前访问网页的服务器 IP，支持多语言与浮窗位置切换。
- [Cookie Editor](https://chromewebstore.google.com/detail/cookie-editor/ookdjilphngeeeghgngjabigmpepanpl): Cookie 编辑器
- [Wikiwand](https://chrome.google.com/webstore/detail/wikiwand-wikipedia-modern/emffkefkbkpkgpdeeooapgaicgmcbolj): 自动将 Wikipedia 的链接跳转到 Wikiwand
- [Modern for Hacker News](https://chromewebstore.google.com/detail/modern-for-hacker-news/dabkegjlekdcmefifaolmdhnhdcplklo): 美化 Hacker News 的界面，交互体验做得非常棒，支持亮/暗色系。
- [uBlock](https://github.com/gorhill/uBlock): 开源的。跟 AdBlock 功能类似。AdBlock 会允许部分广告。uBlock 会阻止所有广告。不支持全局的过滤统计。
- [AdBlock](http://getadblock.com/): 闭源的。广告屏蔽插件。AdBlock 会和知乎首页起冲突。支持过滤统计。
- [FireShot](https://chrome.google.com/webstore/detail/take-webpage-screenshots/mcbpblocgmgfnpjjppndjkmgjaogfceg): 截图插件。支持捕捉整个页面或者选定 DOM。支持导出 PDF。
- [MinerBlock](https://github.com/xd4rker/MinerBlock): 如果网页中藏有挖矿脚本，它会提示你
- [Wayback Machine](https://chrome.google.com/webstore/detail/wayback-machine/fpnmgdkabkmnadcjpehmlllkndpkmiak): 半永久存档页面
- [omni](https://github.com/alyssaxuu/omni): all-in-one Launch Bar
- [2captcha](https://2captcha.com/): 反验证码插件
- [Image Saver App/Image Downloader](https://chromewebstore.google.com/detail/image-downloader-picture/cbnhnlbagkabdnaoedjdfpbfmkcofbcl)
- [reddit-enhancement-suite](https://chromewebstore.google.com/detail/kbmfpngjjgdllneeigpgjifpgocmfgmb): reddit 增强插件
- [medium-unlock](https://chromewebstore.google.com/detail/medium-unlock/babnnfmbjokkeieobamoifmeapbbfhje): 解锁 medium 付费内容，需要点击 icon 跳转，或者在设置里打开 auto open 选项
- [Stylebot](https://github.com/ankit/stylebot): 自定义网页样式，所见即所得，并且持久化保存自定义样式。
  - [Stylish](https://chrome.google.com/webstore/detail/stylish-custom-themes-for/fjnbnpbmkenffdnngjfgmeleoegfcffe): 不要用，有黑历史。
- [Pauan/AutoScroll](https://chrome.google.com/webstore/detail/autoscroll/occjjkgifpmdgodlplnacmkejpdionan/): 自动滚屏，简单好用。缺点是有些链接没法点击。
- [Volume Master](https://chromewebstore.google.com/detail/volume-master-%E9%9F%B3%E9%87%8F%E6%8E%A7%E5%88%B6%E5%99%A8/jghecgabfgfdldnmbfkhmffcabddioke): 给每个网页单独调整音量，音量范围 0-600%。
- [Cleaner - history & cache clean](https://chromewebstore.google.com/detail/pooaemmkohlphkekccfajnbcokjlbehk): 自动清理历史记录
- [沉浸式翻译](https://github.com/immersive-translate/immersive-translate): 浏览器插件，开源免费，体验很好。
- [WebRTC Control](https://chromewebstore.google.com/detail/webrtc-control/fjkmabmdepjfammlpliljpnbhleegehm?hl=zh-CN&utm_source=ext_sidebar): 防止 WebRTC 泄露本机 IP。可以手动控制开关，默认开启保护。
  - 注意：不要用 google 的 [WebRTC Network Limiter](https://chromewebstore.google.com/detail/WebRTC%20Network%20Limiter/npeicpdbkakmehahjeeohfdhnlpdklia)，没有用。
- [允许复制+](https://chromewebstore.google.com/detail/%E5%85%81%E8%AE%B8%E5%A4%8D%E5%88%B6-+/ajhbdcgfhlhhmocddefknj): 超级复制
- [HN Special](https://chromewebstore.google.com/detail/hn-special-an-addition-to/cchaceegbflphbdpfocjalgjhjoahiia): An addition to Hacker News
- [minerBlock](https://chromewebstore.google.com/detail/minerblock/emikbbbebcdfohonlaifafnoanocnebl): block browser-based cryptocurrency miners all over the web.
- [Sourcegraph](https://chromewebstore.google.com/detail/sourcegraph/dgjhfomjieaadpoljlnidmbgkdffpack): Adds code intelligence to GitHub, GitLab, and other hosts: hovers, definitions, references. For 20+ languages.
- [Web Highlights - PDF & Web Highlighter](https://chromewebstore.google.com/detail/web-highlights-pdf-web-hi/hldjnlbobkdkghfidgoecgmklcemanhm)
- [Extension Source Downloader](https://chromewebstore.google.com/detail/extension-source-download/dlbdalfhhfecaekoakmanjflmdhmgpea): 下载 Chrome 插件的 zip 文档，方便查看或修改插件代码
- [Dark Reader](https://darkreader.org/): 暗黑模式。功能丰富。提供 Chrome/Firefox/Safari/Edge 插件。
- [Spoof Me](https://chromewebstore.google.com/detail/spoof-me/onbjkmhileedchimkcmieeiomipdljki): 一键切换浏览器的 User-Agent、语言、时区、屏幕等信息，模拟其他国家/设备的用户来测试网站。内置预设，免费，无需注册。也有 [Firefox 版](https://addons.mozilla.org/zh-CN/firefox/addon/spoof-me/)。**注意：Chameleon（变色龙）模式下，会发送本机 IP 到公共 IP 地理定位服务。详见[这里](https://github.com/adoyle-h/my-development-tools/pull/70)**

## 油猴脚本

- https://greasyfork.org/ : 油猴脚本托管平台
- https://sleazyfork.org/ : greasyfork 的子站，区别是这里存放成人网站相关脚本
- [空格之神](https://greasyfork.org/zh-CN/scripts/506220-%E7%A9%BA%E6%A0%BC%E4%B9%8B%E7%A5%9E): 中英文之间自动加空格。
- [CSDNGreener](https://greasyfork.org/zh-CN/scripts/378351-csdngreener-csdn%E5%B9%BF%E5%91%8A%E5%AE%8C%E5%85%A8%E8%BF%87%E6%BB%A4-%E5%85%8D%E7%99%BB%E5%BD%95-%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%92%E7%89%88-%E6%9C%80%E5%BC%BA%E8%80%81%E7%89%8C%E8%84%9A%E6%9C%AC-%E6%8C%81%E7%BB%AD%E6%9B%B4%E6%96%B0): CSDN 广告过滤、免登录、个性化排版
- [elecfans 电子发烧网阅读全文](https://greasyfork.org/zh-CN/scripts/404813-elecfans%E7%94%B5%E5%AD%90%E5%8F%91%E7%83%A7%E7%BD%91%E9%98%85%E8%AF%BB%E5%85%A8%E6%96%87%E4%BC%98%E5%8C%96)
- [护眼模式](https://greasyfork.org/zh-CN/scripts/426377-%E6%8A%A4%E7%9C%BC%E6%A8%A1%E5%BC%8F): 全网通用护眼模式，有配置选项，功能丰富
- [ComicRead](https://sleazyfork.org/en/scripts/374903-comicread): 看漫画
