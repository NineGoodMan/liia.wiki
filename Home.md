// 下列 ifdef 块是创建使从 DLL 导出更简单的
// 宏的标准方法。此 DLL 中的所有文件都是用命令行上定义的 QRPLUS_EXPORTS
// 符号编译的。在使用此 DLL 的
// 任何其他项目上不应定义此符号。这样，源文件中包含此文件的任何其他项目都会将
// QRPLUS_API 函数视为是从 DLL 导入的，而此 DLL 则将用此宏定义的
// 符号视为是被导出的。

#include <atlstr.h>
#include <shlobj.h>

using namespace std;

#define MY_MAX_PATH 100

#define _UNICODE

#ifdef QRPLUS_EXPORTS
#define QRPLUS_API __declspec(dllexport)
#else
#define QRPLUS_API __declspec(dllimport)
#endif

// 此类是从 qrplus.dll 导出的
class QRPLUS_API Cqrplus {
public:
	Cqrplus(void);
	// TODO: 在此添加您的方法。
	void TestPrint(void);

};

extern QRPLUS_API int nqrplus;

QRPLUS_API int fnqrplus(void);

QRPLUS_API int MyGetGUID(void);

QRPLUS_API void GetDocumentPath( CString &path );

QRPLUS_API bool SaveKeyFolderPath( CString& path );