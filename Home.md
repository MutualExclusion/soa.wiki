# Welcome to the soa wiki! #
***

本项目模仿各大购物平台，遵循RESTful编码规范开发。
## 项目结构 ##
	parent // 父工程，实习版本控制
		common // 公共API
		manager // 管理服务
			manager-interface // 服务接口
			manager-dao // dao层
			manager-pojo // JavaBean层
			manager-service // 管理服务
		manager-web // 管理平台
		content // 内容服务
			content-interface // 服务接口
			content-service // 内容服务
		search // 搜索服务
			search-interface // 服务接口
			search-service // 搜索服务
		portal-web // 商城主工程
		item-web // 商城详情页工程
		cart // 购物车服务
			cart-interface // 服务接口
			cart-service // 购物车服务
		cart-web // 购物车工程
## 部署: ##
	114.116.69.215
		search-service 10200
		manager-service 10100
		sso-service 10000
	        cart-service 10300
	139.199.201.162
            sso-web 10300
		search-web 10200
		item-web 10400
		portal-web 10100
	        cart-web 10500
	140.143.129.211
		manager-web 10100
		dubbo-service 8080
	        dubbo-ui 8081
		content-service 10000

