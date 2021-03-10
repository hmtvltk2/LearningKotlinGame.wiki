# Create a simple game with libGDX and Kotlin
### 1. Tạo folder `assets` bên trong `app` và chép vào đây tất cả file trong [link](https://github.com/hmtvltk2/LearningKotlinGame/tree/02_simple_game/app/assets)
### 2. Tạo package `screens` và tạo file `GameScreen.kt` như sau:
```kotlin
import com.hmtvltk2.learningkotlingame.MainGame
import ktx.app.KtxScreen

class GameScreen(val game: MainGame): KtxScreen {
}
```
### 3. Hiển thị screen vừa tạo:
```kt
class MainGame : KtxGame<KtxScreen>(){
    override fun create() {
        addScreen(GameScreen(this))
        setScreen<GameScreen>()
        super.create()
    }
}
```
### 4. Load asset
Sửa file `GameScreen.kt` như sau:
```kt
class GameScreen(val game: MainGame): KtxScreen {
    // load the images for the droplet and the bucket, 64x64 pixels each
    private val dropImage = Texture(Gdx.files.internal("images/drop.png"))
    private val bucketImage = Texture(Gdx.files.internal("images/bucket.png"))

    // load the drop sound effect and the rain background "music"
    private val dropSound = Gdx.audio.newSound(Gdx.files.internal("sounds/drop.wav"))
    private val rainMusic = Gdx.audio.newMusic(Gdx.files.internal("music/rain.mp3")).apply { isLooping= true }

    override fun show() {
        rainMusic.play()
    }
}
```
Run app và xem kết quả: Màn hình vẫn đen nhưng có tiếng mưa
### 5. Hiển thị hình ảnh và text
* Sửa file `MainGame.kt` như sau:
```kt
class MainGame : KtxGame<KtxScreen>(){
    // SpriteBatch dùng để hiển thị hình ảnh
    val batch by lazy { SpriteBatch() }

    // use LibGDX's default Arial font
    // BitmapFont để hiển thị text
    val font by lazy { BitmapFont() }

    override fun create() {
        ...
    }

    override fun dispose() {
        // Dọn dẹp tài nguyên trước khi đóng game
        batch.dispose()
        font.dispose()
        super.dispose()
    }
}
```
* Sửa file `GameScreen.kt` như sau:
```kt
class GameScreen(val game: MainGame): KtxScreen {
    ...

    override fun render(delta: Float) {
        game.batch.begin()
        game.font.draw(game.batch, "Hello World", 0f, 480f)
        game.batch.draw(bucketImage, 100f, 100f, 64f, 64f)
        game.batch.end()
    }

    override fun dispose() {
        // Dọn dẹp tài nguyên
        dropImage.dispose()
        bucketImage.dispose()
        dropSound.dispose()
        rainMusic.dispose()
    }
}
```
Run app và màn hình sẽ hiển thị dòng chữ `Hello World` (rất nhỏ), hình cái xô và hình giọt nước.
### 6. Vẽ những giọt nước và làm cho những giọt nước di chuyển từ trên xuống
* Sửa file `GameScreen.kt` như sau:
```kt
class GameScreen(val game: MainGame) : KtxScreen {
    ...
    // Sử dụng OrthographicCamera để tự động scale hình theo kích thước màn hình
    private val camera = OrthographicCamera().apply { setToOrtho(false, 800f, 480f) }
    // Lưu vị trí của cái xô
    private val bucket = Rectangle(800f / 2f - 64f / 2f, 20f, 64f, 64f)

    // Lưu mảng vị trí của những giọt nước
    private val raindrops = Array<Rectangle>()
    // Thời gian tạo giọt nước cuối cùng
    private var lastDropTime = 0L
    // Số lượng giọt nước hứng được
    private var dropGathered = 0

    ...

    override fun render(delta: Float) {
        // generally good practice to update the camera's matrices once per frame
        camera.update()

        // tell the SpriteBatch to render in the coordinate system specified by the camera.
        game.batch.projectionMatrix = camera.combined

        // begin a new batch and draw the bucket and all drops
        game.batch.begin()
        game.font.draw(game.batch, "Drops Collected: $dropGathered", 0f, 480f)
        game.batch.draw(bucketImage, bucket.x, bucket.y)
        for (raindrop in raindrops) {
            game.batch.draw(dropImage, raindrop.x, raindrop.y)
        }
        game.batch.end()

        // kiểm tra cứ mỗi 1s thì tạo một giọt nước
        if (TimeUtils.nanoTime() - lastDropTime > 1_000_000_000L) {
            spawnRaindrop()
        }

        // move the raindrops, remove any that are beneath the bottom edge of the
        //    screen or that hit the bucket.  In the latter case, play back a sound
        //    effect also
        val iter = raindrops.iterator()
        while (iter.hasNext()) {
            val raindrop = iter.next()
            raindrop.y -= 200 * delta

            if (raindrop.y + 64 < 0) {
                iter.remove()
            }
        }
    }

    /**
     * Hàm tạo giọt nước tại vị trí ngẫu nhiên phía trên cùng màn hình
     */
    private fun spawnRaindrop() {
        raindrops.add(Rectangle(MathUtils.random(0f, 800f - 64f), 480f, 64f, 64f))
        lastDropTime = TimeUtils.nanoTime()
    }

}
```
### 7. Kiểm tra va chạm giữa giọt nước và cái xô
* Sửa file `GameScreen.kt` như sau:
```kt
    override fun render(delta: Float) {
        ...

        // move the raindrops, remove any that are beneath the bottom edge of the
        //    screen or that hit the bucket.  In the latter case, play back a sound
        //    effect also
        val iter = raindrops.iterator()
        while (iter.hasNext()) {
            val raindrop = iter.next()
            raindrop.y -= 200 * delta

            if (raindrop.y + 64 < 0) {
                iter.remove()
            }

            // Kiểm tra nếu giọt nước chạm vào xô thì tăng số giọt nước hứng được
            // và phát âm thanh giọt nước rơi
            if (raindrop.overlaps(bucket)) {
                dropGathered++
                dropSound.play()
                iter.remove()
            }
        }
    }
```
### 8. Di chuyển cái xô để hứng nước
* Sửa file `GameScreen.kt` như sau:
```kt
    override fun render(delta: Float) {
        ...
        game.batch.end()

        // Di chuyển cái xô để hứng nước
        if (Gdx.input.isTouched) {
            touchPos.set(Gdx.input.x.toFloat(), Gdx.input.y.toFloat(), 0f)
            camera.unproject(touchPos)
            bucket.x = touchPos.x - 64 / 2
        }
```
Run app và xem kết quả 