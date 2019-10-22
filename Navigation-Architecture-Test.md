궁금한점
* Navigation Architecture Component를 적용하여 각각의 Fragment 이동시 Fragment Lifecycle 변화는 어떻게 되는지?

결과
* Fragment to Fragment2 이동시 이전 Fragment는 OnPause -> OnStop -> OnDestroyView 콜백이 호출됨
* Fragment2 에서 Back 키 등으로 이전화면으로 돌아온경우 OnCreateView -> OnViewCreated -> OnActivityCreated 콜백이 호출됨
* 이 과정 속에서 Fragment2는 BackStack에 쌓이는 대상이 아니므로 OnPause -> OnStop -> OnDestroyView -> OnDestroy -> OnDetach 콜백이 호출되며 제거된다.

--------------------------------------------------------------------------------------------------------------
Fragment 에서 Fragment2로 이동한 경우<br/>
<img src="https://github.com/gyooha/SandBox/blob/master/images/fragment_to_fragment2.png" /> <br/>

Fragment2 에서 Back Key 등으로 Fragment로 돌아온 경우<br/>
<img src="https://github.com/gyooha/SandBox/blob/master/images/fragment2_to_fragment.png" /> <br/>