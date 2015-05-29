# **Welcome to the LegoRoid**

Development framework for Android platform
## UI to Model Parser

Parse input data from UI to Java Model

**Model** 
```java
public class User {
	
	private String userId;
	
	private String firstName;
	
	private String gender;
	
	private boolean employee;
	
	@CustomUI(ui="txt_age")
	private int age;

    .....
}
```

**Layout**
```xml
<RelativeLayout 
    <EditText
        android:id="@+id/userId"
        ... />

    <EditText
        android:id="@+id/firstName"
        ... />
    
    <Button
        android:id="@+id/btnSubmit"
        ... />

    <RadioGroup
        android:id="@+id/gender"
        ... >

        <RadioButton
            android:id="@+id/male"
            ... />

        <RadioButton
            android:id="@+id/female"
            ... />
    </RadioGroup>

    <CheckBox
        android:id="@+id/employee"
        ... />

    <TextView
        android:id="@+id/txt_age"
        ... />
</RelativeLayout>
```

**Activity / Fragment**
```java
public class MainActivity extends Activity {

	
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
		
		UIParser parser = new UIParser(MainActivity.this, User.class);
		User user = (User) parser.parse();
		
		Toast.makeText(MainActivity.this, 
				"userId : " + user.getUserId() + 
				" , fname : " + user.getFirstName() +
				" , gender : " + user.getGender() +
				" , employee state : " + user.isEmployee() +
				" , age : " + user.getAge()
				, Toast.LENGTH_SHORT  ).show();
		
	}
....

}
```


## Model to UI Parser
Parse data from Java Model to UI

**Model**
```java
public class User {
	
	private String userId;
	
	private String firstName;
	
	private String gender;
	
	private boolean employee;
	
	@CustomUI(ui="txt_age")
	private int age;

    .....
}
```

**Layout**
```xml
<RelativeLayout 
    <EditText
        android:id="@+id/userId"
        ... />

    <EditText
        android:id="@+id/firstName"
        ... />
    
    <Button
        android:id="@+id/btnSubmit"
        ... />

    <RadioGroup
        android:id="@+id/gender"
        ... >

        <RadioButton
            android:id="@+id/male"
            ... />

        <RadioButton
            android:id="@+id/female"
            ... />
    </RadioGroup>

    <CheckBox
        android:id="@+id/employee"
        ... />

    <TextView
        android:id="@+id/txt_age"
        ... />
</RelativeLayout>
```

**Activity / Fragment**
```java

public class MainActivity extends Activity {

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
	    
		User user = new User();
		user.setUserId("u1");
		user.setFirstName("tharanga");
		user.setGender("male");
		user.setEmployee(true);
		user.setAge(10);
				
		ModelParser modelParser = new ModelParser(MainActivity.this, user);
		modelParser.parser();
		
	}
	
	.....
}

```

 
## HTTP REST Client
**Config Server Path in AndroidMenifest.xml**

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="org.cdap.ridetrust" >
    ...
    <application>

        <meta-data
            android:name="server_base_url"
            android:value="http://server_url" />

    </application>

</manifest>
```
## ORM Kit
Coming soon..