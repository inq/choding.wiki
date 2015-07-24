![](https://upload.wikimedia.org/wikipedia/commons/7/77/Unix_history-simple.svg)

### UNIX

1960년대 말에 AT&T에서 만든 UNIX라는 운영체제 이후, 수많은 후계자들이 등장했는데 Mac OS X (iOS), Linux (Android), FreeBSD (Playstation) 등 Windows를 제외한 대부분의 OS가 UNIX의 후손이다. 이들의 표준으로서 POSIX라는 것이 존재한다.

### Bash

UNIX 내에서 프로그램을 실행하기 위해 사용하는 프로그램인데, 터미널을 열면 제일 먼저 실행되는 것이 Bash이다. 이 Bash 안에서 프로그램 이름을 입력하면 그 프로그램을 실행해 준다.

```bash
$ pwd
/Users/q
```

pwd (print working directory) 라는 프로그램을 이용하면 현재 디렉토리를 알 수 있다. 처음 시작하는 /는 최상위 디렉토리, 즉 'root directory'라고 하며 모든 파일은 이 아래에 존재한다. 그 다음부터 /는 그 디렉토리 아래의 디렉토리, 혹은 파일을 의미한다.

즉 현재 {root} 디렉토리 아래의 Users 디렉토리 아래의 q 디렉토리에서 작업하고 있다는 뜻이다.
이 디렉토리 내의 파일 목록을 보려면 ls를 이용한다.

```bash
$ ls
Applications	Documents	Movies		Projects	System
Desktop		Downloads	Music		Public		work
Development	Library		Pictures	Snapshots
```

프로그램 명 뒤에 옵션을 지정하기 위해 파라미터를 전달할 수도 있다. 예를 들어 ls 에서 좀더 자세히 보기 위한 옵션은 -l 이다.

```bash
$ ls -l
total 0
drwx------   5 q  staff   170 Jul 16 22:24 Applications
drwx------+  9 q  staff   306 Jul 24 11:40 Desktop
drwxr-xr-x   4 q  staff   136 Jul 23 07:07 Development
drwx------+ 11 q  staff   374 Jul 23 15:11 Documents
drwx------+ 56 q  staff  1904 Jul 23 17:15 Downloads
drwx------@ 56 q  staff  1904 Jul 23 08:05 Library
drwx------+  3 q  staff   102 Jul 14 06:54 Movies
drwx------+  4 q  staff   136 Jul 14 15:13 Music
drwx------+  3 q  staff   102 Jul 22 17:00 Pictures
drwxr-xr-x  13 q  staff   442 Jul 24 10:46 Projects
drwxr-xr-x+  5 q  staff   170 Jul 14 06:54 Public
drwxr-xr-x   2 q  staff    68 Jul 22 16:18 Snapshots
drwxr-xr-x   3 q  staff   102 Jul 15 16:29 System
drwxr-xr-x  16 q  staff   544 Jul 17 18:16 work
```

복잡한 정보가 나오지만 왼쪽의 정보 중 d로 시작하는 것은 디렉토리라는 뜻이다.

cd 명령을 이용해서 다른 디렉토리로 이동해 보자. Downloads 디렉토리로 이동하기 위해서는

```bash
$ cd Dow[TAB]
```

디렉토리나 파일명을 입력할 때 TAB을 누르면 bash가 알아서 자동완성을 도와준다. 후보가 둘 이상이면 아무런 반응을 보이지 않는데, 이 때 tab을 한번 더 누르면 힌트를 보여준다.

### 디렉토리 표기 규칙

 * 별다른 지시가 없으면 현재 디렉토리를 기준으로 한다. 

   ex) 현재 디렉토리가 /Users/q 인 경우 cd Downloads 를 수행하면 /Users/q/Downloads 로 이동한다.
 * .. 는 상위 디렉토리를 의미한다.

   ex) 현재 디렉토리가 /Users/q/Downloads 인 경우 cd .. 를 수행하면 /Users/q 로 이동한다.
 * ~ 는 홈 디렉토리를 의미한다. Mac OS X의 경우 /Users/[사용자 이름] 이 된다.

   ex) 현재 디렉토리와 상관없이 cd ~ 를 수행하면 /Users/q 로, cd ~/Downloads 를 수행하면 /Users/q/Downloads 로 이동한다.
 * 첫 글자가 /라면 root 디렉토리를 의미한다. 즉 cd /Users/q/Downloads 와 cd ~/Downloads 는 같은 결과를 준다.
 * . 는 현재 디렉토리를 의미한다. 즉 생략 가능하다. 예를 들어 cd Downloads 와 cd ./Downloads 는 같은 결과를 준다. 