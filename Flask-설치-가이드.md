### 플라스크 웹서버 설치 (로컬)

```
git clone https://github.com/MangoSteen0903/Youtube-Trend-Analysis-Project.git
```

원하는 위치에 git을 클론합니다.

```
pip install -r requirements.txt
```

모듈들을 위해 requirements 안에 있는 모듈들을 설치합니다.

```
python app.py
```
app.py를 실행합니다.






### 플라스크 웹서버 설치 (아코디언 (CI/CD)- Flask 설정)

![image](https://user-images.githubusercontent.com/84823612/129846460-ad752df9-ffa9-4164-b68f-3994a5cd6c42.png)

아코디언의 템플릿 탭으로 이동합니다.

![image](https://user-images.githubusercontent.com/84823612/129847113-b2c66fd8-b77a-41ab-9c43-ef0bd2c8cd88.png)

Dockerfile 탭으로 이동하여 flask 도커파일을 생성합니다.

```
FROM ubuntu:18.04

RUN curl -sL https://deb.nodesource.com/setup_14.x | bash
RUN apt-get update -y
RUN apt-get install -y build-essential
RUN apt-get install -y python python3 python3-dev python3-pip
RUN apt-get install -y libpq-dev
RUN pip3 install --upgrade pip

ENV LANG C.UTF-8


RUN apt-get install -y wget


RUN apt-get install -y libcurl4-openssl-dev libssl-dev
RUN apt-get install -y libsm6 libxext6 libxrender-dev
RUN apt-get update -y
RUN apt-get install -y openjdk-8-jre openjdk-8-jdk

COPY ./requirements.txt /app/server/
WORKDIR /app/server

RUN pip3 install -r requirements.txt

COPY . /app

WORKDIR /app

ENV POSTGRES_PASSWORD password

EXPOSE 5000
ENTRYPOINT ["python3"]
CMD ["app.py"]
```

![image](https://user-images.githubusercontent.com/84823612/129847150-e0a1ab64-de77-400f-a195-2dead6025a01.png)
템플릿 탭으로 이동하여 flask를 생성합니다.

템플릿 설정탭에서, 앞서 만들어두었던 Dockerfile을 할당합니다.

![image](https://user-images.githubusercontent.com/84823612/129847282-6eda61dd-3e81-47f7-9e5e-a5245bdaf728.png)

YAML 파일에서, Container port를 5000으로 설정합니다.

![image](https://user-images.githubusercontent.com/84823612/129847340-380285a0-72fa-4059-8f18-81418a4f6845.png)

### 플라스크 웹서버 설치 (아코디언 (CI/CD)- Flask 앱생성)

앞선 Flask 설정을 완료하셨다면, 앱-> 앱추가를 눌러보시면 flask가 설정되어 있을것입니다. (로고는 별도로 설정해두셔야 합니다.)

![image](https://user-images.githubusercontent.com/84823612/129847559-94c52e51-63d0-4cc0-ad48-9a4d10128789.png)

앱생성에서 앱의 이름을 적고, Repository URL을 해당 레파지토리 주소로 입력합니다. 그리고 Git reference를 main으로 설정합니다. 
(기본은 master로 설정되어 있기 때문에 reference를 설정해두지 않을경우 에러가 생기게 됩니다.)

![image](https://user-images.githubusercontent.com/84823612/129847640-0da3f64a-392e-4492-b420-bf64aa2a93f3.png)

추가옵션에서 Service type을 Node port로 설정합니다. (Load Balancer를 설정해두었을 경우 해당 서버의 Load Balancer를 사용하셔도 무방합니다)

![image](https://user-images.githubusercontent.com/84823612/129847908-9a249fc6-0543-488e-ba53-3ad03c453692.png)

앱 생성을 누르시면 밑에 사진처럼 정상적으로 앱이 생성됩니다.

![image](https://user-images.githubusercontent.com/84823612/129847981-d3093749-4bf8-4c48-a2f2-57604f74d7f9.png)

빌드 로그를 확인해보시면 정상적으로 빌드가 되고 있는것을 확인하실 수 있습니다.

![image](https://user-images.githubusercontent.com/84823612/129848262-98d8310e-c026-4da0-95d1-5281d097bc91.png)

정상적으로 앱이 Deploy 되었는지 확인해보시려면, 앱을 클릭해서 POD를 클릭합니다.

![image](https://user-images.githubusercontent.com/84823612/129848382-44be36a2-b28a-4612-a377-ae22fc5ed9e4.png)

해당 로그가 아래와 같이 나타나게 된다면 설치에 성공한것입니다.

![image](https://user-images.githubusercontent.com/84823612/129848464-71d23428-dab4-4058-bea3-9f5f90d36f77.png)

이제 앱에서 해당 항목을 클릭하면 정상적으로 웹페이지가 열리는것을 확인 할 수 있습니다.

![image](https://user-images.githubusercontent.com/84823612/129848538-418413af-77e0-4d54-ace4-3766b5ec543a.png)