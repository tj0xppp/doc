##### 코드 수정
###### 코드 경로 
- svn://linux.rootech.com/A2500/trunk/linux/masterCPU/application/componentLibrary/module_update

###### main.cpp 수정
```CPP
void print_ussage_and_exit(void)
{
    printf("usage : module_update <a2500dsp | a2550cm | a2550cm_22f | a2550cms_2p | a2550cms_zm | a2550zm | a2550gw | a2550dcm | a2550temp | a2550sal | a2550cmdr | a2550vol | a2550io | a2550mvm_main | a2550mvm_sub | a2550gas | tsen> <boot | app> <update_file>\n");

    exit(0);
}
```
위 함수의 `printf`에 추가하고자 하는 모듈의 이름 추가



###### module_update.h 수정
```CPP
#define DEVICE_NAME_A2550_GAS      "a2550gas"
```
추가할 모듈 이름 정의 [[#main.cpp 수정]]에서 추가한 모듈 이름과 동일하게 작성, 모듈 코드(`system_information.c`의 `#define FW_NAME`)에도 동일하게 작성해야 한다. 

###### updater.h 수정
```cpp
typedef enum {
    FW_TYPE__CM = 0,
    FW_TYPE__RESERVED,
    FW_TYPE__TEMP,
    FW_TYPE__GW,
    FW_TYPE__DCM,
    FW_TYPE__CM_K22F,
    FW_TYPE__CMS_ZM,
    FW_TYPE__CMDR,
    FW_TYPE__SAL,
    FW_TYPE__CMS_2P,
    FW_TYPE__DSP = 100,
    FW_TYPE__IO  = 200,
    FW_TYPE__MVM,
    FW_TYPE__VOL,
    FW_TYPE__GAS,
} module_fw_type_t;
```
enum 맨 아래에 추가할 모듈타입 추가, 모듈코드의 `fw_type.h`에 정의한 번호와 동일해야 한다. 

###### module_update.cpp 수정
```cpp
int module_update(const char* device_name, const char* target_name, const char* file_name)
{
    update_target_t target;
    updater* instance;
    std::vector<int> module_type;

    make_char_device_file("/root/dsp0", 202);
    
    if (access(file_name, F_OK) != 0) {
        return -1;
    }

    module_type.clear();

    if (strcmp(device_name, DEVICE_NAME_A2500DSP) == 0) {
        instance = dsp_updater::get_instance();
        module_type.push_back(FW_TYPE__DSP);
    } else if (strcmp(device_name, DEVICE_NAME_A2550CM) == 0) {
        instance = a2550_updater::get_instance();
        module_type.push_back(FW_TYPE__CM);
    } else if (strcmp(device_name, DEVICE_NAME_A2550CM_K22F) == 0) {
        instance = a2550_updater::get_instance();
        instance->device_type_name = "A2550CM 22F";
        module_type.push_back(FW_TYPE__CM_K22F);
    }  // 생략
    //.
    //.
    //.
    // GAS 모듈 추가 
	} else if (strcmp(device_name, DEVICE_NAME_A2550GAS) == 0) {
        instance = zm_updater::get_instance();
        instance->device_type_name = "A2550GAS";
        module_type.push_back(FW_TYPE__GAS);
    }
    else if (strcmp(device_name, DEVICE_NAME_TSEN) == 0) {
        instance = tsen_updater::get_instance();
        module_type.push_back(FW_TYPE__TEMP);
    } else {
        return -1;
    }
```

---
##### 컴파일 
- 개발서버(10.10.20.23)에서 컴파일
- 개인 개발서버 최상위 디렉토리에 있는 `exec_my_dev_server` 실행
- module_update 코드가 있는 디렉토리로 이동
- `make`, 명령으로 build 후 `make tool` 명령으로 module_update 실행파일 생성
- module_update 실행 파일을 `/tftpboot/tjpark` 경로로 복사
```
cp module_update /tftpboot/tjpark
```
- a2500 장치에 접속해 module_update 파일 이동
```
tftp -g -r /tjpark/module_update 10.10.20.23
```


##### 모듈 업데이트 주의사항
- 65001 번지를 통해 boot <-> app 전환이 정상적으로 이뤄지는지 확인한다.
```
rwr 0 1 65001 0
100
```
- app에서 boot로 전환 

```
rwr 0 1 65001 0
0
```
- boot에서 app으로 전환

- booting.c에서 활성화 시킨 모든 Peripheral을 비활성화 처리 해줘야 한다.


