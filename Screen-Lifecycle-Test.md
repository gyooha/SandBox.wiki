궁금한점
* Activity와 Activty 이동시 Lifecycle 변화

결과
* Activity가 전환될 경우 OnStop 콜백후에 OnSaveInstanceState 콜백이 실행된다.
* Back 키등으로 이전 Activity로 돌아온(전환된) 경우 OnRestart, OnStart, OnResume 콜백 순으로 실행된다.

---------------------------------------------------------------------------------------------------------

Activity 에서 Activity2로 이동한 경우<br/>
<img src="https://github.com/gyooha/SandBox/blob/master/images/activity_to_activity2.png" /> <br />
Activity2 에서 Activity로 돌아온 경우<br/>
<img src="https://github.com/gyooha/SandBox/blob/master/images/activity2_to_activity.png" /> <br />