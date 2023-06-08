*  **从https://github.com/yihong0618/running_page Fork这个项目**
*  **修改[gatsby-config.js]文件中的信息，**

![image](https://github.com/efish2002/running_page/assets/10509616/087e6346-a00c-497c-9b71-6c01875ac9b7)

*  **修改.github/workflows中的[run_data_sync.yml]文件**

![image](https://github.com/efish2002/running_page/assets/10509616/e2dfd260-e642-4c4e-a981-dd4a92769b5f)
![image](https://github.com/efish2002/running_page/assets/10509616/df68c2ce-f7b8-4ca8-8edf-5788c48c2dc2)

* **在setting中设置`Secrets`**

![image](https://github.com/efish2002/running_page/assets/10509616/d1050ceb-d2cb-445e-9da1-bce407cfe601)

* **设置`Settings`>>`Actions`>>`general`>>`Workflow permissions`,修改为`Read and write permissions`，`Save`**

![image](https://github.com/efish2002/running_page/assets/10509616/39291ef4-e1a1-43b5-97a7-28f7f5d2ba59)

* **运行`Action`中的`workflow`的`Publish GitHub Pages`，生成gh-pages分支**

![image](https://github.com/efish2002/running_page/assets/10509616/5ae5fc50-5d25-442d-b7e4-e5f0f42e00fd)

* **设置`Settings`>>`Page`**

![image](https://github.com/efish2002/running_page/assets/10509616/90050c77-6b7c-4195-8dfd-b1e98d7c5d7a)

* **运行`Action`中的`workflow`的`Run Data Sync`同步Garmin的运动数据，等待`Run Data Sync`、`Publish GitHub Pages`、`pages-build-deployment`**
**全部运行完成，浏览器打开https://efish2002.github.io/running_page/**