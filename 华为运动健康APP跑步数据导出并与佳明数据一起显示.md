1. 打开华为运动健康APP
2. 选中一条运动信息
![4558edaff6764876588f29c35225020](https://github.com/efish2002/running_page/assets/10509616/fe5d4e0d-4ff8-49bf-be21-2ac8ad0b1007)
3. 点开后，看到运动轨迹分享
![image](https://github.com/efish2002/running_page/assets/10509616/424877bb-51e7-4533-8c46-a078b63556fd)
4. 选择要下载轨迹格式，这里选择gpx格式
![20b35cea1dcfa927e352a3c456447e2](https://github.com/efish2002/running_page/assets/10509616/f7a7fe83-eb5e-4b98-9f8c-d56bbb62c479)
5 按照下面的顺序操作：[[from yihong0618]](https://github.com/yihong0618/running_page/discussions/425)
> * 删掉 data.db
> * 删掉 GPX_OUT 里的所有数据
> * 用 gramin_sync 导出所有 gpx
> * 删掉 data.db
> * 把所有华为的 gpx 放进 GPX_OUT
> * RUN_TYPE改为only_gpx ，跑gpx_sync.py
> * 查看网页是否正确，如果正确，改回RUN_TYPE:garmin_cn
