# Tips
## スレッドIDを printf で出力する

    ostringstream id;
    id << this_thread::get_id();
    printf("%s", id.str().c_str());

