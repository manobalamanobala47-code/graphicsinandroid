
# Ex.No:7 Design an application that draws basic graphical primitives on the screen.


## AIM:

To create and design an android application that draws basic graphical primitives on the screen using Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Latest Version)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as “graphical″ and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Draw basic object details give in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to create and design an android application that draws basic graphical primitives on the screen.
Developed by: Shankar S B
Registeration Number : 212225230260
*/
```

## MainActivity.java
```

package com.example.exp7;

import android.os.Bundle;
import android.content.Context;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.view.View;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(new ShapeView(this));
    }

    class ShapeView extends View {

        Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG);

        public ShapeView(Context context) {
            super(context);
            setBackgroundColor(Color.rgb(250, 250, 246));
        }

        @Override
        protected void onDraw(Canvas canvas) {
            super.onDraw(canvas);

            float d = getResources().getDisplayMetrics().density;

            float cx = getWidth() / 2f;
            float cy = getHeight() / 2f;

            float offsetX = 95 * d;
            float offsetY = 115 * d;

            // Large Red Line
            paint.setStyle(Paint.Style.STROKE);
            paint.setStrokeWidth(15 * d);
            paint.setStrokeCap(Paint.Cap.ROUND);
            paint.setColor(Color.rgb(239, 83, 80));

            canvas.drawLine(
                    cx - offsetX - 65*d, cy - offsetY,
                    cx - offsetX + 65*d, cy - offsetY, paint);

            // Large Blue Circle
            paint.setStyle(Paint.Style.FILL);
            paint.setColor(Color.rgb(66, 133, 244));

            canvas.drawCircle(
                    cx + offsetX, cy - offsetY, 65*d, paint);

            // Large Green Rectangle
            paint.setColor(Color.rgb(46, 204, 113));

            canvas.drawRoundRect(
                    cx - offsetX - 70*d,
                    cy + offsetY - 50*d,
                    cx - offsetX + 70*d,
                    cy + offsetY + 50*d,
                    12*d, 12*d, paint);

            // Large Orange Oval
            paint.setColor(Color.rgb(255, 167, 38));

            canvas.drawOval(
                    cx + offsetX - 75*d,
                    cy + offsetY - 48*d,
                    cx + offsetX + 75*d,
                    cy + offsetY + 48*d, paint);
        }
    }
}

```


## Activitymain.xml
```

<FrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#FAFAF6">

</FrameLayout>

```



## OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8fa80601-d931-46fd-941a-07f4e70050d2" />




## RESULT
Thus a Simple Android Application to create and design an android application that draws basic graphical primitives on the screen using Android Studio is developed and executed successfully.
