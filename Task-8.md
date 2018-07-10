# Web应用测试
从以下几个方面对构件的web应用进行测试：
一、单元测试————Junit
String password =new String("test")；
String passwordInDb = new String("test")；
@Test 
public static boolean validPassword(String password, String passwordInDb)
			throws NoSuchAlgorithmException, UnsupportedEncodingException {
		byte[] pwdInDb = hexStringToByte(passwordInDb);
		byte[] salt = new byte[SALT_LENGTH];
		System.arraycopy(pwdInDb, 0, salt, 0, SALT_LENGTH);
		MessageDigest md = MessageDigest.getInstance("MD5");
		md.update(salt);
		md.update(password.getBytes("UTF-8"));
		byte[] digest = a();
		byte[] digestInDb = new byte[pwdInDb.length - SALT_LENGTH];
		System
				.arraycopy(pwdInDbaSALT_LENGTH, digestInDb, 0,
						digestInDb.length);
		if (Arrays.equals(digest, digestInDb)) {
			return true;
		} else {	
			return false;
		}
	}
    具体测试过程：设置口令为test传入的参数为test将16进制字符串格式口令转换成字节数组，声明盐变量，将盐从数据库中保存的口令字节数组中提取出来，创建消息摘要对象，将盐数据传入消息摘要对象，将口令的数据传给消息摘要对象， 生成输入口令的消息摘要，声明一个保存数据库中口令消息摘要的变量，取得数据库中口令的消息摘要，比较根据输入口令生成的消息摘要和数据库中消息摘要是否相同，口令正确返回口令匹配消息，口令不正确返回口令不匹配消息。


二、功能测试：
系统登录模块测试方案设计:
1．系统登录模块输入功能测试方案
    通过模块接口的数据流进行测试，如果数据不能正确地进出，所有其他测试都是不切实际的。例如，用户进入系统的登录窗口的确定按钮，当正确录入后看是否能正常进入系统，经过测试，得知此部分代码是否存在问题。
2． 系统登录模块输出结果预测
    例如，当正确输入用户信息时，能够进入系统，否则提示用户输入的用户名或密码错误，要求重新输入。
3．系统登录模块模块测试结果预测
1) 输入数据
    例如，向用户名，密码窗口，输入正确的用户名，密码，再输入错误的用户名和密码。
2) 结果分析
    当输入正确的用户名和密码，能够进入此系统，当输入的用户名和密码错时，系统会弹出提示框，提示用户名或者密码错误，要求用户重新输入。由此测试得出此模块能够实现预期的功能。用同样的方法测试本模块其它窗体的功能，最终得到本模块功能都能基本实现。
4.测试结论
经过软件测试，表明软件的应用功能还算比较完善，基本要求的功能都能正常的实现。
     由于个人能力有限，时间仓促，软件尚有不足之处，虽然系统可以完成基本的信息管理功能，但是它还存在着需要改进完善的地方，比如，系统的安全性不是很强，在保密程度上不可能做得十分完美等，这些都需要提高和完善。 

三、安全测试：
     XSS漏洞的测试：
    一：查看代码，查找关键的变量, 客户端将数据传送给Web 服务端一般通过三种方式 Querystring, Form表单，以及cookie.  例如在ASP的程序中，通过Request对象获取客户端的变量。
    loginDao = new LoginDao();
			String name = Tools.encode(request.getParameter("userName"));
			String type = request.getParameter("type");
			String password = request.getParameter("password");
			Login login = new Login();
假如变量没有经过htmlEncode处理， 那么这个变量就存在一个XSS漏洞。
  二：准备测试脚本。
<script>alert(document.cookie)</script>
<script>alert(document.cookie)</script>
在网页中的Textbox或者其他能输入数据的地方，输入这些测试脚本， 看能不能弹出对话框，能弹出的话说明存在XSS漏洞。
  三：自动化测试XSS漏洞
   现在已经有很多XSS扫描工具了。 实现XSS自动化测试非常简单，只需要用HttpWebRequest类。 把包含xss 测试脚本。发送给Web服务器。 然后查看HttpWebResponse中，我们的XSS测试脚本是否已经注入进去了。

 在URL中查看有那些变量通过URL把值传给Web服务器， 把这些变量的值退换成我们的测试的脚本。  然后看我们的脚本是否能执行

系统测试的基本原则
1)所有测试都应该能追溯到用户需求。
2)应该远在测试开始之前就制定出测试计划。实际上，一旦完成了需求模型就可以着手制定测试计划，在建立了设计模型之后就可以立即开始设计详细的测试方案。
3)应该从“小规模”测试开始，并逐步进行“大规模”测试。通常首先重点测试单个程序模块，然后把测试重点转向在集成的模块簇中寻找错误，最后在整个系统中寻找错误。
软件测试方法
测试任何软件都有两种方法：黑盒测试和白盒测试。
    对于软件测试而言，黑盒测试法把程序看成一个黑盒子，完全不考虑程序的内部结构和处理过程，也就是说，黑盒测试是在程序接口进行的测试，它只检查程序功能是否能按照规格说明书的规定正常使用，程序是否能适当地接受输入数据产生正确地输出信息，并且保持外部信息地完整性。黑盒测试又称为功能测试。
与黑盒测试法相反，白盒测试法地前提是可以把程序看成装在一个透明地白盒子里，也就是完全了解程序的结构和处理过程。这种方法按照程序内部的逻辑测试程序，检验程序中的每条通路是否都按预定要求正确工作。白盒测试又称为结构测试。
本管理系统决定采用黑盒测试法，即知道了产品应该具有的功能，可以通过测试来检验是否每个功能都能正常使用。
