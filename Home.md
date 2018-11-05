----movie项目是用来爬取电影的基础数据的-------
1.config.py----配置db,修改为自己本地数据库的用户名，密码，数据库名
2.movie_db.py---用来爬取电影的基础数据
这里爬取的是豆瓣网的电影评分数据（https://movie.douban.com/j/new_search_subjects）
这里爬取了评分前50页的数据，也就是2000条数据，可以根据自己需要修改页数，在write_to_db方法中修改