# 파일입출력 예제
	#include <iostream>
	#include <fstream>
	using namespace std;

	#define BUF_SIZE 512

	int main() {
		char buf[BUF_SIZE];
		char in_name[100];
		char out_name[100];
		cout << "in_name:";
		cin >> in_name;
		cout << "out_name:";
		cin >> out_name;

		ifstream infile(in_name, ios::in | ios::_Nocreate | ios::binary);
		ofstream outfile(out_name, ios::out | ios::_Noreplace | ios::binary);
		if (!infile || !outfile) {
			cout << "FILE ERR!" << endl;
		}
		while (infile &&!infile.eof()) {
			infile.read(buf, BUF_SIZE);
			outfile.write(buf, BUF_SIZE);
			cout << "running...\n";
		}
		infile.close();
		outfile.close();
		cout << "Complite!";
		cin >> in_name;
		return 0;
	}