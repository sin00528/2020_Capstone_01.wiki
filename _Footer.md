# 위키
## 사용법

### Tacotron2

```bash
python synthesizer.py --load_path \
logdir-tacotron2/moon+son+kss_2020-05-12_02-13-33 \
--num_speakers 3 --speaker_id 2 \
--text "여기에 텍스트 입력"
```

### Docker

1. Docker 라이프 사이클
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2ce2b1c2-e315-4c01-a7da-e521b2d2f942/.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200528%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200528T220239Z&X-Amz-Expires=86400&X-Amz-Signature=513eb88c8e147a161b843db220e00917afec47d5ba34ac1c5dc71c6b4b434586&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22.png%22)

    컨테이너  : Docker 이미지의 인스턴스

    이미지 :  프로그램 실행에 필요한 라이브러리, 소스 등이 포함된 하나의 파일

2. Docker 사용법
    - 컨테이너/이미지 확인 명령어
        - 실행 중인 도커 컨테이너 확인

            ```docker
            docker ps
            ```

        - 도커 컨테이너 확인 (중지된 것 포함)

            ```docker
            docker ps -a
            ```

        - 도커 이미지 확인

            ```docker
            docker images
            ```

    - 컨테이너 생성 명령어
        - 도커 컨테이너 생성

            ```docker
            docker create <컨테이너 명> [옵션] <이미지 명>
            ```

    - 컨테이너/이미지 삭제 명령어
        - 도커 컨테이너 삭제

            ```docker
            docker rm <컨테이너 명>
            ```

        - 도커 이미지 삭제

            ```docker
            docker rmi <이미지 명>
            ```

    - 컨테이너 구동 명령어
        - 도커 컨테이너 구동

            ```docker
            docker start <컨테이너 명>
            ```

    - 컨테이너 접속 명령어
        - 도커 컨테이너 접속

            ```docker
            docker attach <컨테이너 명>

            #bash로 접속하고 싶타면
            docker exec -it <컨테이너 명> bash
            ```

3. 현재 프로젝트에서 자주 사용하게 될 명령어

- 실행 중인 도커 컨테이너 확인

    ```docker
    docker ps

    docker ps -a
    ```

- 도커 컨테이너가 삭제된 경우

    ```docker
    docker run -it \
    --name pic2voice \
    --gpus all -p 9999:9999 -p 6006:6006 \
    -v /home/vi/Documents/sinu/pic2voice:/pic2voice \
    pic2voice bash

    cd /pic2voice
    ```

- 도커 컨테이너 구동

    ```docker
    docker start pic2voice 
    ```

     

- 도커 컨테이너 접속

    ```docker
    docker exec -it pic2voice bash
    cd /pic2voice
    ```

- 주피터 노트북 실행

    ```docker
    jupyter notebook --ip=0.0.0.0 --port=9999 --allow-root
    ```