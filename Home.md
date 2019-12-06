runpublishfeaturebranch:
  stage: publishtoartifactory_snapshot
  only:
    - branches
  except:
    - develop
    - master
  script:
    - echo "Publishing feature branch to Artifactory as $CI_COMMIT_REF_NAME"
    - sudo docker build . -t device-manager-api:$CI_COMMIT_REF_NAME
    - sudo docker login -p $AF_PASS -u $AF_USER iotplatform-docker-dev-local.af.scania.com
    - sudo docker tag device-manager-api:$CI_COMMIT_REF_NAME iotplatform-docker-dev-local.af.scania.com/device-manager-api:$CI_COMMIT_REF_NAME
    - sudo docker push iotplatform-docker-dev-local.af.scania.com/device-manager-api:$CI_COMMIT_REF_NAME
  cache:
    key: "$CI_COMMIT_REF_NAME"
    paths:
      - target/
