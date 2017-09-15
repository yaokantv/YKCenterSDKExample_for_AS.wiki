# 1.初始化
## 1.1 配置AndroidManifest.xml
    <application
        ... >
        
        <meta-data
            android:name="yk_key"
            android:value="ykxxxxx" />
        <!-- yk_key需要向我公司申请 格式为：ykxxxxxx -->
    </application>

## 1.2 初始化YKSDK
    // 初始化SDK
    YkanSDKManager.init(Context ctx, InitYkanListener initYkanListener);
    // 设置Log信息是否打印
    YkanSDKManager.getInstance().setLogger(true);
    
    在InitYkanListener里面设置初始化的回调
    @Override
    public void onInitStart() {
        //初始化开始
    }

    @Override
    public void onInitFinish(final int status, final String errorMsg) {
        //初始化结束
    }
    
**注意：只有在初始化完成之后，App才能完成后续的操作。**

# 2.用户管理
##### 用户管理包含了用户的注册、登录、重置密码等功能。更换APPID后，需要重新注册用户。

##### 用户的注册方式有多种，比如手机号、普通用户名、邮箱等，APP可以根据需要采取不同的方式。其他流程比如登录、重置修改等部分，请直接阅读下面的流程文档。

## 2.1 用户注册
SDK提供三种用户注册方式：手机注册、普通用户注册、邮箱注册。

### 2.1.1 手机注册


通过手机注册账号，需要一个有效的手机号。注册时需要两步操作：获取短信验证码、用短信验证码注册用户。

第一步：APP获取短信验证码时，SDK向云端发送短信验证码请求，如果请求成功，云端会给手机发送短信验证码。

【示例代码】

    //发送验证码
    DeviceManager.instanceDeviceManager(getApplicationContext()).sendPhoneSmsCode(Context context, String phone);
    //用于获取验证码的回调
    DeviceManager.instanceDeviceManager(getApplicationContext()).setGizWifiCallBack(new GizWifiCallBack() {
            @Override
            public void didRequestSendPhoneSMSCodeCb(GizWifiErrorCode result) {
                if (result == GizWifiErrorCode.GIZ_SDK_SUCCESS) {
                    handler.sendEmptyMessage(SEND_SUCCESSFUL);
                    // 请求成功
                } else {
                    // 请求失败
                }
            }
        });
第二步：用短信验证码注册时，APP把手机收到的短信验证码传给SDK，填上手机号和密码就可以注册了。

【示例代码】

    //手机注册
    DeviceManager.instanceDeviceManager(getApplicationContext()).register(String userName, String password, String code, YKUserAccountType YKUserAccountType.YKUserPhone)
    //用于用户注册的回调
    DeviceManager.instanceDeviceManager(getApplicationContext()).setGizWifiCallBack(new GizWifiCallBack() {
             @Override
            public void registerUserCb(GizWifiErrorCode result, String uid, String token) {
                Logger.d(TAG, "registerUserCb result:" + result + " uid:" + uid + " token:" + token);
                dialogUtils.sendMessage(ProgressDialogUtils.DISMISS);
                if (result == GizWifiErrorCode.GIZ_SDK_SUCCESS) {
                    Toast.makeText(getApplicationContext(), "注册成功", Toast.LENGTH_LONG).show();
                    toDeviceList();
                    finish();
                } else if (result == GizWifiErrorCode.GIZ_OPENAPI_USERNAME_UNAVALIABLE) {
                    Toast.makeText(getApplicationContext(), "userName  unavaliabale", Toast.LENGTH_LONG).show();
                } else if (result == GizWifiErrorCode.GIZ_OPENAPI_CODE_INVALID) {
                    Toast.makeText(getApplicationContext(), "验证码不正确", Toast.LENGTH_LONG).show();
                } else if (result == GizWifiErrorCode.GIZ_OPENAPI_EMAIL_UNAVALIABLE) {
                    Toast.makeText(getApplicationContext(), "该邮箱已注册或该邮箱无效", Toast.LENGTH_LONG).show();
                } else if (result == GizWifiErrorCode.GIZ_OPENAPI_PHONE_UNAVALIABLE) {
                    Toast.makeText(getApplicationContext(), "该手机已️注册或该手机号码无效", Toast.LENGTH_LONG).show();
                } else {
                    Toast.makeText(getApplicationContext(), "注册失败，请重新注册", Toast.LENGTH_LONG).show();
                }
            }
        });
        
### 2.1.2 普通注册
注册普通用户，使用用户名、密码即可创建一个账号。

【示例代码】

    //手机注册
    DeviceManager.instanceDeviceManager(getApplicationContext()).register(String userName, String password, null, YKUserAccountType YKUserAccountType.YKUserNormal)
    //注册回调与手机注册回调一致
    
### 2.1.3 邮箱注册
通过有效的电子邮箱地址，注册一个账号。注册成功后，云端会给指定邮箱发送注册成功的邮件。

【示例代码】

    //手机注册
    DeviceManager.instanceDeviceManager(getApplicationContext()).register(String userName, String password, null, YKUserAccountType YKUserAccountType.YKUserEmail)
    //注册回调与手机注册回调一致
    
    
    
    
## 2.2 用户登录
Android SDK 提供三种登录方式：普通用户登录、手机/邮箱（手机邮箱用同一种登录方式）登录、匿名登录。

### 2.2.1 普通用户登录
通过普通注册成功的用户，可以通过普通用户登录来登录我们SDK。

【示例代码】

    //普通用户登录
    DeviceManager.instanceDeviceManager(getApplicationContext()).userLogin(String userName, String password, YKUserAccountType YKUserAccountType.YKUserNormal)
    //登录回调
    DeviceManager.instanceDeviceManager(getApplicationContext()).setGizWifiCallBack(new GizWifiCallBack() {
        @Override
            public void userLoginCb(GizWifiErrorCode result, String uid, String token) {
                if (result == GizWifiErrorCode.GIZ_SDK_SUCCESS) {// 登陆成功
                    toDeviceList();
                } else if (result == GizWifiErrorCode.GIZ_OPENAPI_USER_NOT_EXIST) {// 用户不存在
                    toast(R.string.GIZ_OPENAPI_USER_NOT_EXIST);
                } else if (result == GizWifiErrorCode.GIZ_OPENAPI_USERNAME_PASSWORD_ERROR) {//// 用户名或者密码错误
                    toast(R.string.GIZ_OPENAPI_USERNAME_PASSWORD_ERROR);
                } else {
                    toast("登陆失败，请重新登录");
                }
            }
    });
    
### 2.2.2 手机/邮箱登录
通过手机/邮箱注册成功的用户，可以通过手机/邮箱登录来登录我们SDK。

【示例代码】

    //普通用户登录
    DeviceManager.instanceDeviceManager(getApplicationContext()).userLogin(String userName, String password, YKUserAccountType YKUserAccountType.YKUserPhone)
    //登录回调与普通登录回调一致
    
### 2.2.3 匿名登录
用户每次匿名登录时，获取到的uid是相同的。Android SDK使用Android ID生成登录账号。每个Android系统都有一个独立的Android ID，系统刷机后将改变。因此，系统刷机后匿名登录的用户信息将无法保留。

【示例代码】

    //匿名登录
    DeviceManager.instanceDeviceManager(getApplicationContext()).userLoginAnonymous();
    
## 2.3重置密码
如果忘记了用户密码，可以通过手机验证码或邮箱设置新的密码。SDK支持手机号重置密码和邮箱重置密码两种，手机号重置需要接收验证码，邮箱重置需要进⼊邮箱，根据链接提示进行重置。（注意：暂时不支持普通用户重置密码！）

### 2.3.1 手机号重置密码
手机号重置密码时，需要先获取短信验证码再重置。获取短信验证码方式与手机注册时相同。

第一步：获取短信验证码（与注册时相同，这里不再赘述）

第二步：用短信验证码重置密码

【示例代码】

    DeviceManager.instanceDeviceManager(getApplicationContext()).resetPassword(String userName, String password, String code, YKUserAccountType YKUserAccountType.YKUserPhone)
    //重置密码回调
    DeviceManager.instanceDeviceManager(getApplicationContext()).setGizWifiCallBack(new GizWifiCallBack() {
    /** 用于重置密码的回调 */
            @Override
            public void didChangeUserPasswordCd(GizWifiErrorCode result) {
                dialogUtils.sendMessage(ProgressDialogUtils.DISMISS);
                if (result == GizWifiErrorCode.GIZ_SDK_SUCCESS) {
                    // 请求成功
                } else {
                    // 请求失败
                }
            }
    });

### 2.3.2 邮箱重置密码
邮箱重置密码时，云端会给指定邮箱发送安全链接。用户需要到邮箱中查收邮件，并按邮件指示执行重置操作。重置密码邮件有可能进入用户的邮箱的垃圾箱中，需提醒用户。

邮件发送成功回调与密码修改成功回调一致，因此需要注意在回调的时候区分。

【示例代码】

    DeviceManager.instanceDeviceManager(getApplicationContext()).resetPassword(String userName, String password, String code, YKUserAccountType YKUserAccountType.YKUserEmail)

# 3.配置入网

## 3.1 配置入网
控制设备前，需要先让设备连到路由器上。连上路由器的设备，如果路由器能接入外网，设备会自动注册到SDK。

在开始配置前，设备要先进入配置模式，然后APP调用配置接口发送要配置的路由器ssid和密码。设备配置成功后，SDK给APP返回已配置成功的设备mac地址和产品类型标识，便于APP做下一步的操作。如果设备是重置后进入的配置模式，如果配置成功时设备还来不及从云端获取到DID，则APP得到的DID为空。

SDK的设备配置接口如果超时时间还未结束，无法进行下一次配置。此外，因为设备配置成功的广播包只有APP连到同一路由上才能收取，因此这个超时时间应该预留出APP连接路由器的时间。

需要注意的是，如果配置上线的设备不是APP要获取的产品类型，该设备就不会出现在设备列表中。

### 3.1.1 创建DeviceConfig对象

    【示例代码】
    public DeviceConfig(Context ctx,IDeviceConfigListener iConfig)
    参数说明
    ctx：上下文
    IdeviceConfigListener：配置是否成功回调接口
    
### 3.1.1 设置回调函数

    【示例代码】
    @Override
	public void didSetDeviceOnboarding(GizWifiErrorCode result, String mac,
			String did, String productKey) {
		if (GizWifiErrorCode.GIZ_SDK_DEVICE_CONFIG_IS_RUNNING == result) {
			return;
		} 
		if (result == GizWifiErrorCode.GIZ_SDK_SUCCESS) { 
		    //入网成功
		} else { 
		    //入网失败
		} 
	} 
	
### 3.1.1 设置密码并开始入网

    【示例代码】
    deviceConfig.setPwdSSID(String workSSID, String workSSIDPsw);
	deviceConfig.startAirlink(String workSSID,String  workSSIDPsw);
	参数说明：
    workSSID ：wifi 设备的ssid
    workSSIDPsw ：wifi 密码
    
# 4.设备发现

## 4.1设备发现和订阅部分

### 4.1.1设备发现
APP设置好监听，启动SDK后，就可以收到SDK的设备列表推送。每次局域网设备或者用户绑定设备发生变化时，SDK都会主动上报最新的设备列表。设备断电再上电、有新设备上线等都会触发设备列表发生变化。用户登录后，SDK会主动把用户已绑定的设备列表上报给APP，绑定设备在不同的手机上登录帐号都可获取到。

如果APP想要刷新绑定设备列表，可以调用绑定设备列表接口，同时可以指定自己关心的产品类型标识，SDK会把筛选后的设备列表返回给APP。
SDK提供设备列表缓存，设备列表中的设备对象在整个APP生命周期中一直有效。缓存的设备列表会与当前最新的已发现设备同步更新。

    【示例代码】
    DeviceManager mDeviceManager = DeviceManager.instanceDeviceManager(getApplicationContext());
    //设置设备发现的监听
    mDeviceManager.setGizWifiCallBack(new GizWifiCallBack() {
        @Override
        public void discoveredrCb(GizWifiErrorCode result,java.util.List<GizWifiDevice> deviceList) {
            switch (result) {
                case GIZ_SDK_SUCCESS:
                    //实时刷新
                    update(deviceList);
                    break;
                default:
                    break;
            }
        }
    });
    //获取设备列表
    mDeviceManager.getCanUseGizWifiDevice()；
    
### 4.1.2 设备订阅和绑定
APP得到设备列表后，给设备设置监听后，可以订阅设备。已订阅的设备将被自动绑定和自动登录，设备登录成功后会主动上报最新状态。

自动绑定仅限于局域网设备。对于无法在局域网内发现的设备，APP可以通过手动绑定的方式完成绑定。绑定成功的设备，需要订阅后才能使用。


解除订阅的设备，连接会被断开，不能再继续下发控制指令了。

**所有通过SDK得到的设备，都可以订阅，订阅结果通过回调返回。订阅成功的设备，要在其网络状态变为可控时才能查询状态和下发控制指令。**

    【示例代码】
    // 以设备列表中的第一个设备实例为例，为其设置监听
    GizWifiDevice mDevice = null;
    for (int i = 0; i < deviceList.size(); i++) {
        mDevice = deviceList[0];
        mDevice.setListener(mListener);
        mDevice.setSubscribe(true);
        break;
    }
    
### 4.1.3 设备解绑
已绑定的设备可以解绑，解绑需要APP调用接口完成操作，SDK不支持自动解绑。对于已订阅的设备，解绑成功时会被解除订阅，同时断开设备连接，设备状态也不会再主动上报了。设备解绑后，APP刷新绑定设备列表时就得不到该设备了。

    【示例代码】
    GizWifiDevice mGizWifiDevice = wifiDevices.get(position);
    // 已经绑定的设备才去解绑
    if (mGizWifiDevice.isBind()) {
        // 解绑该设备 
        mDeviceManager.unbindDevice(mGizWifiDevice.etDid()); update(mDeviceManager.getCanUseGizWifiDevice());
    } else {
        toast("该设备未绑定");
    }
    
# 5.遥控器数据下载
## 5.1 初始化
在下载遥控器数据之前，要创建遥控云接口对象，且需要在下载数据之前需要设置设备ID，用哪个设备去下载。

    【示例代码】
    // 遥控云数据接口分装对象对象
    ykanInterface = new YkanIRInterfaceImpl(getApplicationContext());
    //下载数据之前需要设置设备ID，用哪个设备去下载
    YkanSDKManager.getInstance().setDeviceId(GizWifiDevice.getDid());
    
## 5.2 获取遥控云所有的设备类型   

    【示例代码】
    /**
    * @param mac：设备Mac地址
    * @param listener:http请求回调方法
    */
    ykanInterface.getDeviceType(currGizWifiDevice.getMacAddress(), new YKanHttpListener() {
        @Override
        public void onSuccess(BaseResult baseResult) {
            DeviceTypeResult deviceResult = (DeviceTypeResult) baseResult;
            ...
        }
        @Override
        public void onFail(YKError ykError) {
            Log.e(TAG, "ykError:" + ykError.toString());
        }
    });
    
## 5.3 获取设备类型下面的所有品牌   

    【示例代码】
    /**
     * @param mac:设备Mac地址
     * @param type：设备型号
     * @param listener:http请求回调方法
     */
    ykanInterface.getBrandsByType(currGizWifiDevice.getMacAddress(), currDeviceType.getTid(), new YKanHttpListener() {
        @Override
        public void onSuccess(BaseResult baseResult) {
            BrandResult brandResult = (BrandResult) baseResult;
        }
        @Override
        public void onFail(YKError ykError) {
            Log.e(TAG, "ykError:" + ykError.toString());
        }
    });

## 5.3 根据品牌id和设备类型获取匹配的遥控器对象集合   

    【示例代码】
    /**
     * @param mac:设备Mac地址
     * @param bid:品牌ID
     * @param type:设备类型ID
     * @param listener:http请求回调方法
     */
     ykanInterface.getRemoteMatched(currGizWifiDevice.getMacAddress(),currBrand.getBid(), currDeviceType.getTid(), new YKanHttpListener() {
        @Override
        public void onSuccess(BaseResult baseResult) {
            controlResult = (MatchRemoteControlResult) baseResult;
        }
        @Override
        public void onFail(YKError ykError) {
            Log.e(TAG, "ykError:" + ykError.toString());
        }
    });
    
## 5.4 根据遥控ID获取遥控器相关详细信息 

    【示例代码】
    /**
     * @param mac:设备Mac地址
     * @param rcID:遥控器ID
     * @param listener:http请求回调方法
     */
     ykanInterface.getRemoteDetails(currGizWifiDevice.getMacAddress(), currRemoteControl.getRid(), new YKanHttpListener() {
        @Override
        public void onSuccess(BaseResult baseResult) {
            if (baseResult != null) {
                remoteControl = (RemoteControl) baseResult;
            }
        }
        @Override
        public void onFail(YKError ykError) {
            Log.e(TAG, "ykError:" + ykError.toString());
        }
    });
    
# 6.码库的使用与红外码学习

## 6.1 码库的使用
### 6.1.1 创建设备的控制器

    【示例代码】
    参数说明
    ctx  :上下文
    GizWifiDevice：当前使用的遥控中心
    IdeviceControllerListener：需要回调监听
    DeviceController driverControl = new DeviceController(Context ctx, GizWifiDevice device, IDeviceControllerListener listener);
    
    public interface IDeviceControllerListener {
        public void didUpdateNetStatus(GizWifiDevice device, GizWifiDeviceNetStatus netStatus) {
            switch (device.getNetStatus()) {
                case GizDeviceOffline:
                    Logger.d(TAG, "设备下线");
                    break;
                case GizDeviceOnline:
                    Logger.d(TAG, "设备上线");
                    break;
                default:
                    break;
            }
        }

        public void didGetHardwareInfo(GizWifiErrorCode result, GizWifiDevice device, ConcurrentHashMap<String, String> hardwareInfo) {
            Logger.d(TAG, "获取设备信息 :");
            if (GizWifiErrorCode.GIZ_SDK_SUCCESS == result) {
                Logger.d(TAG, "获取设备信息 : hardwareInfo :" + hardwareInfo);
            } else {
            }
        }
    
        public void didSetCustomInfo(GizWifiErrorCode result, GizWifiDevice device) {
            Logger.d(TAG, "自定义设备信息回调");
            if (GizWifiErrorCode.GIZ_SDK_SUCCESS == result) {
                Logger.d(TAG, "自定义设备信息成功");
            }
        }
    }

### 6.1.1 发送红外码
根据之前下载的红外遥控码，通过设备控制器就能将红外码发送到遥控中心。

    【示例代码】
    driverControl.sendCMD(code);
    
## 6.2 红外码学习
### 6.2.1 设置回调函数
在学习之前需要初始化,把监听接口传入，在回调函数里面，如果学习成功，会有相应的数据返回，用户可以把学习到的红外码保存下来。

    【示例代码】
    //设置回调函数
    DeviceController. initLearn(LearnCodeListener)；
    
    public interface LearnCodeListener {
        /**
         * 接收数据
         */
        public void didReceiveData(DeviceDataStatus dataStatus, String data) {
            // TODO Auto-generated method stub
            switch (dataStatus) {
                case DATA_LEARNING_SUCCESS://学习成功
                    String studyValue = data;//data 表示学习接收到的数据
                    break;
                case DATA_LEARNING_FAILED://学习失败
                    break;
                case DATA_SEND_OK:
                    if (data != null && data.startsWith("YK")) {
                        Logger.d(TAG, "发送成功 " + data);
                    } else {
                    }
                    break;
                default:
                    break;
            }
        }
    }
    
### 6.2.2 发送学习指令
遥控中心接收到App发送过来的学习指令后会进入慢闪状态，学习成功后遥控中心会停止闪烁。

    【示例代码】
    //开始学习。
    driverControl.startLearn();    