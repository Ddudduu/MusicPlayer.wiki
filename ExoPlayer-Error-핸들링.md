### 현상: ExoPlayer Error 발생
- 상세 화면에서 Album Cover Image 셋팅하면서 setDataSource()을 호출한다.
```Kotlin
val retriever = MediaMetadataRetriever()
retriever.setDataSource(context, Uri.parse(musicUri)
...
```
setDataSource failed: status = 0xFFFFFFEA 라는 에러가 발생했다. > 해당 Uri이나 파일 경로에서 미디어를 읽을 수 없는 현상이다.
(특정 이미지 1개를 설정할 때만 해당 에러가 발생함)

- 해당 에러가 발생한 뒤, 음악 목록의 다른 아이템을 클릭해도 ExoPlayer 재생되지 않는 문제가 있었다.

<br/><br/>

### 해결과정
#### 1. `setDataSource()` try-catch 로 묶기
- 에러 발생 후에도 그 다음 동작은 수행되도록 try 구문 안에서 `setDataSource()`를 호출하고 finally 구문에서 `MediaMetadataRetriever`를 해제해주었다.
```Kotlin
val retriever = MediaMetadataRetriever()
try {
         retriever.setDataSource(context, Uri.parse(musicUri))
         retriever.embeddedPicture
     } catch (e: Exception) {
         Log.e("AlbumCoverImage", "Error loading album art for $musicUri", e)
         null
     } finally {
         retriever.release()
     }
```
<br/>

##### 2. ErrorType Enum 선언, Error 클래스 생성
- 발생한 에러를 구분하도록 Enum으로 관리했다. (추후 또 다른 문제로 에러가 발생할 수 있으니!)
```Kotlin
enum class PlayerErrorType {
    SOURCE_ERROR,
    DECODING_ERROR,
    UNKNOWN_ERROR,
    UNSUPPORTED_FORMAT
}

// 에러 타입과 메세지 저장할 클래스
data class PlayerError(
    val type: PlayerErrorType,
    val message: String? = null,
)
```
<br/>

#### 3. ExoPlayer 리스너 추가 : `onPlayerError()`
- ExoPlayer는 다양한 리스너를 제공하는데 (ex: `onIsPlayingChanged()` - 재생 상태 변경 감지, `onMediaItemTransition()` - 재생 중인 media 변경 감지 ...) 등등!<br/>
`onPlayerError()`를 활용하면 ExoPlayer 관련 Error가 발생했을 때 처리할 수 있다.

- Player의 Error를 저장하기 위한 `SharedFlow` 타입의 변수를 생성하고, 에러가 발생하면 해당하는 에러 타입을 담아 값을 내보낸다.
```Kotlin
override fun onPlayerError(error: PlaybackException) {
        // 발생한 에러 타입에 따라 위에서 선언한 클래스에 값을 지정한다.
        val errorType = when (error.errorCode) {
           PlaybackException.ERROR_CODE_IO_FILE_NOT_FOUND -> PlayerErrorType.SOURCE_ERROR
           PlaybackException.ERROR_CODE_DECODING_FAILED -> PlayerErrorType.DECODING_ERROR
           PlaybackException.ERROR_CODE_PARSING_CONTAINER_UNSUPPORTED -> PlayerErrorType.UNSUPPORTED_FORMAT
           else -> PlayerErrorType.UNKNOWN_ERROR
        }

        // sharedFlow 변수 내보내기
        CoroutineScope(Dispatchers.IO).launch {
            _playerError.emit(PlayerError(type = errorType, message = error.localizedMessage))
        }
            recreatePlayer()
        }
}
```
<br/>

#### 4. ExoPlayer 재생성
- Error가 한 번 발생한 ExoPlayer는 음악 재생도 안되고 먹통.. 이 된다. 그래서 초기화하고 이전 media 값을 셋팅하는 단계를 추가했다.
- ExoPlayer 객체를 해제하고, 다시 생성해주었다. 이전 MediaMetadata들을 저장해두었다가 다시 셋팅하고, 리스너도 다시 등록해주었다.
```Kotlin
private fun recreatePlayer() {
     exoPlayer.release()
     exoPlayer = exoPlayerProvider.createPlayer()
     _isMediaItemSet.value = false
     prevMusicList?.let { setMusicList(it) }
     exoPlayer.addListener(exoPlayerListener)
 }
```

##### 5. UI 처리
- 에러 발생 시, `playerError`가 내보낸 값을 ViewModel에서 수신하면 Error Dialog 띄우고 목록 화면으로 돌아가도록 설정했다.

```Kotlin
// ViewModel
init {
        viewModelScope.launch {
            // 방출한 값 collect
            playerRepository.playerError.collect { error ->
                if (error.type != null) {
                    _showErrorDialog.value = true
                }
            }
        }
    }
```

- Compose에서는 ViewModel의 다이얼로그 띄울지를 저장하는 StateFlow 값을 관찰하다가 값이 true라면, Dialog를 띄우고 확인 클릭 시 창을 닫고 이전 화면으로 되돌아간다.
```Kotlin
val showDialog by viewModel.showErrorDialog.collectAsState()
if (showDialog) {
     AlertDialog(
         onDismissRequest = { viewModel.dismissDialog() },
         confirmButton = {
             TextButton(onClick = {
                 navController.popBackStack()
                 viewModel.dismissDialog()
             }) { Text("확인") }
         },
         title = { Text("음악 재생 오류") },
         text = { Text("음원을 재생할 수 없습니다.") }
     )
 }
```