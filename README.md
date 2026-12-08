# Ex.No: 6

# Create a Simple Application to Request Storage and Camera Permission at Runtime Using Android Studio


### Name: Khamalraaj S
### Roll.No: 212224230122

## AIM:

To develop a simple application to request Camera and Storage permissions at Runtime in Android Studio.

## EQUIPMENTS REQUIRED:

- Android Studio (Minimum required Giraffe)
- Android Emulator or Android Mobile

## ALGORITHM:

Step 1: Open Android Studio and click on File → New → New Project.

Step 2: Enter the Application name as `runtimepermission` and click Next.

Step 3: Select the Minimum SDK and click Next.

Step 4: Select Empty Views Activity and click Next. Finally, click Finish.

Step 5: Design the application layout in `activity_main.xml` using a Button and TextView.

Step 6: Add Camera and Storage permissions in the `AndroidManifest.xml` file.

Step 7: Write the Java program in `MainActivity.java` to request permissions at runtime.

Step 8: Display the permission status after the user grants or denies the permissions.

Step 9: Save and run the application on an Android emulator or mobile device.

## PROGRAM:

**1. AndroidManifest.xml**

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.CAMERA" />

    <uses-permission
        android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />

    <uses-permission
        android:name="android.permission.READ_MEDIA_IMAGES" />

    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/Theme.Runtimepermission">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

    </application>

</manifest>
```

**2. activity_main.xml**

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="20dp">

    <Button
        android:id="@+id/permissionButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Request Permissions" />

    <TextView
        android:id="@+id/statusText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Click the button to request permissions"
        android:textSize="18sp"
        android:gravity="center"
        android:padding="20dp" />

</LinearLayout>
```

**3. MainActivity.java**

```java
package com.example.runtimepermission;

import android.Manifest;
import android.content.pm.PackageManager;
import android.os.Build;
import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;

public class MainActivity extends AppCompatActivity {

    Button permissionButton;
    TextView statusText;

    String[] permissions;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        permissionButton = findViewById(R.id.permissionButton);
        statusText = findViewById(R.id.statusText);

        if (Build.VERSION.SDK_INT >= 33) {
            permissions = new String[]{
                    Manifest.permission.CAMERA,
                    Manifest.permission.READ_MEDIA_IMAGES
            };
        } else {
            permissions = new String[]{
                    Manifest.permission.CAMERA,
                    Manifest.permission.READ_EXTERNAL_STORAGE
            };
        }

        permissionButton.setOnClickListener(v -> {
            ActivityCompat.requestPermissions(
                    this, permissions, 100);
        });
    }

    @Override
    public void onRequestPermissionsResult(
            int requestCode,
            String[] permissions,
            int[] grantResults) {

        super.onRequestPermissionsResult(
                requestCode, permissions, grantResults);

        if (requestCode == 100) {

            boolean allGranted = true;

            for (int result : grantResults) {
                if (result != PackageManager.PERMISSION_GRANTED) {
                    allGranted = false;
                    break;
                }
            }

            if (allGranted) {
                statusText.setText(
                        "Camera and Storage Permissions Granted");
            } else {
                statusText.setText(
                        "Camera or Storage Permission Denied");
            }
        }
    }
}
```

## OUTPUT

1. The application is launched successfully.
2. The screen displays a **Request Permissions** button.
3. When the button is clicked, the Android device displays the Camera and Storage permission requests.
4. After granting both permissions, the application displays the permission status.

**Sample Output:**
<img width="1080" height="2392" alt="image" src="https://github.com/user-attachments/assets/b6397df7-652b-4d85-b40c-4f0d527ee01e" />
<img width="1080" height="2392" alt="image" src="https://github.com/user-attachments/assets/55972eb7-a4e2-45c0-9a60-488d77b3d990" />
<img width="1080" height="2392" alt="image" src="https://github.com/user-attachments/assets/828cd479-6d88-4c37-9465-4f31f1227445" />
<img width="1080" height="2392" alt="image" src="https://github.com/user-attachments/assets/a681c6bc-6cbb-4a6b-9f38-26523c1dddc0" />


## RESULT

Thus, a Simple Android Application to request storage and camera permission at Runtime in Android Studio is developed and executed successfully.
