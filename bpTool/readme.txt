可以用"bpTool.html"為基礎，改造成一個手機也可用的版本嗎？版面美編及UI也全部重做成更專業的版本。 檔名叫做"bpTool_new.html"

-----------------

在"bpTool.html"中高低壓的標準是160~110 和95~70(見以下這段程序)。能否把這四個數字都變成可以輸入，也就是有四個input widget可以把這些數字做更換。但是default的值還是這四個，如果不改變的話。


    noteNow = "根據您輸入的資料，我們計算您的血壓分析結果是: "
    if      ((x<=160) && (x>=110) && (y<=95) && (y>=70)) { noteNow += "一切正常"; }
    else if ((x>=160) &&  (y>=95)) { noteNow += status_01; }
    else if ((x>=160) &&  (70<=y) && (y<=95)) { noteNow += status_02; }
    else if ((x>=160) &&  (y<=70)) { noteNow += status_03; }
    else if ((x<=110) &&  (y>=95)) { noteNow += status_04; }
    else if ((x<=110) &&  (y<=70)) { noteNow += status_05; }
    else if ((x<=110) &&  (70<=y) && (y<=90)) { noteNow += status_06; }
    else if ((110<=x) && (x<=160) &&  (y>=95)) { noteNow += status_07; }
    else if ((110<=x) && (x<=160) &&  (y<=70)) { noteNow += status_08; }
    document.getElementById("demo").innerHTML = noteNow
