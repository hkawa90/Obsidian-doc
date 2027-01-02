
## Articles
- [C# Win32API完全入門 #Windows - Qiita](https://qiita.com/nekotadon/items/f376d17de85dfb84fbd5)
## Inject Keyboard Event


Win32APIをPowershellから呼び出せるようにし，`GetForegroundWindow()`でアクティブウィンドウのウィンドウハンドルを取得し，`ImmGetDefaultIMEWnd()`でIMEのウィンドウハンドルを取得する．  
そのウィンドウハンドルに対して，IMEの状態を取得・変更する命令を送っている
```powershell
set-variable -name WM_IME_CONTROL -value 0x0283 -option constant

set-variable -name IMC_GETOPENSTATUS   -value 0x05 -option constant
set-variable -name IMC_SETOPENSTATUS   -value 0x06 -option constant

$ime_code = @"
    [DllImport("user32.dll")]
    public static extern IntPtr GetForegroundWindow();
    [DllImport("user32.dll")]
    public static extern IntPtr SendMessage(IntPtr hWnd, uint Msg, int wParam, int lParam);
    [DllImport("imm32.dll")]
    public static extern IntPtr ImmGetDefaultIMEWnd(IntPtr hWnd);
"@

if(!('Win32.Ime' -as [type])) {
    Add-Type $ime_code -Name Ime -Namespace Win32
}

$window_handle = [Win32.Ime]::GetForegroundWindow()
echo $window_handle

$ime_handle = [Win32.Ime]::ImmGetDefaultIMEWnd($window_handle)
echo $ime_handle

$enableIME = ([Win32.Ime]::SendMessage($ime_handle, $WM_IME_CONTROL, $IMC_GETOPENSTATUS, 0) -ne 0)

if (!$enableIME) {
    echo "IME turn to ON"
    $null = [Win32.Ime]::SendMessage($ime_handle, $WM_IME_CONTROL, $IMC_SETOPENSTATUS, 1)
}
```

- [PowerShellでコマンド実行したらIMEをオフにする | たっぷす庵](https://stuncloud.wordpress.com/2014/11/19/powershell_turnoff_ime_automatically/)
- [C#でIMEの変換モードを監視・変更する #Win32API - Qiita](https://qiita.com/kob58im/items/a1644b36366f4d094a2c)
- [PowerShellでキーボード入力を自動化する方法 | 水戸スヤのSE備忘録](https://mitosuya.net/automation-input-keyboard)
- [左右 Command キーで日本語入力をオフ/オンするやつの Windows 版を作った](https://zenn.dev/ykiu/articles/b67a0bdeecad0d)
	- [ctrl-ja/README.md at main · ykiu/ctrl-ja · GitHub](https://github.com/ykiu/ctrl-ja/blob/main/README.md)
- [WM\_IME\_CONTROL メッセージ (Winuser.h) - Win32 apps | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/win32/intl/wm-ime-control)
- [Simulating a keystroke in Win32 (C or C++) using SendInput | ad hocumentation • n. fast documentation of ideas and solutions.](https://batchloaf.wordpress.com/2012/04/17/simulating-a-keystroke-in-win32-c-or-c-using-sendinput/)
- [GitHub - behzad62/InputEmulator: Mouse and Keyboard input injection, filtering and modification](https://github.com/behzad62/InputEmulator)
- [SendKeys Method | Microsoft Learn](https://learn.microsoft.com/en-us/previous-versions/office/developer/office-xp/aa202943(v=office.10)?redirectedfrom=MSDN)

[SendInput 関数 (winuser.h) - Win32 apps | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-sendinput)
```c
//**********************************************************************
//
// Sends Win + D to toggle to the desktop
//
//**********************************************************************
void ShowDesktop()
{
    OutputString(L"Sending 'Win-D'\r\n");
    INPUT inputs[4] = {};
    ZeroMemory(inputs, sizeof(inputs));

    inputs[0].type = INPUT_KEYBOARD;
    inputs[0].ki.wVk = VK_LWIN;
   
    inputs[1].type = INPUT_KEYBOARD;
    inputs[1].ki.wVk = 'D';

    inputs[2].type = INPUT_KEYBOARD;
    inputs[2].ki.wVk = 'D';
    inputs[2].ki.dwFlags = KEYEVENTF_KEYUP;

    inputs[3].type = INPUT_KEYBOARD;
    inputs[3].ki.wVk = VK_LWIN;
    inputs[3].ki.dwFlags = KEYEVENTF_KEYUP;

    UINT uSent = SendInput(ARRAYSIZE(inputs), inputs, sizeof(INPUT));
    if (uSent != ARRAYSIZE(inputs))
    {
        OutputString(L"SendInput failed: 0x%x\n", HRESULT_FROM_WIN32(GetLastError()));
    } 
}
```

```cpp
#include <iostream>
#include <Windows.h>
#pragma comment (lib, "imm32.lib")
#define IMC_GETOPENSTATUS 0x0005
using namespace std;

int main() {
    while (true) {
        HWND hIME = ImmGetDefaultIMEWnd(GetForegroundWindow());
        LRESULT status = SendMessage(hIME, WM_IME_CONTROL, IMC_GETOPENSTATUS, 0);
        cout << (status ? "Korean" : "English") << endl;

        status = SendMessage(hIME, WM_IME_CONTROL, 0x01, 0);
        cout << status << "-0x01" << endl;
        /*status = SendMessage(hIME, WM_IME_CONTROL, 0x02, 0);
        cout << status << "-0x02" << endl;
        status = SendMessage(hIME, WM_IME_CONTROL, 0x03, 0);
        cout << status << "-0x03" << endl;
        status = SendMessage(hIME, WM_IME_CONTROL, 0x04, 0);
        cout << status << "-0x04" << endl;
        status = SendMessage(hIME, WM_IME_CONTROL, 0x06, 0);
        cout << status << "-0x06" << endl;
        status = SendMessage(hIME, WM_IME_CONTROL, 0x0D, 0);
        cout << status << "-0x0D" << endl;
        status = SendMessage(hIME, WM_IME_CONTROL, 0x0E, 0);
        cout << status << "-0x0E" << endl;
        status = SendMessage(hIME, WM_IME_CONTROL, 0x11, 0);
        cout << status << "-0x11" << endl;
        status = SendMessage(hIME, WM_IME_CONTROL, 0x12, 0);
        cout << status << "-0x12" << endl;
        status = SendMessage(hIME, WM_IME_CONTROL, 0x13, 0);
        cout << status << "-0x13" << endl;*/

        Sleep(10000);
    }
    return 0;
}
```

```c#

using System;
using System.Windows.Forms;
using System.Runtime.InteropServices;

namespace TestIme
{
    public class Form1 : Form
    {
        public Form1()
        {
            Timer timer = new Timer();
            timer.Interval = 1000;
            timer.Tick += timer1_Tick;
            timer.Start();
        }

        [DllImport("User32.dll")]
        static extern int SendMessage(IntPtr hWnd, uint Msg, IntPtr wParam, IntPtr lParam);
        [DllImport("imm32.dll")]
        static extern IntPtr ImmGetDefaultIMEWnd(IntPtr hWnd);
        [DllImport("user32.dll")]
        static extern bool GetGUIThreadInfo(uint dwthreadid, ref GUITHREADINFO lpguithreadinfo);

        [StructLayout(LayoutKind.Sequential)]
        public struct GUITHREADINFO
        {
            public int cbSize;
            public int flags;
            public IntPtr hwndActive;
            public IntPtr hwndFocus;
            public IntPtr hwndCapture;
            public IntPtr hwndMenuOwner;
            public IntPtr hwndMoveSize;
            public IntPtr hwndCaret;
            public System.Drawing.Rectangle rcCaret;
        }

        const int WM_IME_CONTROL = 0x283;
        const int IMC_GETCONVERSIONMODE = 1;
        const int IMC_SETCONVERSIONMODE = 2;
        const int IMC_GETOPENSTATUS = 5;
        const int IMC_SETOPENSTATUS = 6;

        const int IME_CMODE_NATIVE    =  1;
        const int IME_CMODE_KATAKANA  =  2;
        const int IME_CMODE_FULLSHAPE =  8;
        const int IME_CMODE_ROMAN     = 16;

        const int CMode_HankakuKana = IME_CMODE_ROMAN | IME_CMODE_KATAKANA | IME_CMODE_NATIVE;
        const int CMode_ZenkakuEisu = IME_CMODE_ROMAN | IME_CMODE_FULLSHAPE;
        const int CMode_Hiragana    = IME_CMODE_ROMAN | IME_CMODE_FULLSHAPE | IME_CMODE_NATIVE;
        const int CMode_ZenkakuKana = IME_CMODE_ROMAN | IME_CMODE_FULLSHAPE | IME_CMODE_KATAKANA | IME_CMODE_NATIVE;
        // 実験してみた結果
        // 19 :カ 半角カナ                     0001 0011
        // 24 :Ａ 全角英数                     0001 1000
        // 25 :あ ひらがな（漢字変換モード）   0001 1001
        // 27 :   全角カナ                     0001 1011

        // 半角カナ/全角英数/カタカナ モードを強制的に「ひらがな」モードに変更する
        private void timer1_Tick(object sender, EventArgs e)
        {
            //IME状態の取得
            GUITHREADINFO gti = new GUITHREADINFO();
            gti.cbSize = Marshal.SizeOf(gti);

            if ( !GetGUIThreadInfo(0, ref gti) ) {
                Console.WriteLine("GetGUIThreadInfo failed");
                throw new System.ComponentModel.Win32Exception(); // 2019.8.21追記:まれにここに来てしまう場合あるようなので throw せずに return; させたほうがよいかも
            }
            IntPtr imwd = ImmGetDefaultIMEWnd(gti.hwndFocus);

            int  imeConvMode = SendMessage(imwd, WM_IME_CONTROL, (IntPtr)IMC_GETCONVERSIONMODE, IntPtr.Zero);
            bool imeEnabled = (SendMessage(imwd, WM_IME_CONTROL, (IntPtr)IMC_GETOPENSTATUS, IntPtr.Zero) != 0);

            Console.WriteLine(imeEnabled.ToString() + " status code:"+imeConvMode.ToString());

            if ( imeEnabled ) {
                switch ( imeConvMode ) {
                case CMode_Hiragana:
                    /* Nothing to do */
                    break;
                case CMode_HankakuKana: /* through */
                case CMode_ZenkakuEisu: /* through */
                case CMode_ZenkakuKana:
                    SendMessage(imwd, WM_IME_CONTROL, (IntPtr)IMC_SETCONVERSIONMODE, (IntPtr)CMode_Hiragana); // ひらがなモードに設定
                    break;
                default:
                    /* Nothing to do */
                    /* 環境によっては上のcaseをやめてここに飛ばしたほうがよいかも */
                    break;
                }
            }/* else 無変換(半角英数) */
        }

        [STAThread]
        static void Main(){
            Application.Run(new Form1());
        }
    }
}


```

### C++
```cpp
#include <iostream>

#include <Windows.h>
#include <winerror.h>
#include <errhandlingapi.h>
#include <WinUser.h>
#pragma comment (lib, "imm32.lib")

//**********************************************************************
//
// Sends Win + D to toggle to the desktop
//
//**********************************************************************
void ShowDesktop()
{
	//   OutputString(L"Sending 'Win-D'\r\n");
	INPUT inputs[4] = {};
	ZeroMemory(inputs, sizeof(inputs));

	inputs[0].type = INPUT_KEYBOARD;
	inputs[0].ki.wVk = VK_LWIN;

	inputs[1].type = INPUT_KEYBOARD;
	inputs[1].ki.wVk = 'D';

	inputs[2].type = INPUT_KEYBOARD;
	inputs[2].ki.wVk = 'D';
	inputs[2].ki.dwFlags = KEYEVENTF_KEYUP;

	inputs[3].type = INPUT_KEYBOARD;
	inputs[3].ki.wVk = VK_LWIN;
	inputs[3].ki.dwFlags = KEYEVENTF_KEYUP;

	UINT uSent = SendInput(ARRAYSIZE(inputs), inputs, sizeof(INPUT));
	if (uSent != ARRAYSIZE(inputs))
	{
		// OutputString(L"SendInput failed: 0x%x\n", HRESULT_FROM_WIN32(GetLastError()));
	}
}

void InjectKey(WORD key)
{
	//   OutputString(L"Sending 'Win-D'\r\n");
	INPUT inputs[4] = {};
	ZeroMemory(inputs, sizeof(inputs));

	inputs[0].type = INPUT_KEYBOARD;
	inputs[0].ki.wVk = key;

	inputs[3].type = INPUT_KEYBOARD;
	inputs[3].ki.wVk = key;
	inputs[3].ki.dwFlags = KEYEVENTF_KEYUP;

	UINT uSent = SendInput(ARRAYSIZE(inputs), inputs, sizeof(INPUT));
	if (uSent != ARRAYSIZE(inputs))
	{
		// OutputString(L"SendInput failed: 0x%x\n", HRESULT_FROM_WIN32(GetLastError()));
	}
}

void ImeOn()
{
	//   OutputString(L"Sending 'Win-D'\r\n");
	INPUT inputs[2] = {};
	ZeroMemory(inputs, sizeof(inputs));

	inputs[0].type = INPUT_KEYBOARD;
	inputs[0].ki.wVk = VK_IME_ON;

	inputs[1].type = INPUT_KEYBOARD;
	inputs[1].ki.wVk = VK_IME_ON;
	inputs[1].ki.dwFlags = KEYEVENTF_KEYUP;

	UINT uSent = SendInput(ARRAYSIZE(inputs), inputs, sizeof(INPUT));
	if (uSent != ARRAYSIZE(inputs))
	{
		std::cerr << "failed... " << HRESULT_FROM_WIN32(GetLastError());
		// OutputString(L"SendInput failed: 0x%x\n", HRESULT_FROM_WIN32(GetLastError()));
	}
}


void ImeOff()
{
	//   OutputString(L"Sending 'Win-D'\r\n");
	INPUT inputs[2] = {};
	ZeroMemory(inputs, sizeof(inputs));

	inputs[0].type = INPUT_KEYBOARD;
	inputs[0].ki.wVk = VK_IME_OFF;

	inputs[1].type = INPUT_KEYBOARD;
	inputs[1].ki.wVk = VK_IME_OFF;
	inputs[1].ki.dwFlags = KEYEVENTF_KEYUP;

	UINT uSent = SendInput(ARRAYSIZE(inputs), inputs, sizeof(INPUT));
	if (uSent != ARRAYSIZE(inputs))
	{
		std::cerr << "failed... " << HRESULT_FROM_WIN32(GetLastError());
		// OutputString(L"SendInput failed: 0x%x\n", HRESULT_FROM_WIN32(GetLastError()));
	}
}

#include <imm.h>
void ImeOpenStatus()
{
	const int IMC_GETOPENSTATUS = 5;

	BOOL r;
	HWND hWnd;
	PGUITHREADINFO pgui = new GUITHREADINFO;
	ZeroMemory(pgui, sizeof(GUITHREADINFO));
	pgui->cbSize = sizeof(GUITHREADINFO);
	r = GetGUIThreadInfo(NULL /* 0 is foreground thread */, pgui);
	hWnd = ImmGetDefaultIMEWnd(pgui->hwndFocus);
	std::cout << "flags:" << pgui->flags << std::endl;;
	std::cout << "hwndFocus:" << pgui->hwndFocus << std::endl;;
	std::cout << "hwndActive:" << pgui->hwndActive << std::endl;;
	std::cout << "hwndCapture:" << pgui->hwndCapture << std::endl;;
	std::cout << "hwndMenuOwner:" << pgui->hwndMenuOwner << std::endl;;
	std::cout << "hwndMoveSize:" << pgui->hwndMoveSize << std::endl;;
	std::cout << "hwndCaret:" << pgui->hwndCaret << std::endl;;
	LRESULT status = SendMessage(hWnd, WM_IME_CONTROL, IMC_GETOPENSTATUS, 0);
	std::cout << "IME is " << (status ? "Opened" : "Closed") << std::endl;
	// SendMessage(hWnd, WM_IME_CONTROL, (WPARAM)IMC_GETCONVERSIONMODE, );
	delete pgui;
}


void ImeGetConvMode()
{
	const int IMC_GETCONVERSIONMODE = 1;

	BOOL r;
	HWND hWnd;
	PGUITHREADINFO pgui = new GUITHREADINFO;
	ZeroMemory(pgui, sizeof(GUITHREADINFO));
	r = GetGUIThreadInfo(NULL /* 0 is foreground thread */, pgui);
	hWnd = ImmGetDefaultIMEWnd(pgui->hwndFocus);
	LRESULT status = SendMessage(hWnd, WM_IME_CONTROL, IMC_GETCONVERSIONMODE, 0);
	std::cout << "IME MODE is " << status << std::endl;
	// SendMessage(hWnd, WM_IME_CONTROL, (WPARAM)IMC_GETCONVERSIONMODE, );
	delete pgui;
}

/*
[]	 0 = かな入力 半角英数[]
[]	 3 = かな入力 半角カナ[]
[]	 8 = かな入力 全角英数[]
[]	 9 = かな入力 全角ひらがな[]
[]	11 = かな入力 全角カタカナ[]
[]	16 = ローマ字入力 半角英数[]
[]	19 = ローマ字入力 半角カタカナ[]
[]	24 = ローマ字入力 全角英数[]
[]	25 = ローマ字入力 全角ひらがな[]
[]	27 = ローマ字入力 全角カタカナ[]
*/
void ImeSetConvMode(WORD mode)
{
	const int IMC_SETCONVERSIONMODE = 2;

	BOOL r;
	HWND hWnd;
	PGUITHREADINFO pgui = new GUITHREADINFO;
	ZeroMemory(pgui, sizeof(GUITHREADINFO));
	r = GetGUIThreadInfo(NULL /* 0 is foreground thread */, pgui);
	hWnd = ImmGetDefaultIMEWnd(pgui->hwndFocus);
	LRESULT status = SendMessage(hWnd, WM_IME_CONTROL, IMC_SETCONVERSIONMODE, mode);
	std::cout << "IME MODE is " << status << std::endl;
	// SendMessage(hWnd, WM_IME_CONTROL, (WPARAM)IMC_GETCONVERSIONMODE, );
	delete pgui;
}

#include <string>
#include <vector>
#include <algorithm>
using namespace std;

vector<string> split(const string& str, const char& delim) {
	typedef string::const_iterator iter;
	iter beg = str.begin();
	vector<string> tokens;

	while (beg != str.end()) {
		//cout << ":" << beg._Myptr << ":" << endl;
		iter temp = find(beg, str.end(), delim);
		if (beg != str.end())
			tokens.push_back(string(beg, temp));
		beg = temp;
		while ((beg != str.end()) && (*beg == delim))
			beg++;
	}

	return tokens;
}

#include <regex>
void TextParser()
{
	std::string Input{
	"Hello World, Goodbye World" };
	std::regex Pattern{
		"(Hello|Goodbye) (World|Everyone)" };
	std::sregex_iterator Iterator{
		Input.begin(), Input.end(), Pattern };
	std::sregex_iterator End;

	while (Iterator != End) {
		std::cout << "Match";
		for (auto Match : *Iterator) {
			std::cout << "\n  Submatch: " << Match;
		}
		std::cout << "\n\n";
		++Iterator;
	}
}


#include <string.h>

#include <map>
// 仮想キー コード https://learn.microsoft.com/ja-jp/windows/win32/inputdev/virtual-key-codes
std::map<std::string, WORD> keyMap = { {"VK_LBUTTON", 0x01},
			{"VK_RBUTTON", VK_RBUTTON},
			{"VK_CANCEL", VK_CANCEL},
	{"VK_MBUTTON", VK_MBUTTON},
	{"VK_XBUTTON1", VK_XBUTTON1},
	{"VK_XBUTTON2", VK_XBUTTON2},
	{"VK_BACK", VK_BACK},
	{"VK_TAB", VK_TAB},
	{"VK_CLEAR", VK_CLEAR},
	{"VK_RETURN", VK_RETURN},
	{"VK_SHIFT", VK_SHIFT},
	{"VK_CONTROL", VK_CONTROL},
	{"VK_MENU", VK_MENU},
	{"VK_PAUSE", VK_PAUSE},
	{"VK_CAPITAL", VK_CAPITAL},
	{"VK_KANA", VK_KANA},
	{"VK_HANGUL", VK_HANGUL},
	{"VK_IME_ON", VK_IME_ON},
	{"VK_JUNJA", VK_JUNJA},
	{"VK_FINAL", VK_FINAL},
	{"VK_HANJA", VK_HANJA},
	{"VK_KANJI", VK_KANJI},
	{"VK_IME_OFF", VK_IME_OFF},
	{"VK_ESCAPE", VK_ESCAPE},
	{"VK_CONVERT", VK_CONVERT},
	{"VK_NONCONVERT", VK_NONCONVERT},
	{"VK_ACCEPT", VK_ACCEPT},
	{"VK_MODECHANGE", VK_MODECHANGE},
	{"VK_SPACE", VK_SPACE},
	{"VK_PRIOR", VK_PRIOR},
	{"VK_NEXT", VK_NEXT},
	{"VK_END", VK_END},
	{"VK_HOME", VK_HOME},
	{"VK_LEFT", VK_LEFT},
	{"VK_UP", VK_UP},
	{"VK_RIGHT", VK_RIGHT},
	{"VK_DOWN", VK_DOWN},
	{"VK_SELECT", VK_SELECT},
	{"VK_PRINT", VK_PRINT},
	{"VK_EXECUTE", VK_EXECUTE},
	{"VK_SNAPSHOT", VK_SNAPSHOT},
	{"VK_INSERT", VK_INSERT},
	{"VK_DELETE", VK_DELETE},
	{"VK_HELP", VK_HELP},
	{"0", 0x30},
	{"1", 0x31},
	{"2", 0x32},
	{"3", 0x33},
	{"4", 0x34},
	{"5", 0x35},
	{"6", 0x36},
	{"7", 0x37},
	{"8", 0x38},
	{"9", 0x39},
	{"A", 0x41},
	{"B", 0x42},
	{"C", 0x43},
	{"D", 0x44},
	{"E", 0x45},
	{"F", 0x46},
	{"G", 0x47},
	{"H", 0x48},
	{"I", 0x49},
	{"J", 0x4a},
	{"K", 0x4b},
	{"L", 0x4c},
	{"M", 0x4d},
	{"N", 0x4e},
	{"O", 0x4f},
	{"P", 0x50},
	{"Q", 0x51},
	{"R", 0x52},
	{"S", 0x53},
	{"T", 0x54},
	{"U", 0x55},
	{"V", 0x56},
	{"W", 0x57},
	{"X", 0x58},
	{"Y", 0x59},
	{"Z", 0x5a},
	{"VK_LWIN", VK_LWIN},
	{"VK_RWIN", VK_RWIN},
	{"VK_APPS", VK_APPS},
	{"VK_SLEEP", VK_SLEEP},
	{"VK_NUMPAD0", VK_NUMPAD0},
	{"VK_NUMPAD1", VK_NUMPAD1},
	{"VK_NUMPAD2", VK_NUMPAD2},
	{"VK_NUMPAD3", VK_NUMPAD3},
	{"VK_NUMPAD4", VK_NUMPAD4},
	{"VK_NUMPAD5", VK_NUMPAD5},
	{"VK_NUMPAD6", VK_NUMPAD6},
	{"VK_NUMPAD7", VK_NUMPAD7},
	{"VK_NUMPAD8", VK_NUMPAD8},
	{"VK_NUMPAD9", VK_NUMPAD9},
	{"VK_MULTIPLY", VK_MULTIPLY},
	{"VK_ADD", VK_ADD},
	{"VK_SEPARATOR", VK_SEPARATOR},
	{"VK_SUBTRACT", VK_SUBTRACT},
	{"VK_DECIMAL", VK_DECIMAL},
	{"VK_DIVIDE", VK_DIVIDE},
	{"VK_F1", VK_F1},
	{"VK_F2", VK_F2},
	{"VK_F3", VK_F3},
	{"VK_F4", VK_F4},
	{"VK_F5", VK_F5},
	{"VK_F6", VK_F6},
	{"VK_F7", VK_F7},
	{"VK_F8", VK_F8},
	{"VK_F9", VK_F9},
	{"VK_F10", VK_F10},
	{"VK_F11", VK_F11},
	{"VK_F12", VK_F12},
	{"VK_F13", VK_F13},
	{"VK_F14", VK_F14},
	{"VK_F15", VK_F15},
	{"VK_F16", VK_F16},
	{"VK_F17", VK_F17},
	{"VK_F18", VK_F18},
	{"VK_F19", VK_F19},
	{"VK_F20", VK_F20},
	{"VK_F21", VK_F21},
	{"VK_F22", VK_F22},
	{"VK_F23", VK_F23},
	{"VK_F24", VK_F24},
	{"VK_NUMLOCK", VK_NUMLOCK},
	{"VK_SCROLL", VK_SCROLL},
	{"VK_LSHIFT", VK_LSHIFT},
	{"VK_RSHIFT", VK_RSHIFT},
	{"VK_LCONTROL", VK_LCONTROL},
	{"VK_RCONTROL", VK_RCONTROL},
	{"VK_LMENU", VK_LMENU},
	{"VK_RMENU", VK_RMENU},
	{"VK_BROWSER_BACK", VK_BROWSER_BACK},
	{"VK_BROWSER_FORWARD", VK_BROWSER_FORWARD},
	{"VK_BROWSER_REFRESH", VK_BROWSER_REFRESH},
	{"VK_BROWSER_STOP", VK_BROWSER_STOP},
	{"VK_BROWSER_SEARCH", VK_BROWSER_SEARCH},
	{"VK_BROWSER_FAVORITES", VK_BROWSER_FAVORITES},
	{"VK_BROWSER_HOME", VK_BROWSER_HOME},
	{"VK_VOLUME_MUTE", VK_VOLUME_MUTE},
	{"VK_VOLUME_DOWN", VK_VOLUME_DOWN},
	{"VK_VOLUME_UP", VK_VOLUME_UP},
	{"VK_MEDIA_NEXT_TRACK", VK_MEDIA_NEXT_TRACK },
	{"VK_MEDIA_PREV_TRACK", VK_MEDIA_PREV_TRACK },
	{"VK_MEDIA_STOP", VK_MEDIA_STOP },
	{ "VK_MEDIA_PLAY_PAUSE", VK_MEDIA_PLAY_PAUSE },
	{ "VK_LAUNCH_MAIL", VK_LAUNCH_MAIL },
	{ "VK_LAUNCH_MEDIA_SELECT", VK_LAUNCH_MEDIA_SELECT },
	{ "VK_LAUNCH_APP1", VK_LAUNCH_APP1 },
	{ "VK_LAUNCH_APP2", VK_LAUNCH_APP2 },
	{ "VK_OEM_1", VK_OEM_1 },
	{ "VK_OEM_PLUS", VK_OEM_PLUS },
	{ "VK_OEM_COMMA", VK_OEM_COMMA },
	{ "VK_OEM_MINUS", VK_OEM_MINUS },
	{ "VK_OEM_PERIOD", VK_OEM_PERIOD },
	{ "VK_OEM_2", VK_OEM_2 },
	{ "VK_OEM_3", VK_OEM_3 },
	{ "VK_OEM_4", VK_OEM_4 },
	{ "VK_OEM_5", VK_OEM_5 },
	{ "VK_OEM_6", VK_OEM_6 },
	{ "VK_OEM_7", VK_OEM_7 },
	{ "VK_OEM_8", VK_OEM_8 },
	{ "VK_OEM_102", VK_OEM_102 },
	{ "VK_PROCESSKEY", VK_PROCESSKEY },
	{ "VK_PACKET", VK_PACKET },
	{ "VK_ATTN", VK_ATTN },
	{ "VK_CRSEL", VK_CRSEL },
	{ "VK_EXSEL", VK_EXSEL },
	{ "VK_EREOF", VK_EREOF },
	{ "VK_PLAY", VK_PLAY },
	{ "VK_ZOOM", VK_ZOOM },
	{ "VK_NONAME", VK_NONAME },
	{ "VK_PA1", VK_PA1 },
	{ "VK_OEM_CLEAR", VK_OEM_CLEAR },
};
#include <vector>

vector<WORD> ParseKeyCode(std::string input)
{
	std::regex Pattern{
		"\\{([a-zA-Z_]+)\\}" };
	std::sregex_iterator Iterator{
		input.begin(), input.end(), Pattern };
	std::sregex_iterator End;
	std::vector<WORD> keys;
	//extern std::map<std::string, WORD> KyeMap;

	while (Iterator != End) {
		//std::cout << "Match";
		int index = 0;
		for (auto Match : *Iterator) {
			//std::cout << "\n  Submatch: " << Match;
			index++;
			if (index == 2) {
				if (keyMap.count(Match) > 0) {
					keys.push_back(keyMap[Match]);
				}
			}
		}
		//std::cout << "\n\n";

		++Iterator;
	}
	return keys;
}


void SendKeys(vector<WORD> s)
{
	INPUT inputs[2] = {};
	std::vector<WORD>::iterator it;

	for (it = s.begin(); it != s.end(); ++it) {
		memset(inputs, sizeof(INPUT), 2);
		inputs[0].type = INPUT_KEYBOARD;
		inputs[0].ki.wVk = *it;

		inputs[1].type = INPUT_KEYBOARD;
		inputs[1].ki.wVk = *it;
		inputs[1].ki.dwFlags = KEYEVENTF_KEYUP;
		UINT uSent = SendInput((UINT)s.size(), inputs, sizeof(INPUT));
		if (uSent != (UINT)s.size())
		{
			std::cerr << "failed... " << HRESULT_FROM_WIN32(GetLastError());
			// OutputString(L"SendInput failed: 0x%x\n", HRESULT_FROM_WIN32(GetLastError()));
		}
	}
}

/*
* 引数のキーコードを同時にオン・オフを行うようにする
*/
void SendSimuKeys(vector<WORD> s)
{
	INPUT inputs[1] = {};
	std::vector<WORD>::iterator it;

	for (it = s.begin(); it != s.end(); ++it) {
		memset(inputs, sizeof(INPUT), 1);
		inputs[0].type = INPUT_KEYBOARD;
		inputs[0].ki.wVk = *it;

		UINT uSent = SendInput((UINT)s.size(), inputs, sizeof(INPUT));
		if (uSent != s.size())
		{
			std::cerr << "failed... " << HRESULT_FROM_WIN32(GetLastError());
			// OutputString(L"SendInput failed: 0x%x\n", HRESULT_FROM_WIN32(GetLastError()));
		}
	}
	for (it = s.begin(); it != s.end(); ++it) {
		memset(inputs, sizeof(INPUT), 1);
		inputs[0].type = INPUT_KEYBOARD;
		inputs[0].ki.wVk = *it;
		inputs[0].ki.dwFlags = KEYEVENTF_KEYUP;

		UINT uSent = SendInput((UINT)s.size(), inputs, sizeof(INPUT));
		if (uSent != s.size())
		{
			std::cerr << "failed... " << HRESULT_FROM_WIN32(GetLastError());
			// OutputString(L"SendInput failed: 0x%x\n", HRESULT_FROM_WIN32(GetLastError()));
		}
	}
}

/*
* 第1引数に下記フォーマットで仮想コードを指定してSendInput()でキーコードをキーボードから入力した
* ようにふるまう。独立したキーコードはスペース区切りで、同時にオン・オフするキーコードは`-`で
* 結合する。
* {仮想キーコード1}-{仮想キーコード2} {仮想キーコード3}
* ex) 下記を実行することで`Ab`とキーボード入力が発生する
* > keyInjection "{VK_SHIFT}-{A} {B}"
*/
#ifndef _DLL
int main(int argc, char* argv[])
{
	//std::cout << "argc: " << argc << "\r\n";
	if (argc == 2) {
		std::vector<string> keyStrokeStr = split(argv[1], ' ');

		for (size_t i = 0; i < keyStrokeStr.size(); ++i) {
			vector<WORD> keyCodes = ParseKeyCode(keyStrokeStr.at(i));
			SendSimuKeys(keyCodes);
		}
	}
}
#endif // !_DLL
```

#### MapVirtualKey
- [MapVirtualKeyA 関数 (winuser.h) - Win32 apps | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-mapvirtualkeya)
  仮想キー コードをスキャン コードまたは文字値に変換 (マップ) するか、スキャン コードを仮想キー コードに変換します。

#### # WM_GETTEXT メッセージ
- [WM\_GETTEXT メッセージ (Winuser.h) - Win32 apps | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/win32/winmsg/wm-gettext)
  ウィンドウに対応するテキストを、呼び出し元によって提供されるバッファーにコピーします。
	- GetWindowText
#### WindowFromPoint
- [WindowFromPoint 関数 (winuser.h) - Win32 apps | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-windowfrompoint)
  指定したポイントを含むウィンドウへのハンドルを取得します。
## Capturing Keyboard Event

- [[Hook]]

## マウス直下の文字列取得

>マウス座標のWindow Hnadleを取得して、WM_PAINT送信。TextOutなどのAPI Hookで出力文字列を取得する

- [Windowsの高解像度対応で嵌った話 #C# - Qiita](https://qiita.com/kob58im/items/9dabf54444b01519f5e7)
	- C#で、[クリックした位置の`AutomationElement`](https://docs.microsoft.com/en-us/dotnet/api/system.windows.automation.automationelement.frompoint?view=netframework-4.8)を取得して情報を表示するプログラムを作っていて、[ディスプレイに描画](https://puarts.com/?pid=1146)するときにずれたので調べてみた。

### API Hooking

- Articles
	- [APIフック (Cライブラリ関数やWindowsAPIの書き換え) と、その応用例 #C++ - Qiita](https://qiita.com/kobake@github/items/8d3d3637c7af0b270098)
		- [APIフック (Cライブラリ関数やWindowsAPIの書き換え) と、その応用例 ref: http://qiita.com/items/8d3d3637c7af0b270098](https://gist.github.com/kobake/5774678)
	- [ReactのHooksを理解しよう：基本から応用まで #JavaScript - Qiita](https://qiita.com/K_k_01/items/62d74b205fa2325dc742)
	- [Windows API hooking. Simple C++ example. - cocomelonc](https://cocomelonc.github.io/tutorial/2021/11/30/basic-hooking-1.html)
		- [Windows API hooking part 2. Simple C++ example. - cocomelonc](https://cocomelonc.github.io/tutorial/2022/03/08/basic-hooking-2.html)
	- [Windows API Hooking – Cyber Security Architect | Red/Blue Teaming | Exploit/Malware Analysis](https://rioasmara.com/2022/12/15/windows-api-hooking/)
	- [Kyle Halladay - X64 Function Hooking by Example](https://kylehalladay.com/blog/2020/11/13/Hooking-By-Example.html)
	- [How can I hook Windows functions in C/C++? - Stack Overflow](https://stackoverflow.com/questions/873658/how-can-i-hook-windows-functions-in-c-c)
	- [Windows API Hooking and DLL Injection - DZone](https://dzone.com/articles/windows-api-hooking-and-dll-injection)
	- [Explore API Hooking & DLL Injection Techniques | Infosec](https://www.infosecinstitute.com/resources/reverse-engineering/api-hooking-and-dll-injection-on-windows/)
	- [Windows API Hooking Tutorial (Example with DLL Injection) | Apriorit](https://www.apriorit.com/dev-blog/160-apihooks)
	- [3 Effective DLL Injection Techniques for Setting API Hooks | Apriorit](https://www.apriorit.com/dev-blog/679-windows-dll-injection-for-api-hooks)
	- e
- Source
	- [mm-rezaei/HookWindowsAPI: A sample project demonstrating Windows API hooking](https://github.com/mm-rezaei/HookWindowsAPI)
	- [khalladay/hooking-by-example: A series of increasingly complex programs demonstrating function hooking on 64 bit Windows. Culminating in a program that hooks mspaint to make it always paint orange.](https://github.com/khalladay/hooking-by-example)
	- [EasyHook/EasyHook: EasyHook - The reinvention of Windows API Hooking](https://github.com/EasyHook/EasyHook)
		- [EasyHook](https://easyhook.github.io/)
	- [jayo78/basic-hooking: Examples of basic windows API hooking techniques](https://github.com/jayo78/basic-hooking)

### Windows API
- [7etsuo/windows-api-function-cheatsheets: A reference of Windows API function calls, including functions for file operations, process management, memory management, thread management, dynamic-link library (DLL) management, synchronization, interprocess communication, Unicode string manipulation, error handling, Winsock networking operations, and registry operations.](https://github.com/7etsuo/windows-api-function-cheatsheets)