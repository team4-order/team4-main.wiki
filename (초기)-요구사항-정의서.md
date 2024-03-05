# 🧑‍💻개발환경 v0.1.0

※추후 아이콘으로 ppt 만들예정

## Back-end : Spring boot,java,maven,tomcat

## Front-end : html,css,js,vue.js

## DB: mariaDB

## 인프라: AWS

## 배포: github,npm

## 성능 및 모니터링 : ngrinder ,aws 모니터링 및 경보 서버

## 아키텍처 초기 구상단계

    +-------------+        +-----------------------+          +------------+
    |  Front-end  | <----> |         Back-end       | <---->  |   Database |
    | (HTML, CSS, |        | (Spring Boot, Java,    |         |  (MariaDB) |
    |   Vue.js)   |        |     Maven, Tomcat)     |         |            |
    +-------------+        +-----------------------+          +------------+
          |                           |                              |
          |                           |                              |
          |                           |                              |
          |                           |                              |
      +--------+               +---------------+              +----------------+
      |  User  |               | Administrator |              |                |
      +--------+               +---------------+              +----------------+
                                      |                              |
                                      |                              |
                                      |                              |
                                      |                              |
                              +----------------+                     |
                              |    Deployment  |                     |
                              |  (GitHub, NPM, |                     |
                              |    AWS, etc)   |                     |
                              +----------------+                     |
                                                                     |
                                                            +-------------------+
                                                            |     Monitoring    |
                                                            |  (nGrinder, AWS   |
                                                            |     Monitoring)   |
                                                            +-------------------+

