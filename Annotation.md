Enum 已经被 Android 官方弃用了。
我们有更优雅的方式为变量和方法的返回值限定范围——注解。

```java
    public static final int SUNDAY = 0;
    public static final int MONDAY = 1;
    ...

    @IntDef({SUNDAY, MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY})
    @Retention(RetentionPolicy.SOURCE)
    public @interface WeekDays {
    }

    @WeekDays
    int currentDay = SUNDAY;

    @WeekDays
    public int getCurrentDay() {
        return currentDay;
    }

```