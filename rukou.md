// qrplus_test.cpp : 定义控制台应用程序的入口点。
//

#include "stdafx.h"
#include <iostream>
#include "qrplus.h"
#include <shlobj.h>

using namespace std;


int _tmain(int argc, _TCHAR* argv[])
{	
	Cqrplus qrp;
	int i = 0;
	cin>>i;
	i = MyGetGUID();
	printf("%d",i);
	cin>>i;
	CString str;
	GetDocumentPath(str);
	//LPCWSTR lpszSVDataFullPath = (LPWSTR)(LPCWSTR)str;
	wcout<<str.GetString()<<"line 2"<<endl;
	cin>>i;
	str += _T("Mytest1991212");
	str += _T("/");
	str += _T("new22");

	i = CreateDirectory( str, NULL );
	cout<<i;
	cin>>i;
	return 0;
}
