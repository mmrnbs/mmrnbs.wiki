# Tips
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