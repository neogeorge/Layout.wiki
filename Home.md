https://vbank.tcbank.com.tw/images/loading.gif

<%@ Master Language="C#" AutoEventWireup="true" CodeFile="Main.master.cs" Inherits="MasterPage_Main" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
    <title></title>

    <!-- Css -->
    <link href="../Content/test.css" rel="stylesheet" />

    <!-- Javascript JS -->
    <script src="../Scripts/jquery-1.8.2.js"></script>
    <script src="../Scripts/test.js"></script>

    <asp:ContentPlaceHolder id="head" runat="server">
    </asp:ContentPlaceHolder>

    <!-- JS function -->
    <script type="text/javascript">
        $(document).ready(function () { });

        function showProgressBar() {
            showProgress();
            showMaskFrame();
        }

        function showProgress() {
            var pWidth = $(document).width();
            var pHeight = $(window).height();
            var progress = $('#divProgress');
            progress.css({ 'z-index': 999999, 'top': (pHeight / 2) - (progress.height() / 2), 'left': (pWidth / 2) - (progress.width() / 2) });
            progress.show();
        }

        function showMaskFrame() {
            var mWidth = $(window).width();
            var mHeight = $(document).height();
            var maskFrame = $('#divMaskFrame');
            maskFrame.css({ 'z-index': 999999, 'opacity': 0.7, 'width': mWidth, 'height': mHeight });
            maskFrame.show();
        }
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
        </asp:ContentPlaceHolder>
        <div id="divProgress" style="text-align: center; display: none; position: fixed; top: 50%; left: 50%;">
            <asp:Image ID="imgLoading" runat="server" ImageUrl="~/Images/loading.gif" />
            <br />
            <font color="#1B3563" size="2px">資料處理中</font>
        </div>
        <div id="divMaskFrame" style="background-color: #F2F4F7; display: none; left: 0px; position: absolute; top: 0px;" />
    </form>
</body>
</html>


<div>
        <asp:TextBox ID="TextBox1" runat="server" Visible="False"></asp:TextBox>

        <table border="1" style="border-color: black;">
            <tr>
                <td style="border-color: black;">
                    <asp:Label ID="Label1" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenField1" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="Label2" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenField2" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="Label3" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenField3" runat="server" />
                </td>
            </tr>
            <tr>
                <td style="border-color: black;">
                    <asp:Label ID="Label4" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenField4" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="Label5" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenField5" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="Label6" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenField6" runat="server" />
                </td>
            </tr>
            <tr>
                <td style="border-color: black;">
                    <asp:Label ID="Label7" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenField7" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="Label8" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenField8" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="Label9" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenField9" runat="server" />
                </td>
            </tr>
        </table>
        <br />
        <asp:Button ID="Button1" runat="server" Text="變更" OnClientClick="showProgressBar();" OnClick="Button1_Click" />
        <br />
        <br />
        <asp:Label ID="lblSex" runat="server" Text=""></asp:Label>
        <table border="1" style="border-color: black;">
            <tr>
                <td style="border-color: black;">
                    <asp:Label ID="LabelE7" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenFieldE7" runat="server" />
                    <asp:HiddenField ID="HiddenFieldYY7" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelE5" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenFieldE5" runat="server" />
                    <asp:HiddenField ID="HiddenFieldYY5" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelE3" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenFieldE3" runat="server" />
                    <asp:HiddenField ID="HiddenFieldYY3" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelE1" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenFieldE1" runat="server" />
                    <asp:HiddenField ID="HiddenFieldYY1" runat="server" />
                </td>
            </tr>
            <tr>
                <td style="border-color: black;">
                    <asp:Label ID="LabelE8" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenFieldE8" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelE6" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenFieldE6" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelE4" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenFieldE4" runat="server" />
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelE2" runat="server" Text=""></asp:Label>
                    <asp:HiddenField ID="HiddenFieldE2" runat="server" />
                </td>
            </tr>
        </table>
        <br />
        <table border="1" style="border-color: black;">
            <tr>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB15" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB13" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB11" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB9" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB7" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB5" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB3" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB1" runat="server" Text=""></asp:Label>
                </td>
            </tr>
            <tr>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB16" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB14" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB12" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB10" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB8" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB6" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB4" runat="server" Text=""></asp:Label>
                </td>
                <td style="border-color: black;">
                    <asp:Label ID="LabelB2" runat="server" Text=""></asp:Label>
                </td>
            </tr>
        </table>
        <br />
        <asp:Button ID="Button2" runat="server" Text="變更" OnClientClick="showProgressBar();" OnClick="Button2_Click" />
        <asp:HiddenField ID="hfIsBack" runat="server" />
    </div>






#region Property / Member Variable

    public Random rand = new Random();

    public class TestInfo
    {
        public int Index { get; set; }
        public string Name { get; set; }
        public bool IsYang { get; set; }
    }
    #endregion

    #region Event Handle

    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {
            GetRandom(this.Page.Controls);
            GetE();
        }
    }

    protected void Button1_Click(object sender, EventArgs e)
    {
        GetRandom(this.Page.Controls);
    }

    protected void Button2_Click(object sender, EventArgs e)
    {
        GetE();
    }

    #endregion

    #region Private function

    private void GetRandom(ControlCollection ctls)
    {
        List<int> listLinq = new List<int>(Enumerable.Range(1, 9));
        listLinq = listLinq.Where(o => o.ToString() != "5").OrderBy(o => rand.Next()).ToList<int>();

        int lblCount = 0, hfCount = 0;
        foreach (Control c in ctls)
        {
            if (c is Label)
            {
                lblCount++;
                var item = c as Label;

                if (item.ID == "Label" + lblCount.ToString())
                {
                    if (lblCount >= 5 && item.ID != "Label5")
                        item.Text = GetTxt(listLinq[lblCount - 2]);
                    else if (lblCount < 5)
                        item.Text = GetTxt(listLinq[lblCount - 1]);
                }
            }

            if (c is HiddenField)
            {
                hfCount++;
                var item = c as HiddenField;

                if (item.ID == "HiddenField" + hfCount.ToString())
                {
                    if (hfCount >= 5 && item.ID != "HiddenField5")
                        item.Value = listLinq[hfCount - 2].ToString();
                    else if (hfCount < 5)
                        item.Value = listLinq[hfCount - 1].ToString();
                }
            }

            if (c.HasControls())
            {
                GetRandom(c.Controls);
            }
        }
    }

    private string GetTxt(int num)
    {
        string result = string.Empty;

        switch(num)
        {
            case 1:
                result = "坎";
                break;
            case 2:
                result = "巽";
                break;
            case 3:
                result = "震";
                break;
            case 4:
                result = "坤";
                break;
            case 6:
                result = "艮";
                break;
            case 7:
                result = "兌";
                break;
            case 8:
                result = "乾";
                break;
            case 9:
                result = "離";
                break;
            default:
                break;
        }

        return result;
    }

    private bool CheckOddNumber(int num)
    {
        return (num % 2 == 1);
    }

    public int RandomS()
    {
        int iS = rand.Next(1, 10);
        return iS;
    }

    public int RandomG(bool IsYang)
    {
        int k = 1;
        List<int> listLinqS = new List<int>();

        if (!IsYang)
            k = 2;

        for (int i = k; i <= 12; i += 2)
            listLinqS.Add(i);

        listLinqS = listLinqS.OrderBy(o => rand.Next()).Take(1).ToList<int>();
        int iG = listLinqS[0];
        
        return iG;
    }

    private TestInfo GetSTxt(int num)
    {
        TestInfo result = new TestInfo();
        result.Index = num;
        switch (num)
        {
            case 1:
                result.Name = "甲";
                result.IsYang = true;
                break;
            case 2:
                result.Name = "乙";
                result.IsYang = false;
                break;
            case 3:
                result.Name = "丙";
                result.IsYang = true;
                break;
            case 4:
                result.Name = "丁";
                result.IsYang = false;
                break;
            case 5:
                result.Name = "戊";
                result.IsYang = true;
                break;
            case 6:
                result.Name = "己";
                result.IsYang = false;
                break;
            case 7:
                result.Name = "庚";
                result.IsYang = true;
                break;
            case 8:
                result.Name = "辛";
                result.IsYang = false;
                break;
            case 9:
                result.Name = "壬";
                result.IsYang = true;
                break;
            case 10:
                result.Name = "癸";
                result.IsYang = false;
                break;
            default:
                break;
        }

        return result;
    }

    private TestInfo GetGTxt(int num)
    {
        TestInfo result = new TestInfo();
        result.Index = num;
        switch (num)
        {
            case 1:
                result.Name = "子";
                result.IsYang = true;
                break;
            case 2:
                result.Name = "丑";
                result.IsYang = false;
                break;
            case 3:
                result.Name = "寅";
                result.IsYang = true;
                break;
            case 4:
                result.Name = "卯";
                result.IsYang = false;
                break;
            case 5:
                result.Name = "辰";
                result.IsYang = true;
                break;
            case 6:
                result.Name = "巳";
                result.IsYang = false;
                break;
            case 7:
                result.Name = "午";
                result.IsYang = true;
                break;
            case 8:
                result.Name = "未";
                result.IsYang = false;
                break;
            case 9:
                result.Name = "申";
                result.IsYang = true;
                break;
            case 10:
                result.Name = "酉";
                result.IsYang = false;
                break;
            case 11:
                result.Name = "戌";
                result.IsYang = true;
                break;
            case 12:
                result.Name = "亥";
                result.IsYang = false;
                break;
            default:
                break;
        }

        return result;
    }

    private void RunE(Label lbl1, Label lbl2)
    {
        int iS, iG;
        iS = RandomS();
        TestInfo sTest = GetSTxt(iS);
        lbl1.Text = sTest.Name;
        
        iG = RandomG(sTest.IsYang);
        TestInfo gTest = GetGTxt(iG);
        lbl2.Text = gTest.Name;
        
        if (lbl1.ID == "LabelE1")
        {
            if (lblSex.Text == "男")
            {
                if (sTest.IsYang)
                    hfIsBack.Value = "0";
                else
                    hfIsBack.Value = "1";
            }
            else
            {
                if (sTest.IsYang)
                    hfIsBack.Value = "1";
                else
                    hfIsBack.Value = "0";
            }
        }

        if (lbl1.ID == "LabelE3" && lbl2.ID == "LabelE4")
        {
            bool isBack = (hfIsBack.Value == "1");
            GetTex(iS, iG, isBack, this.Page.Controls);
        }
    }

    private void GetE()
    {
        GetSex();
        RunE(LabelE1, LabelE2);
        RunE(LabelE3, LabelE4);
        RunE(LabelE5, LabelE6);
        RunE(LabelE7, LabelE8);
    }

    private void GetSex()
    {
        List<int> listLinqS = new List<int>();
        listLinqS.Add(1); listLinqS.Add(2);
        listLinqS = listLinqS.OrderBy(o => rand.Next()).Take(1).ToList<int>();

        if (listLinqS[0] == 1)
            lblSex.Text = "男";
        else
            lblSex.Text = "女";
    }

    private void GetTex(int i1, int i2, bool IsBack, ControlCollection ctls)
    {
        int lblCount = 0;
        List<Label> lblList = new List<Label>();

        foreach (Control c in ctls)
        {
            if (c is Label)
            {
                var item = c as Label;
                if (item.ID.Contains("LabelB"))
                {
                    lblList.Add(item);
                }
            }

            if (c.HasControls())
            {
                GetTex(i1, i2, IsBack, c.Controls);
            }
        }

        lblList = lblList.OrderBy(p => int.Parse(p.ID.Substring(6, (p.ID.Length - 6)))).ToList();

        foreach (var lbl in lblList)
        {
            lblCount++;

            if (!IsBack)
            {
                if (CheckOddNumber(lblCount))
                {
                    if (i1 < 10)
                        i1++;
                    else
                        i1 = 1;
                }
                else
                {
                    if (i2 < 12)
                        i2++;
                    else
                        i2 = 1;
                }
            }
            else
            {
                if (CheckOddNumber(lblCount))
                {
                    if (i1 > 1)
                        i1--;
                    else
                        i1 = 10;
                }
                else
                {
                    if (i2 > 1)
                        i2--;
                    else
                        i2 = 12;
                }
            }

            if (CheckOddNumber(lblCount))
            {
                TestInfo sTest = GetSTxt(i1);
                lbl.Text = sTest.Name;
            }
            else
            {
                TestInfo gTest = GetGTxt(i2);
                lbl.Text = gTest.Name;
            }
        }
    }

    #endregion