
```
T1
================================================================================
External management console   : http://ae5471647901e11e997250acb8157b30-859677929.us-east-2.elb.amazonaws.com:8080 or
                                https://ae5471647901e11e997250acb8157b30-859677929.us-east-2.elb.amazonaws.com:8443
nodePort access for management: http://10.0.128.232:31722

      login email             : test@admin.com
      initial password        : 5KFaGwAE1b63UA==

External S3 endpoint          : http://ae4ee6780901e11e997250acb8157b30-809742865.us-east-2.elb.amazonaws.com:80 or
                                https://ae4ee6780901e11e997250acb8157b30-809742865.us-east-2.elb.amazonaws.com:443
nodePort access for S3        : http://10.0.128.232:31486

Cluster internal S3 endpoint  : http://s3.eran-t1.svc.cluster.local:80 or
                                https://s3.eran-t1.svc.cluster.local:443
      S3 access key           : 6nO744qhlWpTcLooKhiI
      S3 secret key           : rJNO3q8U5ckkim3w5MEXNh3LqCRXzJRWsx071ipq

you can view all NooBaa resources in kubernetes using the following command:
      kubectl --namespace eran-t1 get all --selector=app=noobaa
================================================================================

BACKING_AWS_KEY  AKIAZJGSHSNUUKVWSBWY
BACKING_AWS_SECRET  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


T2
================================================================================
External management console   : http://af43e61a5901e11e997250acb8157b30-2043609090.us-east-2.elb.amazonaws.com:8080 or
                                https://af43e61a5901e11e997250acb8157b30-2043609090.us-east-2.elb.amazonaws.com:8443
nodePort access for management: http://10.0.128.232:32608

      login email             : test@admin.com
      initial password        : PYRlA+SLH45W9A==

External S3 endpoint          : http://af3e989e1901e11e997250acb8157b30-39753638.us-east-2.elb.amazonaws.com:80 or
                                https://af3e989e1901e11e997250acb8157b30-39753638.us-east-2.elb.amazonaws.com:443
nodePort access for S3        : http://10.0.128.232:31449

Cluster internal S3 endpoint  : http://s3.eran-t2.svc.cluster.local:80 or
                                https://s3.eran-t2.svc.cluster.local:443
      S3 access key           : h6wGI5oQvzFRZ3Qn93pA
      S3 secret key           : o63U7rNl7Pvx3QyCl0n50rPLDf5y1cgsKN3xqn7T

you can view all NooBaa resources in kubernetes using the following command:
      kubectl --namespace eran-t2 get all --selector=app=noobaa
================================================================================


T3
================================================================================
External management console   : http://aee291c37901e11e9a319060f3d1851a-2109040610.us-east-2.elb.amazonaws.com:8080 or
                                https://aee291c37901e11e9a319060f3d1851a-2109040610.us-east-2.elb.amazonaws.com:8443
nodePort access for management: http://10.0.128.232:31260

      login email             : test@admin.com
      initial password        : KyJWjuivurAwmA==

External S3 endpoint          : http://aedd7a949901e11e9a319060f3d1851a-870846701.us-east-2.elb.amazonaws.com:80 or
                                https://aedd7a949901e11e9a319060f3d1851a-870846701.us-east-2.elb.amazonaws.com:443
nodePort access for S3        : http://10.0.128.232:31221

Cluster internal S3 endpoint  : http://s3.eran-t3.svc.cluster.local:80 or
                                https://s3.eran-t3.svc.cluster.local:443
      S3 access key           : 0Fptsu9AsRHxCQtYBur8
      S3 secret key           : S49g2c2fhISp3G/xxOSq+r1YFv40WzVaUFS3/r3Q

you can view all NooBaa resources in kubernetes using the following command:
      kubectl --namespace eran-t3 get all --selector=app=noobaa
================================================================================

BACKING_AWS_KEY  AKIAZJGSHSNUUP77HP4Z
BACKING_AWS_SECRET  4VEmbevwbsNmAY4WVP+oeQzATkjopt5ZzCrmM4Yw






oc login https://api.gogo4.funcs.io:6443 -u kubeadmin -p qRbLV-yVNwy-r5TSf-7z2qU


#get fake_operator
wget http://noobaa-public.s3.amazonaws.com/qe/ocs_fake_operator.sh;chmod +x ocs_fake_operator.sh

#AWS cli commands

```