2017년 11월 8일

## 아래 링크의 동영상을 보고 정리하기
- https://channel9.msdn.com/Events/Channel9-Korea/Xamarin

### 3. Xamarin 초보를 넘어서기 위한 필수 스킬
https://channel9.msdn.com/Events/Channel9-Korea/Xamarin/Xamarin-Beginners-Skills

- #### 플랫폼 별 UI 작성
  - 플랫폼 별 UI 속성 설정
    ```c#
    Device.OnFlatform<T>(T iOS, T Android, T WinPhone)
    ```
    ```xaml
    <OnPlatform x:TypeArguments="..." iOS="..." Android="..." WinPhone="..."/>
    ```
    예시
    ```xaml
    <ContentPage.Padding>
      <OnPlatform x:TypeArguments="Thickness" iOS="0,20,0,0"/>
    </ContentPage.Padding>
    ```

  - 커스텀 렌더러
    - 기존/신규 크로스 플랫폼 요소에 매핑
    - Native API를 사용해 플랫폼 별 UI 요소의 외형과 동작 구현
    ```
    [assembly: ExportRenderer(typeof(UIElement), typeof(UIRenderer))]
    ```
  - 효과 (Effect)
    - 네이티브 계층에서 효과 구현
    - 크로스 플랫폼 계층에서 효과 적용(attach) / 해제(detach)
    - 간단한 UI 요소의 외형이나 동작을 변경
    - Effect Id : {ResolutionGroupname}.{EffectName}

    - 예시 코드 : shared project
    ```c#
    using Xamarin.Forms;

    namespace FeedViewer
    {
        public class DisableSelectionEffect : RoutingEffect

        public DisableSelectionEffect() : base("FeedViewer.DisableSelection")
        {
        }
    }
    ```

    - 예시 코드 : iOS project
    ```c#
    using Xamarin.Forms.Platform.iOS;

    [assembly: ResolutionGroupName("FeedViewer")]
    [assembly: ExportEffect(typeof(DisableSelectionFlatformEffect), "DisableSelection")]

    namespace FeedViewer.iOS
    {
        public class DisableSelectionFlatformEffect : PlatformEffect
        {
            protected override void OnAttached()
            {
                var tableView = (UITableView)Control;
                tableView.AllowsSelection = false;
            }

            protected override void OnDetached()
            {
            }
        }
    }
    ```

    - 예시 : shared project, xaml (위의 정의 사용하는 방법)
    ```
    <ListView.Effects>
      <app:DisableSelectionEffect>
    </ListView.Effects>
    ```

#### - 응용프로그램 모니터링

#### - 네이티브 서비스

#### - 신규기능


## xamarin 기본 프로젝트 똑같이 만들기
- 2017/11/03 기준 VS2017에서 생성된 master-detail 구조의 기본 앱 똑같이 타이핑해서 만들어보고 정리해보기 