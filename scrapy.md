###### https://docs.scrapy.org/en/latest/intro/tutorial.html

1. startproject
scrapy startproject ch1
2. genspider
$ scrapy genspider -l
    Available templates:
      basic
      crawl
      csvfeed
      xmlfeed

    $ scrapy genspider example example.com
    Created spider 'example' using template 'basic'

    $ scrapy genspider -t crawl scrapyorg scrapy.org
    Created spider 'scrapyorg' using template 'crawl'

3. scrapy crawl quotes
    scrapy crawl quotes -o quotes.json
    scrapy crawl quotes -o quotes.jl

4. runspider
    scrapy runspider myspider.py


###### 使用参照：
http://www.pythonsite.com/?p=235
