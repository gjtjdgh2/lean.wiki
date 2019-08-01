## 중복내용 검출
매소드 비교 하는 equals() (==  와 같은 기능이지만 주소지 비교)
String a= "aaa";
String b =a;
String c = new String("aaa");
a,b > 600
c>500
a==b 는 true지만
a==c는 flas 
a.equals(c) 는  true
>코드 
```
System.out.println( a.equals(b));

System.out.println( a==b);

System.out.println( a==c);

System.out.println( a.equals(c));
//반대는 !equals
```