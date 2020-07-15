a63cc870c5b0a4e589270eb53f709480-545564369.ap-northeast-2.elb.amazonaws.com:8080

http get http://a63cc870c5b0a4e589270eb53f709480-545564369.ap-northeast-2.elb.amazonaws.com:8080/members/1
http POST http://a63cc870c5b0a4e589270eb53f709480-545564369.ap-northeast-2.elb.amazonaws.com:8080/members name="안서연" phone="01011111111" address="용인시 기흥구 구갈동"
http POST http://a63cc870c5b0a4e589270eb53f709480-545564369.ap-northeast-2.elb.amazonaws.com:8080/deals memberId=0001 merchantId=20 dealAmount=100000 type="save"

siege -c100 -t60S -r50 --content-type "application/json" 'http://a63cc870c5b0a4e589270eb53f709480-545564369.ap-northeast-2.elb.amazonaws.com:8080/deals POST {"memberId": "0001", "merchantId":"20", "dealAmount":"100000", "type":"save"}'
siege -c10 -t5S -r50 --content-type "application/json" 'http://a63cc870c5b0a4e589270eb53f709480-545564369.ap-northeast-2.elb.amazonaws.com:8080/deals POST {"memberId": "0001", "merchantId":"20", "dealAmount":"100000", "type":"save"}'