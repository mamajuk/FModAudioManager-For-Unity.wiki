# Before Use

## Required Configuration

```FModAudioManager``` 는 [FMod for unity](https://github.com/fmod/fmod-for-unity)를 

먼저 **Package Manager**를 통해 **FMod for Unity API**를 프로젝트에 적용한 다음, ```FModAudioManager```를 적용합니다. 그 후 **Scene** 에서 기존 **Unity Audio API** 관련 컴포넌트들을 모두 제거하고, ```FMOD Studio Listener```( 3D Event를 사용할 경우 )와 ```FModAudioManager``` 컴포넌트를 원하는 ```GameObject```에 부착합니다. ( ```FModAudioManager```는 **Scene** 이동으로 파괴되지 않으며, 복수로 존재할 수 없는 컴포넌트입니다. )

<table><tr><td>
<img src="https://github.com/mamajuk/FModAudioManager/blob/main/Readmy_Data/Readmy_ConnectFModProject.gif?raw=true">
</td></tr></table>