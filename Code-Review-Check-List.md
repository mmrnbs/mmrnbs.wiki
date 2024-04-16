- リソースの解放が適切に行われているか  
    `fclose()`, `free()`, `delete`
- バッファの初期化が行われているか  
    `memset(buf, 0x00, sizeof(buf))`
- float型、double型を `==` で比較していないか  
    a, b が一致するかの判定は以下のように行う。
    ```
    #include <float.h>
    #include <math.h>

    float a, b;

    /* ---- a, b を算出する処理 ----*/

    if (fabsf(a - b) < FLT_EPSILON) {
    }
    ```