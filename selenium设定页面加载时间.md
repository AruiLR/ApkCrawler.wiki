在使用selenium爬取动态页面过程中，首先需要通过webdriver的get方法打开页面，但是可能页面需要加载的元素过多导致加载时间很长，而时间过长会导致后面的操作无法进行，甚至直接报错。因此在页面在加载到一定时间、实际需要定位的元素很大可能已经加载出来时，需要停止页面的加载，继续进行下面的操作。

通过webdriver的`set_page_load_time()`方法来设定页面加载时间，然后捕获timeout异常——`TimeoutException`并通过执行Javascript——`window.stop()`来停止页面加载。
```
from selenium import webdriver
from selenium.common.exceptions import TimeoutException
driver=webdriver.Chrome(executable_path='/usr/bin/chromedriver'

# 限制页面加载的时间
driver.set_page_load_timeout(30)
driver.maximize_window()

try:
    driver.get(url)
except TimeoutException:
    driver.execute_script('window.stop()') # 加载时间超过限定时间时，执行Javascript来停止页面加载，继续执行后续操作
```
    
