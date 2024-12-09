# Tips
## ビルド時のwarningを抑制する

    #pragma GCC diagnostic ignored "<警告の種別>"
    /*
      抑制対象の処理
    */
    #pragma GCC diagnostic warning "<警告の種別>"

<警告の種別>の例: -Wformat-overflow

## スレッドIDを printf で出力する

    ostringstream id;
    id << this_thread::get_id();
    printf("%s", id.str().c_str());

## errno を使う

    #include <stdio.h>
    #include <errno.h>   /* エラー値が定義されている */
    #include <string.h>  /* strerror に必要 */
    
    errno = EINVAL;
    printf("%d, %s\n", errno, strerror(erno));

- errnoはライブラリ関数コール前に0で初期化し、呼び出して使い終わった後も0で初期化する。

## ナノ秒単位で時刻を取得する

    #include <iostream>
    #include <cstring>
    using namespace std;

    int main()
    {
      char date_format[26+1];
      timespec ts;
      struct tm tm_utc;

      // ナノ秒単位のUNIX時刻を timespec 構造体で取得
      if (timespec_get(&ts, TIME_UTC) == 0) {
        return -1;
      }

      // 秒単位のUNIX時刻を tm 構造体に変換
      gmtime_r(&ts.tv_sec, &tm_utc);

      // YYYY/MM/DD hh:mm:ss.nnnnnnnnn 形式の文字列に変換
      memset(date_format, 0x00, sizeof(date_format));
      sprintf(date_format, "%04u/%02u/%02u %02u:%02u:%02u.%09ld\n,
          tm_utc.tm_year + 1900, tm_usec.tm_mon + 1, tm_usec.tm_mday,
          tm_usec.tm_hour, tm_usec.tm_min, tm_usec.tm_sec,
          ts.tv_nsec
          );
    }

## 実行バイナリのパスを出力する

    #include<linux/limits.h>
    #include<unistd.h>

    char path[PATH_MAX + 1];
    char link[100];
    snprintf(link, 100, "/proc/%d/exe", getpid());
    readlink(link, path, PATH_MAX);
    printf("bin_path = %s\n", path);

## カバレッジ計測(gcov/lcov)
- ビルド時に `-coverage` オプションを付与する
- 最適化オプションは `-O0` とする
- ビルドすると `.gcno` ファイルが生成される
- 実行すると `.gcda` ファイルが生成される
- カバレッジを調べるには、`gcov xxxx.gcda` を実行する  
    →`.gcov` ファイル（テキスト形式）が生成されるので、詳細はそちらを確認する
- lcov実行コマンド
    ```
    lcov -c -d . -o lcov.info
    genhtml lcov.info -o ./html
    ```
