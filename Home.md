# 헬파티

가까운 지역의 같이 운동할 친구를 찾아주는 서비스입니다.
 
프런트는 [카카오 오븐](https://ovenapp.io/view/ZmMg4lnHw2iVSxfO0UwY1NzTOkWoNsiZ/ZUOIh)으로 디자인만 구현하였습니다. 

## 기능


### 사용자
* 회원 가입 및 로그인
* 게시물(목록 조회, 추가, 수정, 삭제)
* 메신저 대화


## UseCase


### 사용자
* 본인의 신원을 알리기 위한 회원가입
* 본인이 다른 사람과 같이 하고자 하는 운동 조회
* 글 올린 사람과 메신저 대화
* 같이 운동할 사람 찾는 게시물 추가
* 매칭 완료시 게시물 삭제

## Git
![no image](https://www.google.com/url?sa=i&url=https%3A%2F%2Fmedium.com%2Fdevsondevs%2Fgitflow-workflow-continuous-integration-continuous-delivery-7f4643abb64f&psig=AOvVaw17uNVNZvBLdl9C4N6FiMvQ&ust=1614239026086000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCOj1mJCDgu8CFQAAAAAdAAAAABAO)

* master branch : 배포되었거나 배포될 소스가 저장되는 프랜치
* develop branch : 다음 배포를 위해서 개발을 진행하는 브랜치
* hotfix branch : 배포 버전에 생긴 문제로 긴급한 트러블 슈팅이 필요할 때 개발이 진행되는 브랜치
* release branch : 내부적으로 배포할 준비가 되었다고 생각되는 소스가 저장되는 브랜치

### Commit message
1. 제목과 본문은 한 줄 띄어 분리하기
2. 제목은 영문 기준 50자 이내로
3. 제목 첫글자를 대문자로
4. 제목 끝에 . 금지
5. 제목은 명령조로
6. 본문은 영문 기준 72자마다 줄 바꾸기
7. 본문은 어떻게보다 무엇을, 왜에 맞춰 작성하기
