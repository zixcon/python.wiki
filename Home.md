Welcome to the python wiki!

https://github.com/geekan/scrapy-examples

    def parse(self, response):
        sel = Selector(response=response)
        # tbody 取不到，可能因为是自定义标签缘故
        # elements = sel.css("tbody > tr").extract()
        elements = sel.css("table > tr").extract()
        for element in elements:
            # print(element)
            elem = Selector(text=element)
            arr = elem.css("td::text")
            if arr:
                date = arr.pop(1).extract()
                print(date)
            # print(arr)
            emArr = elem.css('em::text').extract()
            if emArr:
                index = 0
                for em in emArr:
                    print(em)
                    index = index + 1
            
    period = scrapy.Field()
    red_ball_1 = scrapy.Field()
    red_ball_2 = scrapy.Field()
    red_ball_3 = scrapy.Field()
    red_ball_4 = scrapy.Field()
    red_ball_5 = scrapy.Field()
    red_ball_6 = scrapy.Field()
    blue_ball = scrapy.Field()





class JsonWriterPipeline(object):
    def open_spider(self, spider):
        # self.file = open('items.jl', 'w')
        self.file = codecs.open('items.jl', 'w', encoding='utf-8')

    def close_spider(self, spider):
        self.file.close()

    def process_item(self, item, spider):
        line = json.dumps(dict(item)) + "\n"
        self.file.write(line)
        return item


class MongoPipeline(object):
    collection_name = 'ball_items'

    def __init__(self, mongo_uri, mongo_db):
        self.mongo_uri = mongo_uri
        self.mongo_db = mongo_db

    @classmethod
    def from_crawler(cls, crawler):
        return cls(
            mongo_uri=crawler.settings.get('MONGO_URI'),
            mongo_db=crawler.settings.get('MONGO_DATABASE', 'items')
        )

    def open_spider(self, spider):
        self.client = pymongo.MongoClient(self.mongo_uri)
        self.db = self.client[self.mongo_db]

    def close_spider(self, spider):
        self.client.close()

    def process_item(self, item, spider):
        self.db[self.collection_name].insert_one(dict(item))
        return item
