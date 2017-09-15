---
### 共享锁(LOCK_SH)
#### 什么时候加共享锁？
```
当在读取数据的时候同时进行着其他的写操作,这个时候需要对文件加共享锁,否则无论有没有对写操作加写锁都会写入成功,导致数据不一致
当文件获得共享锁时,其他的写操作会堵塞
```
### 独占锁(LOCK_EX)
#### 什么时候加独占锁？
```
当多个写操作同时进行时,如果不加锁,最终的数据可能是混乱的
当文件获得独占锁时,只有文件写操作完成之前,其他的读写操作都会堵塞
```

#### 文件锁的使用？
```
#写操作1
<?php 
$fp=fopen("data.txt","r+");
if(flock($fp,LOCK_EX)){
	$data=fgets($fp);
	fwrite($fp,"hello");
	sleep(10);
	flock($fp,LOCK_UN);
}else{
	echo "unable get lock";
}
fclose($fp);
?>

#写操作2
<?php 
$fp=fopen("data.txt","r+");
if(flock($fp,LOCK_EX)){
	$data=fgets($fp);
	fwrite($fp," hi");
	sleep(10);
	flock($fp,LOCK_UN);
}else{
	echo "unable get lock";
}
fclose($fp);
?>

#读操作
<?php 
$fp=fopen("data.txt","r+");
if(flock($fp,LOCK_SH)){
	echo $data=fgets($fp);
	sleep(10);
	flock($fp,LOCK_UN);
}else{
	echo "unable get lock";
}
fclose($fp);
?>

#读取到的数据为:
hello hi

```