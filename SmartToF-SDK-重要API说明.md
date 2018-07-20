# SmartToF SDK 主要接口说明
**注意 目前API接口不是线程安全的，建议在同一个线程中使用API**
------

## 1模组连接相关接口

1.1 dmcam_init

| 头文件     | #include "dmcam.h"                     |
| :--------- | :------------------------------------- |
| 函数原型   | void dmcam_init(const char *log_fname) |
| 功能描述   | 模组初始化，既dmcam层初始化            |
| 函数参数   | log_fname[in]:指定dmcam的日志文件名    |
| 函数返回值 | 无                                     |

1.2 dmcam_dev_list

| 头文件     | #include "dmcam.h"                                          |
| :--------- | :---------------------------------------------------------- |
| 函数原型   | int dmcam_dev_list(dmcam_dev_t *dev_list, int dev_list_num) |
| 功能描述   | 获取模组设备列表                                            |
| 函数参数1  | dev_list[in]:设备列表                                       |
| 参数2      | dev_list_num[in]：设备列表容量                              |
| 函数返回值 | 设备个数                                                    |

1.3 dmcam_dev_open

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | dmcam_dev_t* dmcam_dev_open(dmcam_dev_t *dev)                |
| 功能描述   | 打开指定的dmcam设备，如果未指定，尝试打开设备列表的第一个选项 |
| 函数参数   | dev[in]:指定的dmcam设备                                      |
| 函数返回值 | 如果NULL:设备打开失败                                        |

1.4 dmcam_dev_open_by_fd

| 头文件     | #include "dmcam.h"                                          |
| :--------- | :---------------------------------------------------------- |
| 函数原型   | dmcam_dev_t* dmcam_dev_open_by_fd(int fd)                   |
| 功能描述   | 用指定的fd打开指定的dmcam设备，在Android的USB设备中比较有用 |
| 函数参数   | fd[in]:指定的fd                                             |
| 函数返回值 | 如果NULL:设备打开失败                                       |

1.5 dmcam_dev_close

| 头文件     | #include "dmcam.h"                      |
| :--------- | :-------------------------------------- |
| 函数原型   | void* dmcam_dev_close(dmcam_dev_t *dev) |
| 功能描述   | 关闭指定的dmcam设备                     |
| 函数参数   | dev[in]:指定的dmcam设备                 |
| 函数返回值 | 无                                      |

1.6 dmcam_uninit

| 头文件     | #include "dmcam.h"      |
| :--------- | :---------------------- |
| 函数原型   | void dmcam_uninit(void) |
| 功能描述   | 模组dmcam层复位         |
| 函数参数   | 无                      |
| 函数返回值 | 无                      |

## 2模组参数设置相关接口

2.1 dmcam_param_batch_set

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | dmcam_param_batch_set(dmcam_dev_t *dev, const dmcam_param_item_t *param_items, int item_cnt) |
| 功能描述   | 通用批量参数设置                                             |
| 函数参数1  | dev[in]:dmcam设备                                            |
| 参数2      | param_items[in]:要写参数条目，支持多个，参数内容及范围见样例sample_set_param.c |
| 参数3      | item_cnt[in]：参数条目中参数个数                             |
| 函数返回值 | true:成功 false:失败                                         |

2.2 dmcam_param_batch_get

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | dmcam_param_batch_get(dmcam_dev_t *dev, const dmcam_param_item_t *param_items, int item_cnt) |
| 功能描述   | 通用参数批量读取                                             |
| 函数参数1  | dev[in]:dmcam设备                                            |
| 参数2      | param_items[out]:读取的参数条目，支持多个                    |
| 参数3      | item_cnt[in]：参数条目中参数个数                             |
| 函数返回值 | true:成功 false:失败                                         |

## 3模组采集原始数据相关接口

3.1 dmcam_cap_set_frame_buffer

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | bool dmcam_cap_set_frame_buffer(dmcam_dev_t *dev, uint8_t *frame_buf, uint32_t frame_buf_size) |
| 功能描述   | 设置帧缓冲区                                                 |
| 函数参数1  | dev[in]:dmcam设备                                            |
| 参数2      | frame_buf[in]:用来存放frame数据的buffer，如果未指定，根据frame_buf_size在内部自动分配 |
| 参数3      | frame_buf_size[in]:frame_buffer的大小                        |
| 函数返回值 | true:成功 false:失败                                         |

3.2 dmcam_cap_set_callback_on_frame_ready

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | void dmcam_cap_set_callback_on_frame_ready(dmcam_dev_t *dev, dmcam_cap_frdy_f on_cap_frdy) |
| 功能描述   | 注册一帧接收完成回调函数                                     |
| 函数参数1  | dev[in]:dmcam设备                                            |
| 参数2      | cb[in]:帧结束回调函数                                        |
| 函数返回值 | 无                                                           |

3.3 dmcam_cap_set_callback_on_error

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | void dmcam_cap_set_callback_on_error(dmcam_dev_t *dev, dmcam_cap_err_f on_cap_err) |
| 功能描述   | 注册帧错误回调函数                                           |
| 函数参数1  | dev[in]:dmcam设备                                            |
| 参数2      | cb[in]:帧错误回调函数                                        |
| 函数返回值 | 无                                                           |

3.4 dmcam_cap_start

| 头文件     | #include "dmcam.h"                     |
| :--------- | :------------------------------------- |
| 函数原型   | bool dmcam_cap_start(dmcam_dev_t *dev) |
| 功能描述   | 启动采集                               |
| 函数参数   | dev[in]:dmcam设备                      |
| 函数返回值 | true:成功 false:失败                   |

3.5 dmcam_cap_get_frames

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | int dmcam_cap_get_frames(dmcam_dev_t *dev, uint32_t frame_num, uint8_t *frame_data, uint32_t frame_dlen, dmcam_frame_t *first_frame_info) |
| 功能描述   | 获取指定数目帧数据，并填入用户指定的缓冲                     |
| 函数参数1  | dev[in]:dmcam设备                                            |
| 参数2      | frame_num[in]：采集的帧数                                    |
| 参数3      | frame_data[out]:帧数据                                       |
| 参数4      | frame_dlen[in]:帧数据缓冲长度                                |
| 参数5      | frame_info[out]:第一帧信息                                   |
| 函数返回值 | 大于0表示采集到的帧数目 小于0表示出错                        |

3.6 dmcam_cap_stop

| 头文件     | #include "dmcam.h"                    |
| :--------- | :------------------------------------ |
| 函数原型   | bool dmcam_cap_stop(dmcam_dev_t *dev) |
| 功能描述   | 停止采集                              |
| 函数参数   | dev[in]:dmcam设备                     |
| 函数返回值 | true:成功 false:失败                  |

## 4原始数据处理相关接口

4.1 dmcam_frame_get_distance

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | dmcam_frame_get_distance(dmcam_dev_t *dev, float *dst, int dst_len,uint8_t *src, int src_len, const dmcam_frame_info_t *finfo) |
| 功能描述   | 从帧获得的原始数据转换成距离数据                             |
| 函数参数1  | dev[in]:dmcam 设备                                           |
| 参数2      | dst[out]:距离数据，单位 m，如果过曝光则是65.5，曝光不足65.3，大于65.3的值都为无效值 |
| 参数3      | dst_len[in]：距离长度数据                                    |
| 参数4      | src[in]:原始数据                                             |
| 参数5      | src_len[in]:原始数据长度，字节                               |
| 参数6      | finfo[in]:原始帧信息                                         |
| 函数返回值 | 返回距离数据                                                 |

4.2 dmcam_frame_get_gray

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | int dmcam_frame_get_gray(dmcam_dev_t *dev, float *dst, int dst_len,uint8_t *src, int src_len, const dmcam_frame_info_t *finfo) |
| 功能描述   | 从帧获得的原始数据转换成灰度数据                             |
| 函数参数1  | dev[in]:dmcam 设备                                           |
| 参数2      | dst[out]:灰度数据 范围是0-65500                              |
| 参数3      | dst_len[in]：灰度数据长度                                    |
| 参数4      | src[in]:原始数据                                             |
| 参数5      | src_len[in]:原始数据长度，字节                               |
| 参数6      | finfo[in]:原始帧信息                                         |
| 函数返回值 | 返回距离数据                                                 |

4.3 dmcam_frame_get_pcl

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | int dmcam_frame_get_pcl(dmcam_dev_t *dev, float *pcl, int pcl_len,const float *dist, int dist_len, int img_w, int img_h, const dmcam_camera_para_t *p_cam_param) |
| 功能描述   | 从获得的深度数据转换成点云数据                               |
| 函数参数1  | dev[in]:dmcam 设备                                           |
| 参数2      | pcl[out]:点云数据缓存, pcl[3i+0],pcl[3i+1],pcl[3i+2]分别作为第i个点在空间X轴Y轴Z轴的坐标 |
| 参数3      | pcl_len[in]：点云数据长度                                    |
| 参数4      | dist[in]:深度数据缓存，单位是 m(float)                       |
| 参数5      | dist_len[in]:深度数据长度                                    |
| 参数6      | img_w[in]:深度数据图的宽                                     |
| 参数7      | img_h[in]:深度数据图的高                                     |
| 参数8      | p_cam_param[in]:相机参数，如果为空,则使用内部参数            |
| 函数返回值 | 返回点云数据数                                               |

4.4 dmcam_frame_get_pcl_xyzd

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | int dmcam_frame_get_pcl_xyzd(dmcam_dev_t *dev, float *pcl, int pcl_len,const float *dist, int dist_len, int img_w, int img_h,bool pseudo_color, const dmcam_camera_para_t *p_cam_param) |
| 功能描述   | 从获得的深度数据转换成点云数据                               |
| 函数参数1  | dev[in]:dmcam 设备                                           |
| 参数2      | pcl[out]:点云数据缓存，pcl[4i+0],pcl[4i+1],pcl[4i+2]分别作为第i个点在空间X轴Y轴Z轴的坐标,pcl[4i+3]是深度或者伪彩色 |
| 参数3      | pcl_len[in]：点云数据长度                                    |
| 参数4      | dist[in]:深度数据缓存，单位是 m(float)                       |
| 参数5      | dist_len[in]:深度数据长度                                    |
| 参数6      | img_w[in]:深度数据图的宽                                     |
| 参数7      | img_h[in]:深度数据图的高                                     |
| 参数8      | pseudo_color[in]:true则为伪rgb彩色数据，false则为深度数据，单位m |
| 参数8      | p_cam_param[in]:相机参数，如果为空,则使用内部参数            |
| 函数返回值 | 返回点云数据数                                               |

4.5 dmcam_filter_enable

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | int dmcam_filter_enable(dmcam_dev_t *dev,  dmcam_filter_id_e fid, dmcam_filter_args_u *args, uint32_t arg_len) |
| 功能描述   | 使能对原始数据进行滤波控制                                   |
| 函数参数1  | dev[in]:dmcam 设备                                           |
| 参数2      | fid:滤波类型 dmcam_filter_id_e的具体说明见如下               |
| 参数3      | args[in]：滤波控制参数 dmcam_filter_args_u具体说明如下       |
| 参数4      | args_len:参数长度                                            |
| 函数返回值 | 返回负值错误                                                 |

```c
typedef enum {
    DMCAM_FILTER_ID_LEN_CALIB,  /**>lens calibration*/
    DMCAM_FILTER_ID_PIXEL_CALIB, /**>pixel calibration*/
    DMCAM_FILETER_ID_KALMAN,    /**>Kalman filter for distance data*/
    DMCAM_FILETER_ID_GAUSS,     /**>Gauss filter for distance data*/
    DMCAM_FILTER_ID_AMP, /**>Amplitude filter control*/
    DMCAM_FILTER_ID_AUTO_INTG, /**>auto integration filter enable : use sat_ratio to adjust */
    DMCAM_FILTER_ID_SYNC_DELAY,//Delay module capture start in random ms,capture sync use
    DMCAM_FILTER_ID_TEMP_MONITOR,//Monitor Module temperature
    DMCAM_FILTER_ID_HDR,
    DMCAM_FILTER_CNT,
}dmcam_filter_id_e;

typedef union {
    uint8_t case_idx; /**>User Scenario index */
    uint32_t lens_id; /**>length index*/
    uint32_t min_amp; /**>Min amplitude threshold*/ 
    uint16_t sat_ratio; /**>saturation ratio threshold*/
    uint16_t sync_delay;/**>capture sync delay*/
    uint8_t random_delay_en;/**>0:enable/>=1:disable random delay value*/
    int16_t temp_threshold;/**>Temperature threshold for temperature monitor*/
}dmcam_filter_args_u
```

例如设置幅值滤波

```c
dmcam_filter_args_u witem;
witem.min_amp = AMP_MIN;//AMP_MIN的范围为0-100
dmcam_filter_enable(dev,DMCAM_FILTER_ID_AMP,&witem,sizeof(dmcam_filter_args_u));
```

4.6 dmcam_filter_disable

| 头文件     | #include "dmcam.h"                                           |
| :--------- | :----------------------------------------------------------- |
| 函数原型   | int dmcam_filter_disable(dmcam_dev_t *dev, dmcam_filter_id_e fid) |
| 功能描述   | 失能对原始数据进行滤波控制                                   |
| 函数参数1  | dev[in]:dmcam 设备                                           |
| 参数2      | fid:滤波类型 同使能滤波控制中的dmcam_filter_id_e             |
| 函数返回值 | 返回负值错误                                                 |

例如关闭幅值滤波

```c
dmcam_filter_disable(dev,DMCAM_FILTER_ID_AMP);
```

## 附录1参数详细说明
参数的枚举类型如下定义,下面将分别说明
~~~C
typedef enum {
    PARAM_DEV_MODE = 0,
    PARAM_MOD_FREQ,
    
    PARAM_INFO_VENDOR,
    PARAM_INFO_PRODUCT,
    PARAM_INFO_CAPABILITY,
    PARAM_INFO_SERIAL,
    PARAM_INFO_VERSION,  //HW&SW info
    PARAM_INFO_SENSOR, //part version, chip id, wafer id

    PARAM_INFO_CALIB, //get calibration info
    PARAM_ROI, //ROI set/get
    PARAM_FRAME_FORMAT, //frame information,eg.dcs1for gray,4 dcs for distance
    PARAM_ILLUM_POWER, //illumination power set/get
    PARAM_FRAME_RATE, //frame rate set/get
    PARAM_INTG_TIME, //integration time set/get
    PARAM_PHASE_CORR, //phase offset correction
                      //PARAM_SWITCH_MODE, /*>swith mode use[gray,3d]*/
    PARAM_TEMP,        //<Get camera temperature--------------
    PARAM_HDR_INTG_TIME, //<Setting HDR integration time param
    PARAM_SYNC_DELAY,//<delay ms for sync use
    PARAM_ENUM_COUNT,
}dmcam_dev_param_e;
~~~

|参数名|取值范围|说明|
|:---|:---|:---|
|PARAM_DEV_MODE|不用设置|用户无需设置此参数|
|PARAM_MOD_FREQ|12M、24M、36M 单位Hz|频率要对应校准数据，暂时只支持12M Hz|
|PARAM_INFO_VENDOR|不用设置|默认Digtal Miracle|
|PARAM_INFO_PRODUCT|不用设置|模组名称，如TM-E2-1.0|
|PARAM_INFO_CAPABLITY|不用设置||
|PARAM_INFO_SERIAL|不用设置|3个uint32_t类型数字|
|PARAM_INFO_VERSION|不用设置|包括软件和硬件版本信息|
|PARAM_INFO_CALIB|不用设置|包含校准相关信息|
|PARAM_ROI|320^240 80^160 160^80||
|PARAM_FRAME_FORMART|暂不支持设置||
|PARAM_ILLUM_POWER|暂不用设置|根据具体模组型号决定是否可以设置|
|PARAM_FRAME_RATE|1-36|通常取值5、10、20、30|
|PARAM_INTG_TIME|0us-1500us|如果超过最大范围，对模组可能造成损坏|
|PARAM_PHASE_CORR|暂不支持设置||
|PARAM_TEMP|只读|分别读取传感器上下面左右部分温度和灯板的温度|
|PARAM_HDR_INTG_TIME|0-1500|取值同PARAM_INTG_TIME|
|PARAM_SYNC_DELAY|0ms-6ms||