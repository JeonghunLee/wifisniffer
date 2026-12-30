#  WiFi Sniffer with USB Gadget

<br/>

A WiFi packet sniffer for ESP32-S3 based on ESP-IDF 5.4 that captures WiFi packets in promiscuous mode and streams them via USB CDC-ACM interface.

<br/>

## Features

- **WiFi Packet Sniffing**: Captures WiFi management, control, and data frames in promiscuous mode
- **USB Gadget Interface**: Outputs captured packets via USB CDC-ACM (appears as a serial port)
- **Channel Hopping**: Automatically cycles through WiFi channels 1-13   ---> 좀 후에 HT20/40 확인 후    
- **ESP-IDF 5.4**: Built with the latest ESP-IDF framework
- **ESP32-S3 Support**: Optimized for ESP32-S3 with native USB support


## Github-Manual   

<br/>

* WIFI Sniffer Manaul   
    * [ESP32-S3 WIFI Sniffer](docs/index_mkdocs.md)      

* Wireshark Example 
    * [Wireshark WIFI Sniffer](docs/wireshark_0.md)      

<br/>

## Documentation  


<br/>

* **Manual-1 (ReadTheDocs)**  
    * Github and ReadTheDocs 연결사용     
    * Shpinx only 
    * [DOC: wifisniffer Manaul](https://wifisniffer.readthedocs.io/ko/latest/)          

> [!NOTE]  
> Sometimes, Not working properly ReadTheDocs Site (HTTP Server Problem) 
>

현재 아래와 같이 2가지를 다 지원하지만, 현재는 Sphinx로 동작    
```
.readthedocs.yml  // Currently, Sphinx Mode
.readthedocs_mkdocs.yml  // Backup Mkdocs Mode 
.readthedocs_sphinx.yml // Backup Sphinx Mode 
```

```
docs/index.rst // Sphinx Mode 일때만 사용   
docs/conf.py   // Sphinx Mode 일때만 사용 (반드시 index.rst 과 같이 확인, 다양한 기능을 넣기 위해 좀 복잡함)     
```

<br/>
<br/>

* **Manual-2 (Mkdocs based on Github Pages)**            
    * Github Pages only 
    * Mkdocs only (Material)        
    * [DOC: Github Pages](https://jeonghunlee.github.io/wifisniffer/)   

<br/>

sphinx 와 동시에 지원하다보니, index.rst 충돌문제로 index_mkdoc.md -> index.md 변경           
```
mkdocs_githubaction.yml // Github Action 에서 실제 사용하는 mkdocs.yml 
mkdocs.yml          // Local 에서만 사용하며, TEST 용   
```

<br/>
<br/>

* ReadME TEST  
    * 좋은 것 같은데, 무료에서는 좀 한계가 있는 듯해서 아래에서 멈춤      
    * Github 연결은 되나 Sync는 유료    
    * Landing Page 하려면 유료   
    * [Web: wifisniffer 실패](https://wifi-sniffer.readme.io/)

<br/>

## Github Code Review and Pull Request 

<br/>

Github Project 기반의 Issue 와 Code Review/Pull Request 진행    

<br/>

* Github Template Manual   
    * [Issue and Pull Request templates](https://github.blog/developer-skills/github/issue-and-pull-request-templates/)
        * github/ISSUE_TEMPLATE   
        * github/PULL_REQUEST_TEMPLATE or PULL_REQUEST_TEMPLATE.md
    * [Copilot Code Review](https://docs.github.com/ko/copilot/tutorials/review-ai-generated-code)    


Github Manual 반드시 확인   

<br/>


* Check Repository    
    * [Discussions](https://github.com/JeonghunLee/wifisniffer/discussions)    
    * [Insights->Community Standards](https://github.com/JeonghunLee/wifisniffer/community)     
        * check your templates   
    * [Security->dependabot](https://github.com/JeonghunLee/wifisniffer/security)   

<br/>
   
Discussion TEST 와 각 새로 나온 Github 기능 및 기본 Template 확인    

<br/>



* Github Copilot Manual     
    [Github Copilot](https://docs.github.com/ko/copilot)  
    [Templates](https://docs.github.com/ko/copilot/tutorials/copilot-chat-cookbook/communicate-effectively/creating-templates)
 


<br/>

* Good Opensource Example   
    * https://github.com/vllm-project/vllm        
    * ISSUE_TEMPLATE : https://github.com/vllm-project/vllm/tree/main/.github/ISSUE_TEMPLATE   
    * PULL_REQUEST_TEMPLATE: https://github.com/vllm-project/vllm/blob/main/.github/PULL_REQUEST_TEMPLATE.md
    * CODEOWNERS : https://github.com/vllm-project/vllm/blob/main/.github/CODEOWNERS   
    * Options: 
        * dependabot.yml : https://github.com/vllm-project/vllm/blob/main/.github/dependabot.yml   
        
<br/>


<br/>



<br/>


## Branchs 

<br/>

- [Main Branch](https://github.com/JeonghunLee/wifisniffer/tree/main)

<br/>

* Copilot Branch TEST  
    [Copilot test1](https://github.com/JeonghunLee/wifisniffer/tree/copilot/create-wifi-sniffer-esp32-s3)               
    [Copilot test2](https://github.com/JeonghunLee/wifisniffer/tree/copilot/create-wifi-sniffer-usb-gadget)                       

<br/>

## License

**Copyright © 2025-2026 Jeonghun Lee.** 이 프로젝트는 **[Apache License 2.0](LICENSE)** (`Apache-2.0`)을 따릅니다. 펌웨어, 수신 스크립트, 문서가 모두 포함됩니다.

| 할 수 있는 일 | 조건 |
| :--- | :--- |
| **사용**: 회사와 상용 제품에서도 가능 | 없음 |
| **수정**: 개인 또는 회사 내부 사용 | 없음 |
| **배포**: 소스 또는 빌드한 펌웨어, 수정본, 유료 배포도 가능 | 라이선스 본문을 함께 제공. 소스를 배포하면 저작권 표시를 유지하고, 수정한 파일에 수정했다고 표시 |
| **자신의 펌웨어나 제품에 넣기** | 위와 같음. **자신의 소스는 공개하지 않아도 되고**, 다른 라이선스를 써도 됨 |
| 기여자의 **특허** 사용 | 이 코드에 필요한 특허는 무료로 허용. 이 코드가 특허를 침해한다고 소송을 걸면 그 권리가 끝남 |

| 함께 빌드되는 것 | 라이선스 |
| :--- | :--- |
| ESP-IDF | Apache-2.0. 그 안의 일부 구성 요소는 각각의 라이선스 |
| `espressif/esp_tinyusb` | Apache-2.0 |
| `espressif/tinyusb` | MIT |
| Wireshark, Python 패키지, 문서 도구 | 각각의 라이선스. 펌웨어에는 들어가지 않음 |

빌드한 펌웨어를 배포할 때는 ESP-IDF와 TinyUSB의 저작권 표시와 라이선스 본문도 함께 제공해야 합니다.

**보증 없음:** 프로그램은 있는 그대로 제공됩니다(라이선스 7조, 8조). 다른 사람의 Wi-Fi 통신을 수집하는 것은 법으로 제한될 수 있으므로, 허가받은 네트워크에서만 사용하세요.
