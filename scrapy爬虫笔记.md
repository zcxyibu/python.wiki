通过Anaconda安装scrapy  

1. 创建蜘蛛  
scrapy startproject 名称
2. 结构  
`import scrapy  `  
`class simpleUrl(scrapy.Spider):  `  
    `name = "simpleUrl" #蜘蛛名  `  
    `start_urls = [  #另外一种写法，无需定义start_requests方法，调用的方法名必须为parse  `  
        `'http://lab.scrapyd.cn/page/1/',  `  
        `'http://lab.scrapyd.cn/page/2/',  `  
    `]  `  
    `def parse(self, response):  `  
        `page = response.url.split("/")[-2]  `  
        `filename = 'mingyan-%s.html' % page  `  
        `with open(filename, 'wb') as f:  `  
            `f.write(response.body)  `  
        `self.log('保存文件: %s' % filename)  `  
3. 调试工具  
scrapy shell http://www.baidu.com    
response.css('title').extract()[0])
4. 运行蜘蛛  
scrapy crawl XX

### 解析网页
1. BeautifulSoup4
2. lxml 
3. Selectors（xpath、re、css）
例子：    
> <base href='http://example.com/' />      
> response.xpath('//base/@href').extract()      
> response.css('base::attr(href)').extract()      
> response.xpath('//a[contains(@href, "image")]/text()').re(r'Name:\s*(.*)')     

### 目录结构
spiders：存储爬虫代码目录  
__init__.py：爬虫项目的初始化文件，用来对项目做初始化工作。  
items.py：爬虫项目的数据容器文件，用来定义要获取的数据。保存数据  
pipelines.py：爬虫项目的管道文件，用来对items中的数据进行进一步的加工处理。  
settings.py：爬虫项目的设置文件，包含了爬虫项目的设置信息。  
middlewares.py：爬虫项目的中间件文件。  
scrapy.cfg：爬虫项目的配置文件。  