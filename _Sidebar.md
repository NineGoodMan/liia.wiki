// qrplus.cpp : 定义 DLL 应用程序的入口点。
//

#include "stdafx.h"
#include "qrplus.h"
#include "stdio.h"

#include <atlstr.h>

#include <objbase.h>  
#include <stdio.h>  
#include <shlobj.h>
#include <iostream>

using namespace std;

#define GUID_LEN 64  

#ifdef _MANAGED
#pragma managed(push, off)
#endif

BOOL APIENTRY DllMain( HMODULE hModule,
                       DWORD  ul_reason_for_call,
                       LPVOID lpReserved
					 )
{
	switch (ul_reason_for_call)
	{
	case DLL_PROCESS_ATTACH:
	case DLL_THREAD_ATTACH:
	case DLL_THREAD_DETACH:
	case DLL_PROCESS_DETACH:
		break;
	}
    return TRUE;
}

#ifdef _MANAGED
#pragma managed(pop)
#endif

// 这是导出变量的一个示例
QRPLUS_API int nqrplus=0;

// 这是导出函数的一个示例。
QRPLUS_API int fnqrplus(void)
{
	return 42;
}

// 这是已导出类的构造函数。
// 有关类定义的信息，请参阅 qrplus.h
Cqrplus::Cqrplus()
{
	printf("rend in OK");
	return;
}

void Cqrplus::TestPrint(void)
{
	printf("test OK");
	return;
}


QRPLUS_API int MyGetGUID(void)  
{  
    char buffer[GUID_LEN] = { 0 };  
    GUID guid;  
  
    if ( CoCreateGuid(&guid) )  
    {  
        fprintf(stderr, "create guid error\n");  
        return -1;  
    }  
    _snprintf(buffer, sizeof(buffer),   
        "%08X-%04X-%04x-%02X%02X-%02X%02X%02X%02X%02X%02X",   
        guid.Data1, guid.Data2, guid.Data3,   
        guid.Data4[0], guid.Data4[1], guid.Data4[2],   
        guid.Data4[3], guid.Data4[4], guid.Data4[5],   
        guid.Data4[6], guid.Data4[7]);  
    printf("guid: %s\n", buffer);  
  
    return 0;  
}  

QRPLUS_API void GetDocumentPath( CString& path )
{
	SHGetSpecialFolderPath(NULL,(LPWSTR)(LPCWSTR)path,CSIDL_PERSONAL, FALSE);
	wcout<<path.GetString()<<"line1"<<endl;
	//return CString(path);
}

QRPLUS_API bool SaveKeyFolderPath( CString& path )
{
	return true;
}