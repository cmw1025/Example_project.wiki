
# 서론
### 가상공간을 이용하여 직무교육을 받을 수 있는 어플리케이션
* 같은 교육 시스템으로 직무 교육을 받고 있는 장애인들 

우리나라 발달 장애인은 19세 이하 장애인 중 62.84%, 20~29세 청년기 장애인 중 49.5%를 차지하는 등 학령기 및 청년기 장애인의 주축을 이루고 있습니다. 장애인 경제활동 실태조사 결과에 의하면 발달장애인 실업률은 13.2%로 15세 이상 기준 전체 장애인 실업률 5.9%에 비해 2배 이상 높고 평생교육 및 직업능력개발에 관한 욕구가 강한것으로 나타났습니다.

![](https://drive.google.com/uc?id=0ByulzJ8fp_0ldktNMDlDZ3NVOFE)

하지만 정작 장애인들을 위한 직업교육 훈련기관은 일자리를 원하는 장애인들의 수에 비하면 턱없이 부족하였습니다.

![](https://drive.google.com/uc?id=0ByulzJ8fp_0lTkpNYWExcHE3bDA)

지역 주민들의 직업능력개발훈련센터 건립 조차 반대하는 상황이 발생하고 있고,
장애인들을 위한 직업교육 훈련기관도 설립이 되었어도, 정작 해당 시스템들이 일반인들이 배우는 교육 시스템들과 차이가 나지 않는 것이 현실이었습니다. 일반 사람들의 경우에는 크게 어려움이 없지만, 정신 장애인이나 발달 장애인들에 경우에는 기존과 같은 직무교육은 그들에게 비효율적인 직무교육 시스템일 수 밖에 없습니다. 하지만 몇몇의 교육장에서는 그들을 위해서 1:1 직무교육을 담당하고, 그곳에 들어가는 기자재와, 인건비들이 큰 부담으로 직면해 왔습니다. 장애인들을 바리스타로 양성하는 히즈빈스의 경우에는 그것들을 감수하고 최소 6개월부터 길게는 2년 까지 장애인들을 맡아서 바리스타로 양성하고 있는데요. 그분들의 이야기에 따르면 장애인 한사람을 교육하는데 비용의 부담이 상당히 크다고 합니다. 그 밖에도 다양한 곳에서 장애인들의 직무교육을 담당하고 있지만, 크게 달라지지 않고 기존의 직무 교육 시스템으로 일반인들이 받는 교육과 같은 방식으로 교육을 받으면서 비효율적인 과정을 거치고 있습니다. 정신, 발달장애인의 경우 일반인에 비해 교육 학습속도가 더디기 때문에 반복학습과 맞춤형 직업 훈련이 필수적이었습니다. 그래서 이러한 상황에서 저희 팀은 일반적인 직무교육과 다른 시스템의 필요성을 느꼈습니다

그래서 저희는 이 부분들을 극복하기 위하여 어떻게 하면 효율적인 교육 시스템을 만들 수 있을까 고민해 보았습니다. 

###
# 본론 
### 프로젝트 핵심 알고리즘
* 가상공간에 물체는 어떻게 만들까? 

3D Object 띄우기 입니다.
360도 가상 공간을 만들었습니다. 그러면 그 안에서 상호작용 할 수 있는 물체들이 있어야 하지 않을까요? 저희가 이번에 알아볼 것은 Object 띄우기 입니다. Object의 종류는 다양합니다. 우리가 헤드트레킹 클릭기능을 통해 상호작용할 슬라이드나, 메뉴, 설정, 그리고 커피 머신 등의 각종 기기들을 컨트롤 할 수 있게 대상을 만들 수 있습니다. Object의 종류가 다양하듯이 Object를 띄우는 방법도 다양합니다. 그 중에서 우리는 대표적으로 슬라이더를 만들어 보겠습니다.

![](https://drive.google.com/uc?id=0ByulzJ8fp_0lTDJIVFJBa0h1T1E)

유니티의 첫 화면입니다. 여기에서 아래 화면과 같이 오른쪽 클릭을 하면 유니티가 제공하는 기능들이 나열되어 있습니다. 여기에서 유니티에서 제공하는 UI 기능에 들어갑니다. 그러면 그 안에 TEXT, IMAGE, BUTTON, SLIDER, CANVAS 등등 여러가지의 UI로 나타낼 수 있는 오브젝트들이 있습니다.  예를 들어 SLIDER를 클릭해보겠습니다. 그러면 화면에 가로막대기가 하나 생깁니다. 이 가로막대기는 마우스를 활용하여, 포토샵을 이용하는 것과 같이 쉽게 줄이고 늘이고, 넓히고, 좁힐 수 있습니다. 저희는 지금 다음 화면으로 이동하려는 수단을 만들었습니다. 단순한 껍데기 뿐이지요. 시각적으로는 게이지처럼 생긴 막대기가 보일지 모르겠지만, 작동은 전혀 안되는 상태입니다.

![](https://drive.google.com/uc?id=0ByulzJ8fp_0ldGNvcEVCaks2Qlk)

![](https://drive.google.com/uc?id=0ByulzJ8fp_0lTkpJRXZjNFVZQ3M)

다음으로 막대기 오브젝트를 클릭하게 되시면, 왼쪽 사진과 같은 SLIDER에 대한 기능들이 나타나게 됩니다. 여기를 보시면 먼저, RECT TRANSFORM는 오브젝트의 위치를 값으로 입력할 수 있는 기능이 제공됩니다. 원하는 위치에 값을 입력하여 오브젝트를 놓을 수 있습니다. 그 안에 ROTATION은 오브젝트의 회전을 말할 수 있는데요, X, Y, Z 축으로 자유롭게 회전 시킬 수 있습니다. 다음으로 저희가 볼 것은 TARGET GRAPIC 과 MIN, MAX VALUE 입니다. TARGET GRAPIC은 말그대로 오브젝트에 띄울 그래픽을 선택하는 것이고, 그래픽은 외부에서 가져오든 자신이 만든 그래픽을 사용하든 자유롭게 사용할 수 있습니다. 그리고 MIN, VAX VALUE는 슬라이드의 GAGE가 차는 값의 기준인데요. MIN은 시작을 의미하며, MAX는 끝을 의미합니다. 보통 각각 0과 1로 기본적으로 입력이 되어 있습니다. 그러면 나머지 밑에 있는 VALUE 값은 0에서 1부터 게이지가 차는 것으로 알 수 있을 것입니다. 
지금까지의 방법으로 3D Object는 Unity를 처음 접하는 사람들이라도 쉽게 만들 수 있습니다. 
다음으로 넘어가서 특정한 Object를 바라보았을 때, 다음 Scene으로 넘어가는 화면전환을 알아 보겠습니다. 

* 가상공간 안에서 화면은 어떻게 넘어가나요?

지금까지 우리는 Unity 내에서 Object를 생성하는 방법을 살펴보았습니다. 이제는 방금까지의 슬라이더 Object를 기준으로 해서 다음 장면으로 넘어가기 위한 스크립트를 살펴보겠습니다.
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;

public class Progress_0_1 : MonoBehaviour
{
    private bool gazedAt = false;
    private float gazedTime = 2.0f;
    private float timer = 0.0f;
    private Slider slider = null;

    public Slider slide;

    void Start ()
    {

        slider = GetComponent<Slider>();
        slider.value = 0;
        //slide = GameObject.Find("Popup_Slider").GetComponent<Slider>();
    }


    void Update()
    {

        if (gazedAt)
        {
            timer += Time.deltaTime;

            if (slider.value >= 1.0f)
            {


                SceneManager.LoadScene(5);
                timer = 0.0f;

            }
        }
        else
        {
            timer = 0.0f;
        }

        slider.value = timer / gazedTime;
    }

 public void PointerEnter()
    {
        gazedAt = true;
        //Debug.Log("Hello");

    }

    public void PointerExit()
    {
        gazedAt = false;
        //Debug.Log("Bye");
    }
}
```
앞서 보신 스크립트는 다음 화면으로 넘어가는 기본적인 C#코드입니다.
유니티가 지원하는 언어는 세 가지가 있습니다. 바로 Boo, C#, JavaScript가 있는데요. 그 중에서 대부분의 사람들이 유니티를 만지면서 사용하는 언어는 C#입니다. 위 사진에서 보시는 것과 같이 저희도 C#을 사용하고 있는데요. 유니티는 실제로 이것으로 먹고사는 개발자들도 유니티의 수많은 기능들에 대해서 다 알지 못하고 있습니다. 그만큼 저희가 생각하고 있는 것보다 유용하게 사용할 수 있는 부분이 엄청 많다는 의미입니다. 그 중에 저희는 우주의 티끌 한 부분을 익히고 있는 겁니다. 다시 코드를 보시면서 설명해드리자면, 보통 유니티에서 시작되는 코드가 있습니다. 바로 Start 함수와 Update함수 입니다. 
```
void Start()
{
}
```
Start 함수는 유니티에서 자신이 진행하고, 만든 앱이나 프로그램이 시작되고 딱 한번 실행이 되는 함수입니다. 
```
void Update()
{
}
```
그리고 Update함수는 매 프레임마다 동작하는 함수 입니다. C로 치면 무한루프와 같은 기능이지요. 
```void Start()
{
slider = GetComponent<Slider>();
slider.value = 0;
}
```
Start 함수에서 보시면 slider = GetComponent<Slider>();, slider.value = 0; 이 있습니다. 첫 번째는 우리가 유니티에서 만든 슬라이더를 변수화 시켜주는 것인데요. 유니티와 C#에서 제공하는 변수선언방법 입니다. 그리고 두 번째는 그 변수의 value 값을 0으로 초기화 시켜 주겠다는 의미입니다. 일반적인 변수를 선언하고 초기화하는 작업과 동일하지요. 
```
void Update()
    {

        if (gazedAt)
        {
            timer += Time.deltaTime;

            if (slider.value >= 1.0f)
            {


                SceneManager.LoadScene(5);
                timer = 0.0f;

            }
        }
        else
        {
            timer = 0.0f;
        }

        slider.value = timer / gazedTime;
    }
```
다음으로 update 함수 안에는 if문을 활용한 조건문이 있습니다. GazedAt이 참이면, 타이머가 돌아가고, 거기에서 슬라이더의 value 값이 1이상일 때, SceneManager.LoadScene(1); 함수가 실행이 됩니다. 이 함수는 화면을 다음 화면으로 넘겨준다는 의미입니다. 그리고 타이머는 다시 0으로 초기화를 해주고 조건문을 빠져 나옵니다. 슬라이더 게이지가 차는 시간은 slider.value = timer / gazedTime 에서 만들어 집니다. 만약 GazedTime을 몇 초로 정의하는 가에 따라서 화면이 전환되는데 까지 시간이 결정이 됩니다.

###
# 본론 3-2
### 컨텐츠 설명

지금까지 우리는 음료제작 교육에 대해서 살펴보았습니다. 다음으로는 음료제작과정이 아닌 주문을 받고 계산하는 방법, 그리고 돌발상황이 일어날 수 있는 컴플레인 상황들을 포함하고 있는 서비스 교육 컨텐츠를 살펴 보겠습니다.
서비스 교육 컨텐츠는 주문 받기, 주문 메뉴가 나왔을 때, 주문이 까다로울 때, 이물질이 들어갔을 때, 주문을 잘못 받았을 때, 포스기 사용하는 방법 등 크게 6가지로 구성되어 있습니다.

![](https://drive.google.com/uc?id=0ByulzJ8fp_0lQnRkUFNXcmhMVWs)

서비스 교육 컨텐츠를 실행하기 위해서 Service Education 이라는 슬라이드를 바라봅니다. 
슬라이드를 들어가는 방법은 위에서 설명해 드린 화면전환 알고리즘의 원리로 동일하게 실행합니다. 
그 다음에는 주문을 받는 ‘order’ 파트와 돌발상황에 대한 ‘complain’ 파트가 있습니다. 자신이 원하는 파트를 선택하여 들어갑니다. 자신이 원하는 파트를 선택을 하게 되면 you tube 채널로 연결이 되어서 바로 해당하는 영상을 볼 수 있게 됩니다.

![](https://drive.google.com/uc?id=0ByulzJ8fp_0ldXgxbDRjYWRBc0k)

화면과 같이 해당 영상이 핸드폰을 구글 카드보드안에 결합하면 360화면으로 재생이 됩니다.
해당 서비스 교육 영상들은 손님들을 어떻게 대하는지를 중점으로 소개합니다. You tube 를 통하여 영상을 시청한 후에는 다시 본 어플리케이션으로 돌아와서 해당 영상에 대한 교육 확인으로 간단한 퀴즈 문제를 풀게 됩니다. 4지선다로 한 서비스 교육 당 총 3문제로 이루어져 있습니다. 

![](https://drive.google.com/uc?id=0ByulzJ8fp_0lXzV4TEhWYXBHMWc)

문제를 모두 푼 후에는 바로 정답이 나오게 되고, 자신의 현재 수준을 알려 줍니다. 만약 일정 문제를 통과하지 못하는 경우에는 교육에 대한 패널티로 재수강해야 하는 규정이 있습니다. 물론 모두 문제를 맞추고 통과를 해도 자유롭게 반복 교육을 지원합니다. 

 
