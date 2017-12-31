<p>BigNumライブラリはc言語のint型の上限を超えた数値を扱うための簡易的な演算ライブラリである。このライブラリをインポートすることで、構造体型BNが使えるようになり、それに付随する関数群も扱えるようになる。使用例を示しておく。</p>

	#include <stdio.h>
	#include <stdlib.h>
	#include <string.h>
	#include "BigNum.c"

	int main(){

		BN a = InitBN("1111111111");//構造体の初期設定
		BN b = InitBN("10");
		BN zero = InitBN(ZERO);
		BN one = InitBN(ONE);
		BN i, j;


		i = AddBN(a, b);//加算
		ShowBN(i);//表示

		i = SubBN(a, b);//減算
		ShowBN(i);

		i = MulBN(a, b);//積算
		ShowBN(i);

		i = DivBN(a, b);//除算
		ShowBN(i);

		i = ModBN(a, b);//剰余
		ShowBN(i);

		j = InitBN(ONE);

		while(SameBN(b, j)==0){//同じBigNumなら１を返す
			ShowBN(MulBN(a, j));
			j = AddBN(j, one); 
		}

		i = InitBN("1111111111");
		j = InitBN("-2222222222");

		ShowBN(MaxBN(i, j));//大きいBigNumを返す。
		ShowBN(MinBN(i, j));//小さいBigNumを返す。
		ShowBN(CngSignBN(i));//BigNumの異符号を返す。
		ShowBN(AbsBN(j));//BigNumの絶対値を返す。
	}