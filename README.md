# Fifth-
نتائج الخامس 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نظام النتائج</title>
    <style>
        body {
            background-color: black; /* الظهر لون اسود */
            color: white;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            text-align: center;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 700px;
            margin: 50px auto;
            border: 1px solid #333;
            padding: 40px;
            border-radius: 15px;
            background-color: #0a0a0a;
            box-shadow: 0 0 20px rgba(255,255,255,0.05);
        }
        input {
            padding: 15px;
            margin: 10px 0;
            width: 90%;
            border-radius: 8px;
            border: 1px solid #444;
            background-color: #1a1a1a;
            color: white;
            font-size: 16px;
            text-align: center;
        }
        button {
            padding: 15px 40px;
            background-color: #f0f0f0;
            color: black;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 18px;
            margin-top: 20px;
            font-weight: bold;
            transition: 0.3s;
        }
        button:hover {
            background-color: #ccc;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 25px;
        }
        th, td {
            border: 1px solid #444;
            padding: 12px;
            text-align: center;
        }
        th {
            color: white; /* لون اسماء المواد ابيض */
            background-color: #222;
        }
        .manager-table {
            background-color: #111;
            color: #00ff00; /* تمييز بيانات المدير باللون الأخضر */
        }
        #resultSection, #managerSection {
            display: none;
        }
        .error {
            color: #ff4d4d;
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <div class="container" id="loginSection">
        <h2 style="margin-bottom: 30px;">نظام النتائج الإلكتروني</h2>
        <input type="password" id="schoolCode" autocomplete="off">
        <br>
        <input type="password" id="secretKey" autocomplete="off">
        <br>
        <button onclick="accessSystem()">دخول</button>
        <div id="errorMessage" class="error"></div>
    </div>

    <div class="container" id="resultSection">
        <h2 id="studentName"></h2>
        <table>
            <thead>
                <tr>
                    <th>المادة</th>
                    <th>الدرجة</th>
                </tr>
            </thead>
            <tbody id="gradesBody">
                </tbody>
        </table>
        <br>
        <button onclick="location.reload()">خروج</button>
    </div>

    <div class="container" id="managerSection">
        <h2 style="color: #007bff;">لوحة تحكم المدير - أرقام الطلاب</h2>
        <table class="manager-table">
            <thead>
                <tr>
                    <th style="color: #007bff;">اسم الطالب</th>
                    <th style="color: #007bff;">الرقم السري</th>
                </tr>
            </thead>
            <tbody id="managerBody">
                </tbody>
        </table>
        <br>
        <button onclick="location.reload()">إغلاق اللوحة</button>
    </div>

    <script>
        // قاعدة البيانات
        const schoolID = "ali2027";
        const managerID = "alijassim"; // تم التحديث إلى الرمز الجديد

        const students = {
            "SL2001": { name: "إبراهيم جاسم محمد", grades: [25, 25, 25, 25, 58, 38, 35, 63, 60, 60] },
            "SL2002": { name: "إبراهيم طاهر محمود", grades: [75, 25, 25, 50, 43, 35, 55, 25, 60, 60] },
            "SL2003": { name: "أبو عبيدة حسين محمود", grades: [25, 25, 25, 28, 30, 36, 35, 55, 60, 60] },
            "SL2004": { name: "احمد صدام احمد", grades: [25, 25, 35, 25, 25, 37, 35, 25, 60, 60] },
            "SL2005": { name: "احمد علي حسين محيميد", grades: [80, 76, 90, 50, 80, 70, 65, 58, 70, 70] },
            "SL2006": { name: "احمد علي حمادي", grades: [64, 25, 50, 29, 55, 35, 50, 78, 60, 60] },
            "SL2007": { name: "احمد علي عامر جاسم", grades: [57, 40, 65, 31, 44, 35, 35, 58, 60, 60] },
            "SL2008": { name: "احمد محمد احمد", grades: [62, 50, 70, 50, 52, 36, 50, 72, 60, 60] },
            "SL2009": { name: "احمد محمد عبد فياض", grades: [62, 53, 25, 31, 52, 37, 51, 37, 60, 60] },
            "SL2010": { name: "ادهام يوسف صايل", grades: [38, 25, 30, 39, 25, 37, 35, 50, 60, 60] },
            "SL2011": { name: "ادهم اكرم ابراهيم", grades: [50, 40, 40, 31, 35, 35, 35, 50, 60, 60] },
            "SL2012": { name: "انس عباس زيدان", grades: [60, 42, 35, 36, 62, 50, 40, 62, 60, 60] },
            "SL2013": { name: "انس قاسم مرشد", grades: [68, 25, 35, 29, 44, 36, 40, 25, 60, 60] },
            "SL2014": { name: "انمار بشير جاسم", grades: [64, 57, 40, 25, 55, 50, 35, 37, 60, 60] }
        };

        const subjects = [
            "التربية الإسلامية", "اللغة العربية", "اللغة الانكليزية", 
            "الرياضيات", "التاريخ", "الجغرافية", "اقتصاد", 
            "الفلسفة", "التربية الرياضية", "التربية الفنية"
        ];

        function accessSystem() {
            const sCode = document.getElementById("schoolCode").value;
            const rawKey = document.getElementById("secretKey").value;
            const studentKey = rawKey.toUpperCase(); // لتحويل رمز الطالب للأحرف الكبيرة تلقائياً
            const error = document.getElementById("errorMessage");

            if (sCode !== schoolID) {
                error.innerText = "بيانات الدخول غير صحيحة";
                return;
            }

            // خيار المدير (يطابق الكلمة كما هي بالضبط)
            if (rawKey === managerID) {
                showManagerPanel();
                return;
            }

            // خيار الطالب
            if (students[studentKey]) {
                showStudentResult(studentKey);
            } else {
                error.innerText = "بيانات الدخول غير صحيحة";
            }
        }

        function showStudentResult(key) {
            const student = students[key];
            document.getElementById("loginSection").style.display = "none";
            document.getElementById("resultSection").style.display = "block";
            document.getElementById("studentName").innerText = "الطالب: " + student.name;
            
            let html = "";
            subjects.forEach((sub, index) => {
                let grade = student.grades[index];
                let color = grade < 50 ? "#ff4d4d" : "white";
                html += `<tr><th>${sub}</th><td style="color:${color}">${grade}</td></tr>`;
            });
            document.getElementById("gradesBody").innerHTML = html;
        }

        function showManagerPanel() {
            document.getElementById("loginSection").style.display = "none";
            document.getElementById("managerSection").style.display = "block";
            
            let html = "";
            for (let code in students) {
                html += `<tr><td>${students[code].name}</td><td>${code}</td></tr>`;
            }
            document.getElementById("managerBody").innerHTML = html;
        }
    </script>
</body>
</html>
