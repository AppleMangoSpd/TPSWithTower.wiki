함수 및 변수 작성 순서
=============
public - protected - private 순으로 작성

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">public</span> <span style="color: #6666cc; font-weight: bold;">class</span> SampleClass
<span style="color: #008000;">&#123;</span>
    <span style="color: #0600FF; font-weight: bold;">public</span> <span style="color: #6666cc; font-weight: bold;">void</span> SamplePublicFunction<span style="color: #008000;">&#40;</span><span style="color: #008000;">&#41;</span><span style="color: #008000;">&#123;</span> <span style="color: #008000;">&#125;</span>
&nbsp;
    <span style="color: #0600FF; font-weight: bold;">public</span> <span style="color: #6666cc; font-weight: bold;">float</span> _publicFloat<span style="color: #008000;">;</span>
&nbsp;
    <span style="color: #0600FF; font-weight: bold;">protected</span> <span style="color: #6666cc; font-weight: bold;">void</span> SampleProtectedFunction<span style="color: #008000;">&#40;</span><span style="color: #008000;">&#41;</span><span style="color: #008000;">&#123;</span> <span style="color: #008000;">&#125;</span>
    <span style="color: #0600FF; font-weight: bold;">protected</span> <span style="color: #6666cc; font-weight: bold;">float</span> _protectedFloat<span style="color: #008000;">;</span>
&nbsp;
    <span style="color: #0600FF; font-weight: bold;">private</span> <span style="color: #6666cc; font-weight: bold;">void</span> SamplePrivateFunction<span style="color: #008000;">&#40;</span><span style="color: #008000;">&#41;</span> <span style="color: #008000;">&#123;</span> <span style="color: #008000;">&#125;</span>
    <span style="color: #0600FF; font-weight: bold;">private</span> <span style="color: #6666cc; font-weight: bold;">float</span> _privateFloat<span style="color: #008000;">;</span>
<span style="color: #008000;">&#125;</span></pre>


네이밍 규칙
=============
-클래스는 대문자부터

-함수는 대문자부터

-변수는 소문자부터

-멤버변수는 _붙이기

-모든 함수/변수는 카멜방식 사용


var사용 자제
-
객체 생성시에는 뒤에 자료형이 명시됨으로 var사용을 통해 코드를 간결하게 작성

변수/함수이름은 기능을 의미하도록
반복문을 돌때도 단순히 알파벳이 아닌 의미가 들어가 있도록
bool반환함수는 앞에 is/has붙이기

변수의 X, Y는 마지막에 붙이기

속도 등 기획적인 측면에서 수정 필요하지만 외부클래스에서의 접근 불가능한 변수들은 SerializeField

인터페이스는 앞에 I붙이기
추상클래스는 앞에 A붙이기
열거형은 앞에 E붙이기

접근지정자 명시해주기
private변수의 get set은 _빼고 변수명으로

주석은 줄의 끝이 아닌 별도의 줄에 작성