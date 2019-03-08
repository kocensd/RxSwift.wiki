### # - rxswift 시작

### # xcode10.1 버전 기준(2019.03.08)

### # 1. 설치
### # 1) Xcode -> File -> New -> Project -> Single View App으로 프로젝트 생성후
### # 2) pod init해주고 Podfile에 아래 버전을 추가해주고 podinstall해준다.
### # # platform :ios, '11.0' 11버전으로 해주고 
### # pod 'RxSwift',    '~> 4.2'
### # pod 'RxCocoa',    '~> 4.2'
### # 3) 프로젝트에 들어가 
### # import RxSwift
### # import RxCocoa 
### # 시켜줍니다. (xocde10버전 버그 때문인지 import가 제대로 안된다. 이때 cmd+shift+k후 cmd+b해주면 오류가 엄청 발생하는데 이부분을 수정해준다.)

### # ------------------------------------------------------------------------------------------------------------------

### # 4) import가 된다면 테스트를 한번 해본다. _ = Observable.of("hello swift")