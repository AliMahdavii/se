# مستندات UML پروژه UniPlan

## 1. نمودار موردکاربرد (Use Case Diagram)

```plantuml
@startuml
title نمودار موردکاربرد - UniPlan
left to right direction

actor "مهمان" as Guest
actor "دانشجو" as Student

rectangle "UniPlan" {
    usecase "ثبت‌نام" as UC_REG
    usecase "ورود" as UC_LOGIN
    usecase "خروج" as UC_LOGOUT
    usecase "ویرایش پروفایل" as UC_PROFILE

    usecase "مدیریت دروس" as UC_COURSE
    usecase "جستجوی دروس" as UC_SEARCH

    usecase "مدیریت جلسات کلاس" as UC_SESSION
    usecase "افزودن جلسه کلاس" as UC_ADD
    usecase "ویرایش جلسه کلاس" as UC_EDIT
    usecase "بررسی تداخل زمانی" as UC_CONFLICT
    usecase "مشاهده برنامه هفتگی" as UC_WEEK
    usecase "مشاهده تقویم تحصیلی" as UC_CAL
    usecase "مشاهده داشبورد" as UC_DASH

    usecase "مدیریت تکالیف" as UC_ASG
    usecase "مدیریت امتحانات" as UC_EXM
    usecase "ایجاد یادآوری خودکار" as UC_REM
    usecase "تنظیم زمان یادآوری" as UC_REMSET
    usecase "مشاهده اعلان‌ها" as UC_NOTIF

    usecase "ثبت نمرات" as UC_GRADE
    usecase "محاسبه معدل" as UC_GPA
    usecase "مشاهده گزارش پیشرفت" as UC_REPORT
}

Guest --> UC_REG
Guest --> UC_LOGIN

Student --> UC_LOGOUT
Student --> UC_PROFILE
Student --> UC_COURSE
Student --> UC_SEARCH
Student --> UC_SESSION
Student --> UC_WEEK
Student --> UC_CAL
Student --> UC_DASH
Student --> UC_ASG
Student --> UC_EXM
Student --> UC_REMSET
Student --> UC_NOTIF
Student --> UC_GRADE
Student --> UC_REPORT

UC_ADD -|> UC_SESSION
UC_EDIT -|> UC_SESSION

UC_ADD ..> UC_CONFLICT : <<include>>
UC_EDIT ..> UC_CONFLICT : <<include>>

UC_ASG ..> UC_REM : <<include>>
UC_EXM ..> UC_REM : <<include>>

UC_GRADE ..> UC_GPA : <<include>>
UC_DASH ..> UC_GPA : <<include>>

@enduml
```

## 2. نمودار کلاس (Class Diagram)

```plantuml
@startuml
title نمودار کلاس - UniPlan
skinparam classAttributeIconSize 0
hide empty members

enum WeekDay {
    SATURDAY
    SUNDAY
    MONDAY
    TUESDAY
    WEDNESDAY
    THURSDAY
}

enum Priority {
    LOW
    MEDIUM
    HIGH
}

enum AssignmentStatus {
    NOT_DONE
    IN_PROGRESS
    DONE
}

enum ExamType {
    MIDTERM
    FINAL
    QUIZ
}

enum ReminderOffset {
    ONE_WEEK
    THREE_DAYS
    ONE_DAY
    ONE_HOUR
}

class User {
    -id: int
    -firstName: String
    -lastName: String
    -email: String
    -passwordHash: String
    -defaultReminderOffsets: ReminderOffset [*]
    +register()
    +login()
    +logout()
    +updateProfile()
}

class Course {
    -id: int
    -name: String
    -code: String
    -credits: int
    -instructor: String
    -term: String
}

class ClassSession {
    -id: int
    -dayOfWeek: WeekDay
    -startTime: Time
    -endTime: Time
    -location: String
    +overlapsWith(other: ClassSession): boolean
}

interface Remindable {
    +getTargetDateTime(): DateTime
}

class Assignment {
    -id: int
    -title: String
    -description: String
    -dueDateTime: DateTime
    -priority: Priority
    -status: AssignmentStatus
    +changeStatus(status: AssignmentStatus)
    +isOverdue(): boolean
}

class Exam {
    -id: int
    -type: ExamType
    -date: Date
    -startTime: Time
    -duration: Duration
    -location: String
    -topics: String
}

class Reminder {
    -id: int
    -offset: ReminderOffset
    +getTriggerTime(): DateTime
    +reschedule()
    +cancel()
}

class Notification {
    -id: int
    -message: String
    -createdAt: DateTime
    -isRead: boolean
}

class Grade {
    -value: Decimal
    +isValid(): boolean
}

class GpaCalculator <<service>> {
    +calculateTermGpa(user: User, term: String): Decimal
    +calculateCumulativeGpa(user: User): Decimal
}

class ScheduleConflictChecker <<service>> {
    +findConflicts(session: ClassSession): ClassSession [*]
}

class CalendarService <<service>> {
    +getMonthlyEvents(user: User, month: Date)
    +getWeeklyEvents(user: User, week: Date)
}

class DashboardService <<service>> {
    +getTodayClasses(user: User): ClassSession [*]
    +getNearestDeadlines(user: User, count: int): Remindable [*]
    +getGpaInformation(user: User)
}

class ReportService <<service>> {
    +getProgressReport(user: User)
}

User "1" *-- "0..*" Course
User "1" *-- "0..*" Notification

Course "1" *-- "0..*" ClassSession
Course "1" *-- "0..*" Assignment
Course "1" *-- "0..*" Exam
Course "1" -- "0..1" Grade

Assignment ..|> Remindable
Exam ..|> Remindable

Remindable "1" <-- "0..*" Reminder
Reminder "1" --> "0..1" Notification

Assignment --> Priority
Assignment --> AssignmentStatus
Exam --> ExamType
ClassSession --> WeekDay
Reminder --> ReminderOffset

GpaCalculator ..> Course
GpaCalculator ..> Grade
ScheduleConflictChecker ..> ClassSession
CalendarService ..> ClassSession
CalendarService ..> Assignment
CalendarService ..> Exam
DashboardService ..> ClassSession
DashboardService ..> Remindable
DashboardService ..> GpaCalculator

@enduml
```

## 3. نمودار توالی - ثبت‌نام و ورود (Sequence Diagram)

```plantuml
@startuml
title نمودار توالی - ثبت‌نام و ورود

actor "مهمان" as Guest
participant "رابط کاربری" as UI
participant "سرویس حساب کاربری" as Acc
database "پایگاه داده" as DB

group ثبت‌نام
    Guest -> UI : ارسال اطلاعات ثبت‌نام
    UI -> Acc : register()
    Acc -> Acc : اعتبارسنجی رمز عبور

    alt رمز عبور نامعتبر
        Acc --> UI : خطای اعتبارسنجی
        UI --> Guest : نمایش خطا
    else رمز عبور معتبر
        Acc -> DB : جستجوی ایمیل
        DB --> Acc : نتیجه جستجو

        alt ایمیل تکراری
            Acc --> UI : خطای ایمیل تکراری
            UI --> Guest : نمایش خطا
        else ایمیل جدید
            Acc -> Acc : هش کردن رمز عبور
            Acc -> DB : ذخیره کاربر
            DB --> Acc : تأیید ذخیره
            Acc --> UI : ثبت‌نام موفق
            UI --> Guest : نمایش پیام موفقیت
        end
    end
end

group ورود
    Guest -> UI : ارسال ایمیل و رمز عبور
    UI -> Acc : login()
    Acc -> DB : جستجوی کاربر
    DB --> Acc : اطلاعات کاربر

    alt اطلاعات صحیح
        Acc --> UI : ورود موفق
        UI --> Guest : انتقال به داشبورد
    else اطلاعات نادرست
        Acc --> UI : ورود ناموفق
        UI --> Guest : نمایش خطا
    end
end

@enduml
```

## 4. نمودار توالی - افزودن جلسه کلاس

```plantuml
@startuml
title نمودار توالی - افزودن جلسه کلاس

actor "دانشجو" as Student
participant "رابط کاربری" as UI
participant "سرویس برنامه هفتگی" as Sch
participant "بررسی‌کننده تداخل" as Chk
database "پایگاه داده" as DB

Student -> UI : وارد کردن اطلاعات جلسه
UI -> Sch : addSession()
Sch -> Chk : findConflicts()
Chk -> DB : دریافت جلسات همان روز
DB --> Chk : جلسات موجود
Chk --> Sch : جلسات متداخل

alt بدون تداخل
    Sch -> DB : ذخیره جلسه
    DB --> Sch : تأیید ذخیره
    Sch --> UI : افزودن موفق
    UI --> Student : نمایش برنامه به‌روز

else وجود تداخل
    Sch --> UI : ارسال هشدار تداخل
    UI --> Student : نمایش نام دروس متداخل

    alt تأیید دانشجو
        Student -> UI : تأیید افزودن
        UI -> Sch : addSession(confirmed)
        Sch -> DB : ذخیره جلسه
        DB --> Sch : تأیید ذخیره
        Sch --> UI : افزودن موفق
        UI --> Student : نمایش برنامه به‌روز

    else انصراف دانشجو
        Student -> UI : لغو عملیات
        UI --> Student : جلسه ذخیره نشد
    end
end

@enduml
```

## 5. نمودار توالی - ایجاد تکلیف

```plantuml
@startuml
title نمودار توالی - ایجاد تکلیف

actor "دانشجو" as Student
participant "رابط کاربری" as UI
participant "سرویس تکالیف" as Asg
participant "سرویس یادآوری" as Rem
database "پایگاه داده" as DB

Student -> UI : وارد کردن اطلاعات تکلیف
UI -> Asg : createAssignment()
Asg -> Asg : اعتبارسنجی اطلاعات

alt اطلاعات نامعتبر
    Asg --> UI : خطای اعتبارسنجی
    UI --> Student : نمایش خطا

else اطلاعات معتبر
    Asg -> DB : ذخیره تکلیف با وضعیت انجام‌نشده
    DB --> Asg : تأیید ذخیره

    Asg -> Rem : ایجاد یادآوری‌ها
    Rem -> DB : دریافت تنظیمات یادآوری دانشجو
    DB --> Rem : زمان‌های یادآوری

    loop برای هر زمان یادآوری
        Rem -> DB : ذخیره یادآوری
        DB --> Rem : تأیید ذخیره
    end

    Rem --> Asg : یادآوری‌ها ایجاد شدند
    Asg --> UI : تکلیف ایجاد شد
    UI --> Student : نمایش تکلیف
end

@enduml
```

## 6. نمودار توالی - ثبت نمره و محاسبه معدل

```plantuml
@startuml
title نمودار توالی - ثبت نمره و محاسبه معدل

actor "دانشجو" as Student
participant "رابط کاربری" as UI
participant "سرویس نمرات" as GS
participant "محاسبه‌گر معدل" as Calc
database "پایگاه داده" as DB

Student -> UI : وارد کردن نمره درس
UI -> GS : recordGrade()

alt نمره خارج از بازه ۰ تا ۲۰ یا بیش از دو رقم اعشار
    GS --> UI : خطای اعتبارسنجی
    UI --> Student : نمایش خطا

else نمره معتبر
    GS -> DB : ذخیره نمره
    DB --> GS : تأیید ذخیره

    GS -> Calc : محاسبه معدل ترم
    Calc -> DB : دریافت دروس نمره‌دار ترم
    DB --> Calc : اطلاعات دروس
    Calc --> GS : معدل ترم

    GS -> Calc : محاسبه معدل کل
    Calc -> DB : دریافت دروس نمره‌دار
    DB --> Calc : اطلاعات دروس
    Calc --> GS : معدل کل

    GS --> UI : معدل‌های به‌روز
    UI --> Student : نمایش معدل‌ها
end

@enduml
```

## 7. نمودار توالی - اعلان یادآوری

```plantuml
@startuml
title نمودار توالی - اعلان یادآوری

actor "دانشجو" as Student
participant "رابط کاربری" as UI
participant "سرویس یادآوری" as Rem
database "پایگاه داده" as DB

note over Rem
با رسیدن زمان یادآوری،
اعلان به‌صورت خودکار ایجاد می‌شود.
end note

Rem -> DB : دریافت یادآوری سررسیدشده
DB --> Rem : اطلاعات یادآوری

Rem -> Rem : بررسی زمان و مورد مربوطه
Rem -> DB : ذخیره اعلان خوانده‌نشده
DB --> Rem : تأیید ذخیره

Student -> UI : ورود به سامانه
UI -> Rem : دریافت تعداد اعلان‌های خوانده‌نشده
Rem -> DB : شمارش اعلان‌ها
DB --> Rem : تعداد اعلان‌ها
Rem --> UI : ارسال تعداد
UI --> Student : نمایش نشانگر اعلان

Student -> UI : باز کردن اعلان‌ها
UI -> Rem : دریافت اعلان‌ها
Rem -> DB : دریافت فهرست اعلان‌ها
DB --> Rem : فهرست اعلان‌ها
Rem --> UI : ارسال اعلان‌ها
UI --> Student : نمایش اعلان‌ها

@enduml
```

## 8. نمودار توالی - حذف درس

```plantuml
@startuml
title نمودار توالی - حذف درس

actor "دانشجو" as Student
participant "رابط کاربری" as UI
participant "سرویس دروس" as CS
database "پایگاه داده" as DB

Student -> UI : درخواست حذف درس
UI --> Student : نمایش پیام تأیید و هشدار حذف اطلاعات وابسته

alt تأیید دانشجو
    Student -> UI : تأیید حذف
    UI -> CS : deleteCourse()

    CS -> DB : حذف جلسات، تکالیف، امتحانات و نمره
    DB --> CS : تأیید حذف

    CS -> DB : لغو یادآوری‌های وابسته
    DB --> CS : تأیید لغو

    CS -> DB : حذف درس
    DB --> CS : تأیید حذف

    CS --> UI : حذف موفق
    UI --> Student : نمایش فهرست دروس به‌روز

else انصراف دانشجو
    Student -> UI : لغو عملیات
    UI --> Student : درس حفظ شد
end

@enduml
```

## 9. نمودار فعالیت - محاسبه معدل (Activity Diagram)

```plantuml
@startuml
title نمودار فعالیت - محاسبه معدل

start

:دریافت درخواست محاسبه معدل;
:انتخاب دروس دانشجو در بازه موردنظر;
:انتخاب دروس دارای نمره;

if (آیا درس نمره‌دار وجود دارد؟) then (بله)
    :محاسبه مجموع حاصل‌ضرب نمره در واحد;
    :محاسبه مجموع واحدها;
    :معدل = مجموع حاصل‌ضرب‌ها / مجموع واحدها;
else (خیر)
    :معدل قابل محاسبه نیست;
endif

:بازگرداندن نتیجه;

stop
@enduml
```

## 10. نمودار فعالیت - نمایش داشبورد

```plantuml
@startuml
title نمودار فعالیت - نمایش داشبورد

start

:ورود موفق دانشجو;
:انتقال به داشبورد;

fork
    :دریافت جلسات کلاس امروز;
    :مرتب‌سازی بر اساس ساعت شروع;

fork again
    :دریافت موعد تکالیف و امتحانات;
    :انتخاب ۵ موعد نزدیک‌تر;
    :محاسبه روزهای باقی‌مانده;

fork again
    :دریافت اطلاعات معدل;

end fork

:نمایش اطلاعات داشبورد;

stop
@enduml
```

## 11. نمودار حالت - تکلیف (State Machine Diagram)

```plantuml
@startuml
title نمودار حالت - تکلیف

state Assignment {
    [*] --> NotDone

    NotDone --> InProgress : تغییر وضعیت توسط دانشجو
    InProgress --> Done : تغییر وضعیت توسط دانشجو
    NotDone --> Done : تغییر وضعیت توسط دانشجو

    InProgress --> NotDone : تغییر وضعیت توسط دانشجو
    Done --> InProgress : تغییر وضعیت توسط دانشجو
    Done --> NotDone : تغییر وضعیت توسط دانشجو
}

note right of Assignment
تأخیر یک وضعیت مستقل نیست.

تکلیف دارای تأخیر است اگر:
وضعیت آن انجام‌شده نباشد و
زمان فعلی از موعد آن گذشته باشد.
end note

@enduml
```

## 12. نمودار حالت - یادآوری

```plantuml
@startuml
title نمودار حالت - یادآوری

[*] --> Scheduled : ایجاد یادآوری

Scheduled --> Scheduled : تغییر موعد / تنظیم مجدد
Scheduled --> Triggered : رسیدن زمان یادآوری
Scheduled --> Cancelled : حذف تکلیف یا امتحان

Triggered --> [*]
Cancelled --> [*]

@enduml
```

## 13. نمودار حالت - اعلان

```plantuml
@startuml
title نمودار حالت - اعلان

[*] --> Unread : ایجاد اعلان

Unread --> Read : مشاهده اعلان توسط دانشجو

Read --> [*]

@enduml
```

## 14. نمودار مؤلفه (Component Diagram)

```plantuml
@startuml
title نمودار مؤلفه - UniPlan
skinparam componentStyle uml2

component "رابط کاربری" as UI

package "مؤلفه‌های UniPlan" {
    component "مدیریت حساب کاربری" as Acc
    component "مدیریت دروس" as Crs
    component "مدیریت برنامه هفتگی" as Sch
    component "تقویم تحصیلی" as Cal
    component "داشبورد" as Dsh
    component "مدیریت تکالیف" as Asg
    component "مدیریت امتحانات" as Exm
    component "مدیریت یادآوری‌ها" as Rem
    component "مدیریت نمرات و معدل" as Grd
    component "گزارش پیشرفت" as Rpt
}

UI --> Acc
UI --> Crs
UI --> Sch
UI --> Cal
UI --> Dsh
UI --> Asg
UI --> Exm
UI --> Rem
UI --> Grd
UI --> Rpt

Sch ..> Crs
Asg ..> Crs
Exm ..> Crs
Grd ..> Crs

Cal ..> Sch
Cal ..> Asg
Cal ..> Exm

Dsh ..> Sch
Dsh ..> Asg
Dsh ..> Exm
Dsh ..> Grd

Asg ..> Rem
Exm ..> Rem

@enduml
```

## 15. نمودار استقرار (Deployment Diagram)

```plantuml
@startuml
title نمودار استقرار - UniPlan

node "دستگاه کاربر" as Client {
    artifact "مرورگر وب" as Browser
}

node "سامانه UniPlan" as System {
    artifact "برنامه وب UniPlan" as WebApp
}

Browser --> WebApp : درخواست‌های وب

note right of System
پشتیبان‌گیری روزانه از پایگاه داده
end note

@enduml
```
