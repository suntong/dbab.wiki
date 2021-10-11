
### Synopsis

There are cases when an intermediate method is necessary between 

- the [automatic-blocking via `/usr/sbin/dbab-get-list`](https://github.com/suntong/dbab/wiki/Dbab-From-Start-To-Finish#configure-dbab) and 
- the [manual-blocking via `/usr/sbin/dbab-add-list`](https://github.com/suntong/dbab/wiki/Dbab-From-Start-To-Finish#faq-how-to-blacklist-those-bad-sites)

like the case of:

https://www.google.com/search?q=C语言二进制输出

### TL'DR

Go directly to [the `dbab` Solution](#solution).


### TOC

* [Synopsis](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#synopsis)
* [TL'DR](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#tldr)
* [Situation](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#situation)
  * [Now](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#now)
  * [Should be](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#should-be)
* [Reason](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#reason)
* [Consequences](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#consequences)
* [Solutions](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#solutions)
* [The `dbab` Solution](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#the-dbab-solution)
  * [Summary](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#summary)
  * [Details](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#details)
  * [Notes](https://github.com/suntong/dbab/wiki/Tips:-Add-on-batch-blocking-content-farming-sites#notes)

### Situation

#### Now

Now, as of when this wiki was initially composed. 

<img src="https://user-images.githubusercontent.com/422244/136794831-5d1e1c9c-9ff8-466b-b0c8-fcf828bbf574.png" width=50%>

#### Should be

<img src="https://user-images.githubusercontent.com/422244/136794983-1dadad08-c6e2-492f-93c9-bc44cbeb0c54.png" width=40%>

### Reason

A bunch of [content farming](https://github.com/suntong/dbab/wiki/Dbab-From-Start-To-Finish#faq-how-to-blacklist-those-bad-sites) (内容农场) sites is polluting the google search results, _"站群干扰Google中文搜索"_ according to 风向旗参考快讯:

> 经过v2ex众网友艰苦的努力，目前收集到「小搭百科网」 的分身域名共计 2509 个。（发布时已达5147个）
已经做成屏蔽列表：
https://github.com/dallaslu/penzai-list  
可使用以下直接订阅：  
https://raw.githubusercontent.com/dallaslu/penzai-list/main/uBlacklist.txt  
或者选择使用标题规则（有小概率误杀的可能性）：  
https://github.com/cobaltdisco/Google-Chinese-Results-Blocklist/issues/50  
下面罗列一些可能有用的信息：  
 • 备案主体：广东领讯网络科技有限公司  
 • 法人代表：李XX  
 • 云服务：优刻云（香港：118.193.38.103 ，广州：106.75.167.234 ），AWS （新家坡：18.141.160.82 ）  
. . .  

### Consequences

According to https://github.com/dallaslu/penzai-list

Google 中文搜索结果包含了相当一部分的内容农场式条目，其中多为「小 X 知识网」「小 X 百科网」。访问此种链接会 302 重定向至 g.penzai.com，页面内容为自动生成，大量堆叠关键字，揉杂一些爬取到的内容，完全不具可读性和参考价值。

尤为过分的是，该网站有成千上万个域名被 Google 收录，严重影响搜索体验。详见社区反馈：

1. [Github: 如何屏蔽“小搭百科网”？](https://github.com/cobaltdisco/Google-Chinese-Results-Blocklist/issues/50)
2. [V2EX: 请问在 google 搜索时，频繁遇到小 X 知识网等内容农场式结果，怎么办？](https://www.v2ex.com/t/806025)
3. [V2EX: google 搜中文太毒了吧，是不是已经放弃中文搜索了](https://www.v2ex.com/t/806592)
4. [HOSTLOC: 这采集站群太强了吧](https://hostloc.com/thread-902528-1-1.html)
5. [HOSTLOC: 小*知识网站群是哪位大佬的杰作](https://hostloc.com/thread-902496-1-1.html)

该站群中的站点并不都在标题中包含「百科网」「知识网」的字样，所以为方便广大网友过滤搜索结果，特整理此清单。

### Solutions

- You can either install some browser plugin that actively filter over-5-thousand entries for you on your ever page load, reload or refresh, or,
- You can use `dbab` to black list them, which doesn't solve the google search result pollution, but will at least help you when you accidentally click into any of the over-5-thousand sites that one would have no way to remember them all, or,
- You can do nothing as Google is [constantly fighting with them](https://github.com/suntong/dbab/wiki/Dbab-From-Start-To-Finish#faq-how-to-blacklist-those-bad-sites), and those fake top hits will eventually disappear.

<a name="solution"/>

### The `dbab` Solution

#### Summary

1. Backup your `/etc/dbab/dbab.list+` and `/etc/dnsmasq.d/dbab-map.trashsites.conf` file
1. Get the list of those content farming sites to `/etc/dbab/dbab.list+`
1. Run `/usr/sbin/dbab-add-list`
1. Rename `/etc/dnsmasq.d/dbab-map.trashsites.conf`
1. Restore your `/etc/dbab/dbab.list+` and `/etc/dnsmasq.d/dbab-map.trashsites.conf` file
1. Restart `dnsmasq` 

#### Details

Do the following **as `root`**:

```sh
# Backup your `/etc/dbab/dbab.list+` and `/etc/dnsmasq.d/dbab-map.trashsites.conf` file
cp /etc/dbab/dbab.list+ ~
cp /etc/dnsmasq.d/dbab-map.trashsites.conf ~

# Get the list of those content farming sites to `/etc/dbab/dbab.list+`
curl -sL https://raw.githubusercontent.com/dallaslu/penzai-list/main/uBlacklist.txt | sed 's|^\*://\*\.||; s|/\*$||;' > /etc/dbab/dbab.list+

# Run `/usr/sbin/dbab-add-list`
/usr/sbin/dbab-add-list

# Rename `/etc/dnsmasq.d/dbab-map.trashsites.conf`
mv /etc/dnsmasq.d/dbab-map.trashsites.conf /etc/dnsmasq.d/dbab-map.trashsites-penzai.conf

# Restore your `/etc/dbab/dbab.list+` and `/etc/dnsmasq.d/dbab-map.trashsites.conf` file
cp ~/dbab.list+ /etc/dbab/dbab.list+
cp ~/dbab-map.trashsites.conf /etc/dnsmasq.d/dbab-map.trashsites.conf

# Restart `dnsmasq` 
service dnsmasq restart

```

#### Notes

- Because such content farming sites come and go, and won't stay on top of the google hit for long, there is no way for `dbab` to handle them automatically. I.e., 
- The above [`dbab` Solution](#solution) is the best semi-automatic approach for such situation.
- When the sites are gone, or when you're uninstalling `dbab` somehow, remember to remove those `trashsites-*.conf` files yourself.

