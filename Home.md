#微信帮帮忙客户接口文档


###用户使用API需要首先开通用户，并获得appkey。
###平台为私有平台，服务器地址请咨询客服

###目前接口文档包括下列，后续增加新的接口会更新此wiki
* 获取当前用户和平台信息的接口 /api/info
* 下单接口 /api/placeOrder
* 取消订单接口 /api/cancelOrder

***

###1.获取当前用户和平台信息的接口 /api/info

提交方式：POST

Content-Type：application/json

参数：

	{
	  "appkey": "你的appkey"
	}

返回结果：

	{
	  	"status": 1,
	  	"message": "成功",
	  	"data": {
	    	"userName": "yourname",
	    	"pointsRemain": 1154084,
	    	"capability": 435817,
	    	"maxReadPerArticle": 2087,
	    	"runningTasks": [
	    	{
	        	"id": 324,
	        	"url": "http://mp.weixin.qq.com/s?__biz=ODM1MTM3MTAx&mid=2650772477&idx=1&sn=ecefc2cc91c6fd54960b24e257b592b4&scene=4#wechat_redirect",
	        	"urlMd5": "c52b380e7fb1eb6e0dc520a5dbd2892f",
	        	"title": "盘点|人间杀器之“抹唇杀”！",
	        	"pubTime": "20160621",
	        	"status": 0,
	        	"startReadNum": 10607,
	        	"startLikeNum": 148,
	        	"taskReadNum": 1000,
	        	"taskLikeNum": 10,
	        	"currentReadNum": 10607,
	        	"currentLikeNum": 148,
	        	"startTime": 1474004466,
	        	"endTime": 0,
	        	"finalEndTime": 1474015266,
	        	"priority": 5,
	        	"customerId": 4,
	        	"readPerMin": 30,
	        	"price": 6
	      	}
	      	]
	  	}
	}

参数解释：

pointsRemain：剩余点数。

capability：平台剩余阅读总量。这个数据只是参考，由于平台产能动态控制，随时可能会增加产能或者维护部分产能，因此无需顾虑。另外即便产能耗尽，第二天00:00会自动全部恢复。

maxReadPerArticle：单文章最多可增加的阅读数量。此数据只是当前可用值，建议下单的时候适当小于这个数值，例如如果这里显示2010，建议下单的时候控制在2000以内。

runningTasks:目前正在进行的任务。数组，本用户当前正在进行和排队的任务情况。

***

###2.下单接口 /api/placeOrder

提交方式：POST

Content-Type：application/json

参数：

	{
	  "appkey": "你的appkey",
	  "url": "http://mp.weixin.qq.com/s?__biz=ODM1MTM3MTAx&mid=2650772477&idx=1&sn=ecefc2cc91c6fd54960b24e257b592b4&scene=4#wechat_redirect",
	  "taskReadNum": "1000",
	  "taskLikeNum": "10",
	  "readPerMinute": "30",
	  "forceStopAfterHours": "3"
	}

参数说明：

appkey和url无需多说。

taskReadNum：（正整数）计划增加的阅读量，通常这个值的设定根据上一个info接口的maxReadPerArticle来确定。

taskLikeNum：（正整数）计划增加的赞量，在UI界面上，可以选择百分比，这里请配置具体的数值，有效范围是taskReadNum的1%-10%之间。

readPerMinute：（正整数）阅读的速度，每分钟计划阅读的量。该参数作为实际运行的上限，在多任务的情况下，可能实际速度会略低于这个设置。有效范围是10-300之间。（注意，接口能设置的范围和UI界面上能选择的范围略有差别，UI能配置的速度上限是200/分钟。这也意味着，通过接口提交的任务优先级也略高于UI提交的任务。如果在实际运营期间需要针对单独任务紧急调整优先级，请联系管理员）

forceStopAfterHours：（正整数）终极结单在多少小时之后。这个参数的配置是为了保证订单在平台能力用尽的时候能顺利结单。有效范围是1-6小时之间。在某些特殊的情况下，例如平台大部分UIN达到每日工作上限，因此计划的任务可能会无法继续执行，如果客户对订单完成时间不是很在意的化，可以设置3-6小时后自动结单，尽量让订单能完成。如果用户对订单在本平台的时间很在意，例如还有更多量需要其他平台及时完成，那么请设置1-3小时。

返回结果：

	{
	  "status": 1,
	  "message": "成功",
	  "data": {
	    "taskId": 324,
	    "url": "http://mp.weixin.qq.com/s?__biz=ODM1MTM3MTAx&mid=2650772477&idx=1&sn=ecefc2cc91c6fd54960b24e257b592b4&scene=4#wechat_redirect",
	    "title": "盘点|人间杀器之“抹唇杀”！",
	    "cost": 6000
	  }
	}

参数解释：

taskId：该任务的ID，主要用于取消订单使用。

title：文章标题

cost：该任务如果完成将扣除的点数。这里和UI界面上略有区别。通过API下单的用户除非剩余点数不足以支付此次任务，否则都可以下单。而在UI上提交任务，如果有正在进行和排队的任务，都会预判可用点数。

***

###3.撤单接口 /api/cancelOrder

提交方式：POST

Content-Type：application/json

参数：

	{
	  "appkey": "你的appkey",
	  "taskId": "324"
	}

参数说明：

taskId：任务ID，可以通过接口1获得，也可以通过下单接口的返回数据获得，实在不行可以在UI界面获得

返回结果：

	{
	  "status": 1,
	  "message": "成功",
	  "data": {}
	}
