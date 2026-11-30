# 課題0301 int型のscanf
キーボードから入力されたint型のデータをprintfで表示するプログラムを書け．
わからなければ、生成AIに「答え」ではなく「ヒント」をもらうこと

#include <stdio.h>
int main()
{
    int a;

    scanf("%d", &a);
    printf("%d\n", a);

    return 0;
}

}