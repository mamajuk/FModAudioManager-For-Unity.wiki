# Before Use

## 1. Required Configuration

${\textsf{\color{#50bcdf}FModAudioManager}}$는 기본적으로 [FMod for unity](https://github.com/fmod/fmod-for-unity)를 필요로 합니다. 따라서 **Package Manager** 를 통해 **FMod for Unity** 를 프로젝트에 적용해야 합니다. 그런 다음 **Scene** 에서 기존 **Unity Audio API** 관련 컴포넌트들을 모두 제거하고, 원하는 ${\textsf{\color{#50bcdf}GameObject}}$에 ${\textsf{\color{#50bcdf}FModAudioManager}}$ 컴포넌트를 부착합니다. ( ${\textsf{\color{#50bcdf}FModAudioManager}}$는 **Scene** 이동으로 파괴되지 않으며, 복수로 존재할 수 없는 컴포넌트입니다. ) 또한 **3D Event** 를 사용할 경우 ${\textsf{\color{#50bcdf}FMOD Studio Listener}}$도 부착합니다.
<table><tr>
<td><img width="600px" src="https://github.com/mamajuk/FModAudioManager-For-Unity/blob/main/Wiki_Data/wiki_image(1).png?raw=true"></td>
<td><img src="https://github.com/mamajuk/FModAudioManager-For-Unity/blob/main/Wiki_Data/wiki_image(2).png?raw=true"></td>
</tr></table>

## 2. Connect with FMOD Studio Project
이제 사용할 **FMOD Studio Project**를 **Unity Project**와 연결할 차례입니다. 메뉴창에서 **FMOD > FMOD Audio Settings**를 눌러 **FMODAudioSettings Editor**를 화면에 띄웁니다. 그리고 **FMODAudioSettings Editor** 상단에 존재하는 돋보기 버튼을 눌러 원하는 **FMOD Studio Project** 의 **.fsPro** 파일을 선택하는 것으로 간단하게 연결할 수 있습니다. 참고로 **FMOD Studio** 아이콘이 새겨진 버튼을 누르면 연결된 **FMOD Studio Project**에 빠르게 접근할 수 있습니다.

<table><tr><td>
<img src="https://github.com/mamajuk/FModAudioManager/blob/main/Readmy_Data/Readmy_ConnectFModProject.gif?raw=true">
</td></tr></table>


## 3. Creating Enums and Structs

<table><tr><td>
<img src="https://github.com/mamajuk/FModAudioManager/blob/main/Readmy_Data/Readmy_LoadedStudioData.gif?raw=true">
</td></tr></table>

**FModAudioSettings Editor** 상단의 **Load Studio Settings** 버튼을 눌러 연결된 **FMod Studio Project** 로부터 모든 데이터를 불러옵니다. **FMODAudioSettings Editor** 표시된 정보들을 통해 불러온 데이터들이 정확한지 확인한 후, **Save Settings and Create Enums** 버튼을 누르면 ```FModAudioManager``` 에서 사용할 수 있는 열거형 및 구조체가 작성되며, **Unity Engine** 에서 이에 대한 컴파일을 진행합니다. 위 과정을 통해 생성된 **열거형**과 **구조체**는 다음과 같습니다:

------------------------------------------------------------------------

${\textsf{\color{green}FModBusType}}$: <br/>**Bus**들을 나타내는 열거형입니다.<br/><br/>
${\textsf{\color{green}FModBankType}}$: <br/>**Bank**들을 나타내는 열거형입니다.<br/><br/>
${\textsf{\color{green}FModGlobalParamType}}$: <br/>**Global Parameter**들을 나타내는 열거형입니다.<br/><br/>
${\textsf{\color{green}FModLocalParamType}}$: <br/>**Local Parameter**들을 나타내는 열거형입니다.<br/><br/>
${\textsf{\color{#8CF562}FModParamLabel}}$: <br/>**Parameter**들의 **labled** 값이 보관된 구조체입니다.<br/><br/>
${\textsf{\color{#8CF562}FModParamValueRange}}$: <br/>**Parameter**들의 **Min**, **Max** 값이 보관된 구조체입니다.<br/><br/>
${\textsf{\color{green}FModBGMEventType}}$: <br/>**루트폴더** 이름이 **BGM**인 **Event**들을 나타내는 열거형입니다.<br/><br/>
${\textsf{\color{green}FModSFXEventType}}$: <br/>**루트폴더** 이름이 **SFX**인 **Event**들을 나타내는 열거형입니다.<br/><br/>
${\textsf{\color{green}FModNoGroupEventType}}$: <br/>**BGM**, **SFX**로 분류되지 못한 **Event**들을 나타내는 열거형입니다.<br/><br/>

( ※루트폴더 이름은 **FModAudioSettings Editor** 에서 **FMod Events > EventGroup RootFolder Settings** 를 통해 변경할 수 있습니다. )<br/>
( ※ **Event**, **Bus**, **Parameter** 는 각각의 경로를 기반으로 이름이 결정됩니다. )

------------------------------------------------------------------------

이후 **FMOD Studio Project** 에서 새로운 리소스가 추가 및 변경이 된다면, 위 과정을 통해 **열거형**, **구조체**를 갱신하면 됩니다. **Visual Studio** 와 같은 IDE를 통해 **C# Script**를 작성한다면, 열거형 및 구조체에 대한 코드 힌트가 표시되어 직관적인 스크립팅을 진행할 수 있습니다. 

<table><tr><td>
<img src="https://github.com/mamajuk/FModAudioManager/blob/main/Readmy_Data/Readmy_Scripting.gif?raw=true">
</td></tr></table>

# Playing Event

## 1. Playing SFX

