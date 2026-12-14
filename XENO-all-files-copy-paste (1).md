# XENO Media Player - সব ফাইল (কপি-পেস্ট)

এই ফাইলটা repo-তে থাকলে GitHub Actions বিল্ডের সময় নিজে থেকে সব ফাইল বানিয়ে নেয়। মোট 17 টা ফাইল।

repo-তে শুধু এই ফাইল আর `.github/workflows/build.yml` রাখলেই APK বিল্ড হবে।

## ফাইলের তালিকা

```
.gitignore
build.gradle.kts
gradle.properties
settings.gradle.kts
app/build.gradle.kts
app/src/main/AndroidManifest.xml
app/src/main/java/com/xeno/mediaplayer/FloatingPillNav.kt
app/src/main/java/com/xeno/mediaplayer/FoldersScreen.kt
app/src/main/java/com/xeno/mediaplayer/HomeScreen.kt
app/src/main/java/com/xeno/mediaplayer/MainActivity.kt
app/src/main/java/com/xeno/mediaplayer/MediaLibrary.kt
app/src/main/java/com/xeno/mediaplayer/MediaScanner.kt
app/src/main/java/com/xeno/mediaplayer/MusicPlaybackController.kt
app/src/main/java/com/xeno/mediaplayer/MusicPlayerScreen.kt
app/src/main/java/com/xeno/mediaplayer/PermissionScreen.kt
app/src/main/java/com/xeno/mediaplayer/TabScreens.kt
app/src/main/java/com/xeno/mediaplayer/VideoPlayerScreen.kt
```

## FILE: .gitignore

```
*.iml
.gradle/
/local.properties
/.idea/
.DS_Store
/build/
/app/build/
/captures/
.externalNativeBuild/
.cxx/
```

## FILE: build.gradle.kts

```kotlin
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "2.0.20" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.20" apply false
}
```

## FILE: gradle.properties

```properties
org.gradle.jvmargs=-Xmx3g -Dfile.encoding=UTF-8
kotlin.daemon.jvmargs=-Xmx2g
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
```

## FILE: settings.gradle.kts

```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "XenoMediaPlayer"
include(":app")
```

## FILE: app/build.gradle.kts

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
}

android {
    namespace = "com.xeno.mediaplayer"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.xeno.mediaplayer"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt")
            )
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = "17"
    }

    buildFeatures {
        compose = true
    }

    packaging {
        resources {
            excludes += "/META-INF/{AL2.0,LGPL2.1}"
        }
    }
}

dependencies {
    val composeBom = platform("androidx.compose:compose-bom:2024.09.00")
    implementation(composeBom)

    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.activity:activity-compose:1.9.2")

    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-graphics")
    implementation("androidx.compose.foundation:foundation")
    implementation("androidx.compose.animation:animation")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")

    implementation("androidx.media3:media3-exoplayer:1.4.1")
    implementation("androidx.media3:media3-ui:1.4.1")
}
```

## FILE: app/src/main/AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
    <uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
    <uses-permission
        android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />
    <!-- lets the deep scan open hidden and app folders (WhatsApp, Telegram, TikTok) -->
    <uses-permission android:name="android.permission.MANAGE_EXTERNAL_STORAGE" />

    <application
        android:allowBackup="true"
        android:label="XENO Media Player"
        android:supportsRtl="true"
        android:theme="@android:style/Theme.Material.NoActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize|screenLayout|smallestScreenSize|keyboardHidden|uiMode"
            android:supportsPictureInPicture="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>

</manifest>
```

## FILE: app/src/main/java/com/xeno/mediaplayer/FloatingPillNav.kt

```kotlin
package com.xeno.mediaplayer

import androidx.compose.animation.animateColorAsState
import androidx.compose.animation.core.Spring
import androidx.compose.animation.core.animateFloatAsState
import androidx.compose.animation.core.spring
import androidx.compose.animation.core.tween
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.BoxWithConstraints
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxHeight
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.offset
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.draw.shadow
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.CornerRadius
import androidx.compose.ui.geometry.Rect
import androidx.compose.ui.geometry.RoundRect
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.Path
import androidx.compose.ui.graphics.PathFillType
import androidx.compose.ui.graphics.SolidColor
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.StrokeJoin
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.drawscope.scale
import androidx.compose.ui.semantics.Role
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.IntOffset
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import kotlin.math.PI
import kotlin.math.cos
import kotlin.math.sin

/* ------------------------------------------------------------------ */
/*  Colors                                                             */
/* ------------------------------------------------------------------ */

object XenoColors {
    val Crimson = Color(0xFFC8102E)
    val CrimsonBright = Color(0xFFE5173A)
    val CrimsonDeep = Color(0xFFA30D25)
}

/* ------------------------------------------------------------------ */
/*  Model                                                              */
/* ------------------------------------------------------------------ */

enum class PillStyle { White, Crimson, Black }

enum class PillGlyph { Home, Videos, Music, Folders, Settings }

data class PillTab(
    val label: String,
    val glyph: PillGlyph,
    val hasBadge: Boolean = false,
)

val PillTabs: List<PillTab> = listOf(
    PillTab("Home", PillGlyph.Home),
    PillTab("Videos", PillGlyph.Videos),
    PillTab("Music", PillGlyph.Music),
    PillTab("Folders", PillGlyph.Folders),
    PillTab("Settings", PillGlyph.Settings),
)

val PillNavHeight: Dp = 80.dp

private val BlackBarHeight = 74.dp
private val BlackLipOffset = 6.dp
private val LogoStart = 10.dp
private val LogoGap = 8.dp
private val EndPadding = 8.dp

/* ------------------------------------------------------------------ */
/*  Palette per style                                                  */
/* ------------------------------------------------------------------ */

private class PillPalette(
    val bar: Brush,
    val barBorder: Color,
    val barShadow: Color,
    val logoBg: Brush,
    val logoBorder: Brush,
    val logoGlyph: Color,
    val logoShadow: Color,
    val logoWidth: Dp,
    val logoHeight: Dp,
    val activeIcon: Color,
    val activeLabel: Color,
    val inactive: Color,
    val dot: Color?,
    val highlight: Color?,
    val badgeDot: Color,
    val fillActive: Boolean,
)

private fun paletteFor(style: PillStyle): PillPalette = when (style) {
    PillStyle.White -> PillPalette(
        bar = Brush.verticalGradient(listOf(Color(0xFFFFFFFF), Color(0xFFF1F1F2))),
        barBorder = Color(0x12000000),
        barShadow = Color(0xFF7A1B2C),
        logoBg = Brush.verticalGradient(listOf(Color(0xFFD9173A), Color(0xFFB30E28))),
        logoBorder = SolidColor(Color.Transparent),
        logoGlyph = Color.White,
        logoShadow = Color(0xFF7A0618),
        logoWidth = 74.dp,
        logoHeight = 54.dp,
        activeIcon = Color(0xFF161616),
        activeLabel = Color(0xFF161616),
        inactive = Color(0xFF5A5A5E),
        dot = null,
        highlight = null,
        badgeDot = XenoColors.Crimson,
        fillActive = false,
    )

    PillStyle.Crimson -> PillPalette(
        bar = Brush.verticalGradient(listOf(Color(0xFFD21334), Color(0xFFB80F2A))),
        barBorder = Color(0x1FFFFFFF),
        barShadow = Color(0xFF7A0618),
        logoBg = SolidColor(Color.White),
        logoBorder = SolidColor(Color.Transparent),
        logoGlyph = XenoColors.Crimson,
        logoShadow = Color(0xFF5A0412),
        logoWidth = 56.dp,
        logoHeight = 56.dp,
        activeIcon = Color.White,
        activeLabel = Color.White,
        inactive = Color(0xCCFFFFFF),
        dot = Color.White,
        highlight = Color(0x26FFFFFF),
        badgeDot = Color.White,
        fillActive = true,
    )

    PillStyle.Black -> PillPalette(
        bar = Brush.verticalGradient(listOf(Color(0xFF2C2C2E), Color(0xFF1B1B1C))),
        barBorder = Color(0x14FFFFFF),
        barShadow = Color.Black,
        logoBg = Brush.linearGradient(listOf(Color(0xFF1D1D1E), Color(0xFF363638))),
        logoBorder = Brush.linearGradient(listOf(Color(0x40000000), Color(0x1FFFFFFF))),
        logoGlyph = Color(0xFFB5122B),
        logoShadow = Color.Black,
        logoWidth = 54.dp,
        logoHeight = 54.dp,
        activeIcon = XenoColors.CrimsonBright,
        activeLabel = Color.White,
        inactive = Color(0xFF9B9B9F),
        dot = XenoColors.CrimsonBright,
        highlight = null,
        badgeDot = XenoColors.CrimsonBright,
        fillActive = true,
    )
}

/* ------------------------------------------------------------------ */
/*  Floating pill navigation bar                                       */
/* ------------------------------------------------------------------ */

@Composable
fun FloatingPillNav(
    selectedIndex: Int,
    onSelected: (Int) -> Unit,
    style: PillStyle,
    modifier: Modifier = Modifier,
    onLogoClick: (() -> Unit)? = null,
    tabs: List<PillTab> = PillTabs,
) {
    val palette = remember(style) { paletteFor(style) }
    val isBlack = style == PillStyle.Black

    val position by animateFloatAsState(
        targetValue = selectedIndex.toFloat(),
        animationSpec = spring(dampingRatio = 0.72f, stiffness = Spring.StiffnessMediumLow),
        label = "pillPosition",
    )

    BoxWithConstraints(
        modifier = modifier
            .fillMaxWidth()
            .height(PillNavHeight),
    ) {
        val barHeight = if (isBlack) BlackBarHeight else PillNavHeight
        val logoSlot = LogoStart + palette.logoWidth + LogoGap
        val tabWidth = (maxWidth - logoSlot - EndPadding) / tabs.size

        /* Matte Black: thick dark lip under the bar (gives the 3D thickness) */
        if (isBlack) {
            Box(
                modifier = Modifier
                    .align(Alignment.TopStart)
                    .offset(y = BlackLipOffset)
                    .fillMaxWidth()
                    .height(barHeight)
                    .shadow(
                        elevation = 20.dp,
                        shape = CircleShape,
                        ambientColor = Color.Black,
                        spotColor = Color.Black,
                    )
                    .clip(CircleShape)
                    .background(Color(0xFF0B0B0C)),
            )
        }

        Box(
            modifier = Modifier
                .align(Alignment.TopStart)
                .fillMaxWidth()
                .height(barHeight)
                .then(
                    if (isBlack) Modifier else Modifier.shadow(
                        elevation = 22.dp,
                        shape = CircleShape,
                        ambientColor = palette.barShadow,
                        spotColor = palette.barShadow,
                    )
                )
                .clip(CircleShape)
                .background(palette.bar)
                .border(1.dp, palette.barBorder, CircleShape),
        ) {

            /* Matte Black: glowing crimson line that follows the active tab */
            if (isBlack) {
                Canvas(modifier = Modifier.fillMaxSize()) {
                    val w = size.width
                    val h = size.height
                    val cx = (logoSlot + tabWidth * (position + 0.5f)).toPx()

                    val low = h - 9.dp.toPx()
                    val high = 7.dp.toPx()
                    val half = tabWidth.toPx() / 2f - 2.dp.toPx()
                    val ramp = 26.dp.toPx()

                    val leftFoot = cx - half - ramp
                    val leftTop = cx - half + 6.dp.toPx()
                    val rightTop = cx + half - 6.dp.toPx()
                    val rightRamp = minOf(ramp, w - 12.dp.toPx() - (cx + half))
                        .coerceAtLeast(8.dp.toPx())
                    val rightFoot = cx + half + rightRamp
                    val startX = 20.dp.toPx()
                    val endX = maxOf(rightFoot, w - 34.dp.toPx())

                    val glow = XenoColors.CrimsonBright

                    drawCircle(
                        brush = Brush.radialGradient(
                            colors = listOf(
                                glow.copy(alpha = 0.22f),
                                glow.copy(alpha = 0f),
                            ),
                            center = Offset(cx, h * 0.55f),
                            radius = 46.dp.toPx(),
                        ),
                        radius = 46.dp.toPx(),
                        center = Offset(cx, h * 0.55f),
                    )

                    val path = Path().apply {
                        moveTo(startX, low)
                        lineTo(leftFoot, low)
                        cubicTo(
                            leftFoot + ramp * 0.55f, low,
                            leftTop - ramp * 0.55f, high,
                            leftTop, high,
                        )
                        lineTo(rightTop, high)
                        cubicTo(
                            rightTop + rightRamp * 0.55f, high,
                            rightFoot - rightRamp * 0.55f, low,
                            rightFoot, low,
                        )
                        lineTo(endX, low)
                    }

                    fun fade(alpha: Float) = Brush.horizontalGradient(
                        colorStops = arrayOf(
                            0f to glow.copy(alpha = 0f),
                            0.2f to glow.copy(alpha = alpha),
                            1f to glow.copy(alpha = alpha * 0.4f),
                        ),
                        startX = 0f,
                        endX = w,
                    )

                    drawPath(
                        path = path,
                        brush = fade(0.14f),
                        style = Stroke(width = 10.dp.toPx(), cap = StrokeCap.Round, join = StrokeJoin.Round),
                    )
                    drawPath(
                        path = path,
                        brush = fade(0.30f),
                        style = Stroke(width = 5.dp.toPx(), cap = StrokeCap.Round, join = StrokeJoin.Round),
                    )
                    drawPath(
                        path = path,
                        brush = fade(1f),
                        style = Stroke(width = 2.2f.dp.toPx(), cap = StrokeCap.Round, join = StrokeJoin.Round),
                    )
                }
            }

            /* Crimson: sliding rounded tile behind the active tab */
            if (palette.highlight != null) {
                Box(
                    modifier = Modifier
                        .offset {
                            IntOffset(
                                x = (logoSlot + tabWidth * position).roundToPx() + 2.dp.roundToPx(),
                                y = 7.dp.roundToPx(),
                            )
                        }
                        .width(tabWidth - 4.dp)
                        .height(barHeight - 14.dp)
                        .clip(RoundedCornerShape(22.dp))
                        .background(palette.highlight),
                )
            }

            /* Logo badge with the X mark */
            val logoInteraction = remember { MutableInteractionSource() }
            Box(
                modifier = Modifier
                    .align(Alignment.CenterStart)
                    .padding(start = LogoStart)
                    .size(width = palette.logoWidth, height = palette.logoHeight)
                    .shadow(
                        elevation = 8.dp,
                        shape = CircleShape,
                        ambientColor = palette.logoShadow,
                        spotColor = palette.logoShadow,
                    )
                    .clip(CircleShape)
                    .background(palette.logoBg)
                    .border(1.dp, palette.logoBorder, CircleShape)
                    .then(
                        if (onLogoClick != null) {
                            Modifier.clickable(
                                interactionSource = logoInteraction,
                                indication = null,
                                onClick = onLogoClick,
                            )
                        } else {
                            Modifier
                        }
                    ),
                contentAlignment = Alignment.Center,
            ) {
                XenoLogoMark(
                    color = palette.logoGlyph,
                    modifier = Modifier.size(24.dp),
                )
            }

            /* Tabs */
            Row(
                modifier = Modifier
                    .align(Alignment.CenterStart)
                    .padding(start = logoSlot)
                    .fillMaxHeight()
                    .width(tabWidth * tabs.size),
            ) {
                tabs.forEachIndexed { index, tab ->
                    PillTabItem(
                        tab = tab,
                        selected = index == selectedIndex,
                        palette = palette,
                        onClick = { onSelected(index) },
                        modifier = Modifier
                            .width(tabWidth)
                            .fillMaxHeight(),
                    )
                }
            }
        }
    }
}

/* ------------------------------------------------------------------ */
/*  Single tab                                                         */
/* ------------------------------------------------------------------ */

@Composable
private fun PillTabItem(
    tab: PillTab,
    selected: Boolean,
    palette: PillPalette,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
) {
    val interaction = remember { MutableInteractionSource() }

    val glyphColor by animateColorAsState(
        targetValue = if (selected) palette.activeIcon else palette.inactive,
        animationSpec = tween(220),
        label = "tabGlyph",
    )
    val labelColor by animateColorAsState(
        targetValue = if (selected) palette.activeLabel else palette.inactive,
        animationSpec = tween(220),
        label = "tabLabel",
    )
    val dotBase = palette.dot ?: Color.White
    val dotColor by animateColorAsState(
        targetValue = if (selected && palette.dot != null) dotBase else dotBase.copy(alpha = 0f),
        animationSpec = tween(220),
        label = "tabDot",
    )

    Column(
        modifier = modifier.clickable(
            interactionSource = interaction,
            indication = null,
            role = Role.Tab,
            onClick = onClick,
        ),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {
        PillGlyphIcon(
            glyph = tab.glyph,
            color = glyphColor,
            filled = selected && palette.fillActive,
            badgeColor = if (tab.hasBadge) palette.badgeDot else null,
            modifier = Modifier.size(26.dp),
        )
        Spacer(Modifier.height(3.dp))
        Text(
            text = tab.label,
            color = labelColor,
            fontSize = 11.sp,
            lineHeight = 13.sp,
            fontWeight = if (selected) FontWeight.SemiBold else FontWeight.Normal,
            maxLines = 1,
            softWrap = false,
        )
        Spacer(Modifier.height(4.dp))
        Box(
            modifier = Modifier
                .size(4.dp)
                .clip(CircleShape)
                .background(dotColor),
        )
    }
}

/* ------------------------------------------------------------------ */
/*  Thin outline icons (drawn, no icon library needed)                 */
/* ------------------------------------------------------------------ */

private fun glyphPath(glyph: PillGlyph): Path? = when (glyph) {
    PillGlyph.Home -> Path().apply {
        moveTo(5f, 20.5f)
        lineTo(5f, 10.4f)
        lineTo(12f, 4f)
        lineTo(19f, 10.4f)
        lineTo(19f, 20.5f)
        lineTo(14.6f, 20.5f)
        lineTo(14.6f, 14.8f)
        lineTo(9.4f, 14.8f)
        lineTo(9.4f, 20.5f)
        close()
    }

    PillGlyph.Videos -> Path().apply {
        fillType = PathFillType.EvenOdd
        addRoundRect(
            RoundRect(
                left = 3.2f,
                top = 5.2f,
                right = 20.8f,
                bottom = 18.8f,
                cornerRadius = CornerRadius(3.6f, 3.6f),
            )
        )
        moveTo(10f, 9.2f)
        lineTo(15.4f, 12f)
        lineTo(10f, 14.8f)
        close()
    }

    PillGlyph.Folders -> Path().apply {
        moveTo(3.5f, 18f)
        lineTo(3.5f, 6.8f)
        quadTo(3.5f, 5.5f, 4.8f, 5.5f)
        lineTo(9.4f, 5.5f)
        lineTo(11.6f, 7.9f)
        lineTo(19.2f, 7.9f)
        quadTo(20.5f, 7.9f, 20.5f, 9.2f)
        lineTo(20.5f, 18f)
        quadTo(20.5f, 19.3f, 19.2f, 19.3f)
        lineTo(4.8f, 19.3f)
        quadTo(3.5f, 19.3f, 3.5f, 18f)
        close()
    }

    PillGlyph.Settings -> Path().apply {
        fillType = PathFillType.EvenOdd
        val cx = 12f
        val cy = 12f
        for (i in 0 until 8) {
            val base = i * 45.0
            val points = listOf(
                (base - 17.0) to 6.9f,
                (base - 10.0) to 8.9f,
                (base + 10.0) to 8.9f,
                (base + 17.0) to 6.9f,
            )
            points.forEachIndexed { j, (deg, r) ->
                val rad = deg * PI / 180.0
                val x = cx + r * cos(rad).toFloat()
                val y = cy + r * sin(rad).toFloat()
                if (i == 0 && j == 0) moveTo(x, y) else lineTo(x, y)
            }
        }
        close()
        addOval(Rect(left = 9f, top = 9f, right = 15f, bottom = 15f))
    }

    PillGlyph.Music -> null
}

@Composable
private fun PillGlyphIcon(
    glyph: PillGlyph,
    color: Color,
    filled: Boolean,
    badgeColor: Color?,
    modifier: Modifier = Modifier,
) {
    val path = remember(glyph) { glyphPath(glyph) }

    Canvas(modifier = modifier) {
        val k = size.minDimension / 24f
        scale(k, k, pivot = Offset.Zero) {
            val thin = Stroke(width = 1.5f, cap = StrokeCap.Round, join = StrokeJoin.Round)
            val lineWidth = if (filled) 2.2f else 1.5f

            when (glyph) {
                PillGlyph.Home,
                PillGlyph.Videos,
                PillGlyph.Folders,
                PillGlyph.Settings -> path?.let {
                    if (filled) drawPath(it, color)
                    drawPath(it, color, style = thin)
                }

                PillGlyph.Music -> {
                    val head = Offset(8f, 17.4f)
                    if (filled) drawCircle(color = color, radius = 2.7f, center = head)
                    drawCircle(color = color, radius = 2.7f, center = head, style = thin)
                    drawLine(
                        color = color,
                        start = Offset(10.7f, 17.4f),
                        end = Offset(10.7f, 5f),
                        strokeWidth = lineWidth,
                        cap = StrokeCap.Round,
                    )
                    val flag = Path().apply {
                        moveTo(10.7f, 5f)
                        cubicTo(13.4f, 5.8f, 16.4f, 6.6f, 17.8f, 10f)
                    }
                    drawPath(
                        path = flag,
                        color = color,
                        style = Stroke(width = lineWidth, cap = StrokeCap.Round, join = StrokeJoin.Round),
                    )
                }
            }

            if (badgeColor != null) {
                drawCircle(color = badgeColor, radius = 2.3f, center = Offset(19.3f, 4.5f))
            }
        }
    }
}

/* ------------------------------------------------------------------ */
/*  X logo mark (replaces the reference's "P")                         */
/* ------------------------------------------------------------------ */

@Composable
fun XenoLogoMark(color: Color, modifier: Modifier = Modifier) {
    Canvas(modifier = modifier) {
        val s = size.minDimension
        val strokeWidth = s * 0.19f
        val pad = strokeWidth / 2f + s * 0.03f
        drawLine(
            color = color,
            start = Offset(pad, pad),
            end = Offset(s - pad, s - pad),
            strokeWidth = strokeWidth,
            cap = StrokeCap.Round,
        )
        drawLine(
            color = color,
            start = Offset(s - pad, pad),
            end = Offset(pad, s - pad),
            strokeWidth = strokeWidth,
            cap = StrokeCap.Round,
        )
    }
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/FoldersScreen.kt

```kotlin
package com.xeno.mediaplayer

import androidx.compose.animation.core.LinearEasing
import androidx.compose.animation.core.RepeatMode
import androidx.compose.animation.core.infiniteRepeatable
import androidx.compose.animation.core.rememberInfiniteTransition
import androidx.compose.animation.core.tween
import androidx.compose.animation.core.animateFloat
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.WindowInsets
import androidx.compose.foundation.layout.asPaddingValues
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.navigationBars
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.statusBars
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.BasicTextField
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.Folder
import androidx.compose.material.icons.rounded.MoreVert
import androidx.compose.material.icons.rounded.Search
import androidx.compose.material3.Icon
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.State
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.draw.drawBehind
import androidx.compose.ui.draw.shadow
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.SolidColor
import androidx.compose.ui.graphics.drawscope.rotate
import androidx.compose.ui.semantics.Role
import androidx.compose.ui.semantics.contentDescription
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import kotlin.math.hypot

/* ------------------------------------------------------------------ */
/*  Model                                                              */
/* ------------------------------------------------------------------ */

data class FolderUiItem(
    val name: String,
    val itemCount: Int,
)

/* ------------------------------------------------------------------ */
/*  Colors                                                             */
/* ------------------------------------------------------------------ */

private val FoldersBackground = Color(0xFF141416)
private val FoldersSearchBar = Color(0xFF161618)
private val FoldersCard = Color(0xFF1B1B1E)
private val FoldersCrimson = Color(0xFFC8102E)
private val FoldersNeonHead = Color(0xFFFF2D4F)
private val FoldersWhite = Color(0xFFF5F5F7)
private val FoldersGrey = Color(0xFF8E8E93)
private val FoldersHint = Color(0xFF6B6B70)
private val FoldersOutline = Color(0xFF232326)

private val NeonBorderWidth = 2.dp
private val CardRadius = 16.dp

/* ------------------------------------------------------------------ */
/*  Screen                                                             */
/* ------------------------------------------------------------------ */

@Composable
fun FoldersScreen(
    folders: List<FolderUiItem>,
    modifier: Modifier = Modifier,
    onFolderClick: (FolderUiItem) -> Unit = {},
    onMoreClick: (FolderUiItem) -> Unit = {},
) {
    val topInset = WindowInsets.statusBars.asPaddingValues().calculateTopPadding()
    val bottomInset = WindowInsets.navigationBars.asPaddingValues().calculateBottomPadding()

    // one shared clock for every card: the neon border never stops turning
    val transition = rememberInfiniteTransition(label = "folderNeon")
    val neonAngle = transition.animateFloat(
        initialValue = 0f,
        targetValue = 360f,
        animationSpec = infiniteRepeatable(
            animation = tween(durationMillis = 3200, easing = LinearEasing),
            repeatMode = RepeatMode.Restart,
        ),
        label = "folderNeonAngle",
    )

    Column(
        modifier = modifier
            .fillMaxSize()
            .background(FoldersBackground)
            .padding(top = topInset),
    ) {
        Text(
            text = "Folders",
            color = FoldersWhite,
            fontSize = 28.sp,
            fontWeight = FontWeight.ExtraBold,
            modifier = Modifier.padding(start = 16.dp, end = 16.dp, top = 18.dp),
        )

        Spacer(Modifier.height(16.dp))

        if (folders.isEmpty()) {
            Box(
                modifier = Modifier
                    .weight(1f)
                    .fillMaxWidth(),
                contentAlignment = Alignment.Center,
            ) {
                Text(
                    text = "No folders found",
                    color = FoldersGrey,
                    fontSize = 14.sp,
                    textAlign = TextAlign.Center,
                )
            }
        } else {
            LazyColumn(
                modifier = Modifier
                    .weight(1f)
                    .fillMaxWidth(),
                contentPadding = PaddingValues(
                    start = 16.dp,
                    end = 16.dp,
                    top = 4.dp,
                    // keeps the last card clear of the floating pill bar
                    bottom = PillNavHeight + bottomInset + 48.dp,
                ),
                verticalArrangement = Arrangement.spacedBy(10.dp),
            ) {
                itemsIndexed(folders) { index, folder ->
                    NeonFolderCard(
                        folder = folder,
                        angle = neonAngle,
                        phaseOffset = index * 37f,
                        onClick = { onFolderClick(folder) },
                        onMoreClick = { onMoreClick(folder) },
                    )
                }
            }
        }
    }
}

/* ------------------------------------------------------------------ */
/*  Folder card with rotating neon border                              */
/* ------------------------------------------------------------------ */

@Composable
private fun NeonFolderCard(
    folder: FolderUiItem,
    angle: State<Float>,
    phaseOffset: Float,
    onClick: () -> Unit,
    onMoreClick: () -> Unit,
) {
    val outerShape = RoundedCornerShape(CardRadius)
    val innerShape = RoundedCornerShape(CardRadius - NeonBorderWidth)
    val cardInteraction = remember { MutableInteractionSource() }
    val moreInteraction = remember { MutableInteractionSource() }

    Box(
        modifier = Modifier
            .fillMaxWidth()
            .shadow(
                elevation = 8.dp,
                shape = outerShape,
                ambientColor = FoldersCrimson,
                spotColor = FoldersCrimson,
            )
            .clip(outerShape)
            // rotating sweep gradient: a circle looks the same turned, so only the colors move
            .drawBehind {
                val center = Offset(size.width / 2f, size.height / 2f)
                val radius = hypot(size.width, size.height) / 2f
                rotate(degrees = angle.value + phaseOffset, pivot = center) {
                    drawCircle(
                        brush = Brush.sweepGradient(
                            colorStops = arrayOf(
                                0f to FoldersCrimson.copy(alpha = 0.25f),
                                0.55f to FoldersCrimson.copy(alpha = 0.25f),
                                0.80f to FoldersCrimson.copy(alpha = 0.80f),
                                0.96f to FoldersNeonHead,
                                1f to FoldersNeonHead,
                            ),
                            center = center,
                        ),
                        radius = radius,
                        center = center,
                    )
                }
            }
            .padding(NeonBorderWidth)
            .clip(innerShape)
            .background(FoldersCard)
            .clickable(
                interactionSource = cardInteraction,
                indication = null,
                role = Role.Button,
                onClick = onClick,
            ),
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(start = 14.dp, end = 6.dp, top = 12.dp, bottom = 12.dp),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Icon(
                imageVector = Icons.Rounded.Folder,
                contentDescription = null,
                tint = FoldersCrimson,
                modifier = Modifier.size(32.dp),
            )

            Spacer(Modifier.width(14.dp))

            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = folder.name,
                    color = FoldersWhite,
                    fontSize = 15.sp,
                    lineHeight = 19.sp,
                    fontWeight = FontWeight.Bold,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis,
                )
                Spacer(Modifier.height(2.dp))
                Text(
                    text = if (folder.itemCount == 1) "1 item" else "${folder.itemCount} items",
                    color = FoldersGrey,
                    fontSize = 12.sp,
                    lineHeight = 15.sp,
                    fontWeight = FontWeight.SemiBold,
                    maxLines = 1,
                )
            }

            Box(
                modifier = Modifier
                    .size(44.dp)
                    .clip(CircleShape)
                    .semantics { contentDescription = "More options for ${folder.name}" }
                    .clickable(
                        interactionSource = moreInteraction,
                        indication = null,
                        role = Role.Button,
                        onClick = onMoreClick,
                    ),
                contentAlignment = Alignment.Center,
            ) {
                Icon(
                    imageVector = Icons.Rounded.MoreVert,
                    contentDescription = null,
                    tint = FoldersWhite,
                    modifier = Modifier.size(24.dp),
                )
            }
        }
    }
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/HomeScreen.kt

```kotlin
package com.xeno.mediaplayer

import androidx.compose.foundation.Canvas
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.WindowInsets
import androidx.compose.foundation.layout.aspectRatio
import androidx.compose.foundation.layout.asPaddingValues
import androidx.compose.foundation.layout.fillMaxHeight
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.navigationBars
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.statusBars
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.ImageBitmap
import androidx.compose.ui.graphics.Path
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.StrokeJoin
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.drawscope.scale
import androidx.compose.ui.graphics.drawscope.translate
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

/* ------------------------------------------------------------------ */
/*  Model                                                              */
/* ------------------------------------------------------------------ */

enum class HomeSection { ContinueWatching, RecentVideos, RecentMusic }

/**
 * One card on the home screen.
 * [thumbnail] is optional: when it is null the card shows its gradient with a
 * play / music glyph, when it is set (for example from MediaStore) the picture
 * fills the card.
 * [progress] is 0f..1f and is only used by the "Continue Watching" cards.
 */
data class MediaCardItem(
    val title: String,
    val subtitle: String,
    val gradient: List<Color>,
    val progress: Float? = null,
    val thumbnail: ImageBitmap? = null,
)

private enum class MediaKind { Video, Music }

private object HomeColors {
    val Background = Color(0xFF000000)
    val PrimaryText = Color(0xFFFFFFFF)
    val SecondaryText = Color(0xFF8E8E93)
}

private val CardRadius = 14.dp
private val ScreenPadding = 16.dp
private val CardGap = 12.dp

/* ------------------------------------------------------------------ */
/*  Default content (shown until real library data is passed in)       */
/* ------------------------------------------------------------------ */

val DemoContinueWatching: List<MediaCardItem> = listOf(
    MediaCardItem(
        title = "Weekend Trip 2026",
        subtitle = "Resume at 24:10",
        gradient = listOf(Color(0xFF1E3A5F), Color(0xFF4A90B8)),
        progress = 0.62f,
    ),
    MediaCardItem(
        title = "Cooking Tutorial",
        subtitle = "Resume at 08:45",
        gradient = listOf(Color(0xFF5B2333), Color(0xFFD97B4F)),
        progress = 0.28f,
    ),
    MediaCardItem(
        title = "Football Highlights",
        subtitle = "Resume at 31:02",
        gradient = listOf(Color(0xFF1F3D2B), Color(0xFF6BAA75)),
        progress = 0.84f,
    ),
)

val DemoRecentVideos: List<MediaCardItem> = listOf(
    MediaCardItem("Family Gathering", "Added today", listOf(Color(0xFF3B1F6E), Color(0xFF8E5BD6))),
    MediaCardItem("Street Food Tour", "Added today", listOf(Color(0xFF6E2A1F), Color(0xFFE08A4B))),
    MediaCardItem("Rainy Day Timelapse", "Yesterday", listOf(Color(0xFF1B3A4B), Color(0xFF5FA8C4))),
    MediaCardItem("Birthday Party", "2 days ago", listOf(Color(0xFF5E1F4A), Color(0xFFD96BA6))),
    MediaCardItem("City Night Walk", "Last week", listOf(Color(0xFF1F2A5E), Color(0xFF5B74D9))),
)

val DemoRecentMusic: List<MediaCardItem> = listOf(
    MediaCardItem("Evening Breeze", "Studio Session", listOf(Color(0xFF7A1B2C), Color(0xFFE5173A))),
    MediaCardItem("Midnight Drive", "Late Night Radio", listOf(Color(0xFF1F2A5E), Color(0xFF7B5BD9))),
    MediaCardItem("Golden Hour", "Acoustic Corner", listOf(Color(0xFF6E4A1F), Color(0xFFE0B04B))),
    MediaCardItem("Slow River", "Ambient Works", listOf(Color(0xFF1F5E4A), Color(0xFF4BD9A6))),
    MediaCardItem("Monsoon Tune", "Live Recording", listOf(Color(0xFF2A2A2E), Color(0xFF7A7A85))),
)

/* ------------------------------------------------------------------ */
/*  Home screen                                                        */
/* ------------------------------------------------------------------ */

@Composable
fun HomeScreen(
    modifier: Modifier = Modifier,
    continueWatching: List<MediaCardItem> = DemoContinueWatching,
    recentVideos: List<MediaCardItem> = DemoRecentVideos,
    recentMusic: List<MediaCardItem> = DemoRecentMusic,
    onMoreClick: (HomeSection) -> Unit = {},
    onItemClick: (HomeSection, MediaCardItem) -> Unit = { _, _ -> },
) {
    val topInset = WindowInsets.statusBars.asPaddingValues().calculateTopPadding()
    val bottomInset = WindowInsets.navigationBars.asPaddingValues().calculateBottomPadding()
    val dateText = remember {
        SimpleDateFormat("EEEE, MMMM d, yyyy", Locale.ENGLISH).format(Date())
    }

    LazyColumn(
        modifier = modifier
            .fillMaxSize()
            .background(HomeColors.Background),
        contentPadding = PaddingValues(
            top = topInset + 18.dp,
            // keeps the last row clear of the floating pill bar
            bottom = PillNavHeight + bottomInset + 48.dp,
        ),
    ) {
        item {
            HomeHeader(dateText = dateText)
        }

        if (continueWatching.isNotEmpty()) {
            item {
                MediaSection(
                    title = "Continue Watching",
                    onMoreClick = { onMoreClick(HomeSection.ContinueWatching) },
                ) {
                    LazyRow(
                        contentPadding = PaddingValues(horizontal = ScreenPadding),
                        horizontalArrangement = Arrangement.spacedBy(CardGap),
                    ) {
                        items(continueWatching) { entry ->
                            MediaCard(
                                item = entry,
                                kind = MediaKind.Video,
                                width = 176.dp,
                                aspectRatio = 16f / 10f,
                                onClick = { onItemClick(HomeSection.ContinueWatching, entry) },
                            )
                        }
                    }
                }
            }
        }

        if (recentVideos.isNotEmpty()) {
            item {
                MediaSection(
                    title = "Recent Videos",
                    onMoreClick = { onMoreClick(HomeSection.RecentVideos) },
                ) {
                    LazyRow(
                        contentPadding = PaddingValues(horizontal = ScreenPadding),
                        horizontalArrangement = Arrangement.spacedBy(CardGap),
                    ) {
                        items(recentVideos) { entry ->
                            MediaCard(
                                item = entry,
                                kind = MediaKind.Video,
                                width = 116.dp,
                                aspectRatio = 2f / 3f,
                                onClick = { onItemClick(HomeSection.RecentVideos, entry) },
                            )
                        }
                    }
                }
            }
        }

        if (recentMusic.isNotEmpty()) {
            item {
                MediaSection(
                    title = "Recent Music",
                    onMoreClick = { onMoreClick(HomeSection.RecentMusic) },
                ) {
                    LazyRow(
                        contentPadding = PaddingValues(horizontal = ScreenPadding),
                        horizontalArrangement = Arrangement.spacedBy(CardGap),
                    ) {
                        items(recentMusic) { entry ->
                            MediaCard(
                                item = entry,
                                kind = MediaKind.Music,
                                width = 116.dp,
                                aspectRatio = 1f,
                                onClick = { onItemClick(HomeSection.RecentMusic, entry) },
                            )
                        }
                    }
                }
            }
        }
    }
}

/* ------------------------------------------------------------------ */
/*  Header                                                             */
/* ------------------------------------------------------------------ */

@Composable
private fun HomeHeader(dateText: String) {
    Column(modifier = Modifier.padding(horizontal = ScreenPadding)) {
        Text(
            text = "Hello, XENO",
            color = HomeColors.PrimaryText,
            fontSize = 24.sp,
            fontWeight = FontWeight.ExtraBold,
        )
        Spacer(Modifier.height(2.dp))
        Text(
            text = dateText,
            color = HomeColors.SecondaryText,
            fontSize = 12.sp,
        )
    }
}

/* ------------------------------------------------------------------ */
/*  Section title row + "More >"                                       */
/* ------------------------------------------------------------------ */

@Composable
private fun MediaSection(
    title: String,
    onMoreClick: () -> Unit,
    content: @Composable () -> Unit,
) {
    Column(modifier = Modifier.fillMaxWidth().padding(top = 26.dp)) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = ScreenPadding),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.SpaceBetween,
        ) {
            Text(
                text = title,
                color = HomeColors.PrimaryText,
                fontSize = 18.sp,
                fontWeight = FontWeight.Bold,
            )
            Row(
                modifier = Modifier.plainClickable(onMoreClick),
                verticalAlignment = Alignment.CenterVertically,
            ) {
                Text(
                    text = "More",
                    color = HomeColors.SecondaryText,
                    fontSize = 13.sp,
                    fontWeight = FontWeight.Medium,
                )
                Spacer(Modifier.width(2.dp))
                ChevronRight(
                    color = HomeColors.SecondaryText,
                    modifier = Modifier.size(14.dp),
                )
            }
        }
        Spacer(Modifier.height(12.dp))
        content()
    }
}

@Composable
private fun ChevronRight(color: Color, modifier: Modifier = Modifier) {
    Canvas(modifier = modifier) {
        val w = size.width
        val path = Path().apply {
            moveTo(w * 0.36f, w * 0.18f)
            lineTo(w * 0.68f, w * 0.50f)
            lineTo(w * 0.36f, w * 0.82f)
        }
        drawPath(
            path = path,
            color = color,
            style = Stroke(width = w * 0.12f, cap = StrokeCap.Round, join = StrokeJoin.Round),
        )
    }
}

/* ------------------------------------------------------------------ */
/*  Card (used by all three rows)                                      */
/* ------------------------------------------------------------------ */

@Composable
private fun MediaCard(
    item: MediaCardItem,
    kind: MediaKind,
    width: Dp,
    aspectRatio: Float,
    onClick: () -> Unit,
) {
    Column(
        modifier = Modifier
            .width(width)
            .plainClickable(onClick),
    ) {
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .aspectRatio(aspectRatio)
                .clip(RoundedCornerShape(CardRadius))
                .background(Brush.linearGradient(item.gradient)),
        ) {
            if (item.thumbnail != null) {
                Image(
                    bitmap = item.thumbnail,
                    contentDescription = item.title,
                    contentScale = ContentScale.Crop,
                    modifier = Modifier.fillMaxSize(),
                )
            } else {
                MediaGlyph(
                    kind = kind,
                    modifier = Modifier
                        .align(Alignment.Center)
                        .size(34.dp),
                )
            }

            val progress = item.progress
            if (progress != null) {
                // soft shade so the bar stays readable on bright pictures
                Box(
                    modifier = Modifier
                        .align(Alignment.BottomCenter)
                        .fillMaxWidth()
                        .height(52.dp)
                        .background(
                            Brush.verticalGradient(
                                listOf(Color(0x00000000), Color(0x99000000))
                            )
                        ),
                )
                Box(
                    modifier = Modifier
                        .align(Alignment.BottomCenter)
                        .fillMaxWidth()
                        .padding(horizontal = 10.dp, vertical = 10.dp)
                        .height(3.dp)
                        .clip(CircleShape)
                        .background(Color(0x47FFFFFF)),
                ) {
                    Box(
                        modifier = Modifier
                            .fillMaxWidth(progress.coerceIn(0f, 1f))
                            .fillMaxHeight()
                            .clip(CircleShape)
                            .background(XenoColors.CrimsonBright),
                    )
                }
            }
        }

        Spacer(Modifier.height(8.dp))
        Text(
            text = item.title,
            color = HomeColors.PrimaryText,
            fontSize = 13.sp,
            lineHeight = 16.sp,
            fontWeight = FontWeight.Bold,
            maxLines = 1,
            overflow = TextOverflow.Ellipsis,
        )
        Spacer(Modifier.height(1.dp))
        Text(
            text = item.subtitle,
            color = HomeColors.SecondaryText,
            fontSize = 11.sp,
            lineHeight = 14.sp,
            maxLines = 1,
            overflow = TextOverflow.Ellipsis,
        )
    }
}

/* ------------------------------------------------------------------ */
/*  Glyphs shown on cards without a picture                            */
/* ------------------------------------------------------------------ */

@Composable
private fun MediaGlyph(kind: MediaKind, modifier: Modifier = Modifier) {
    Canvas(modifier = modifier) {
        val w = size.width
        drawCircle(color = Color.White.copy(alpha = 0.16f))

        when (kind) {
            MediaKind.Video -> {
                val triangle = Path().apply {
                    moveTo(w * 0.41f, w * 0.30f)
                    lineTo(w * 0.71f, w * 0.50f)
                    lineTo(w * 0.41f, w * 0.70f)
                    close()
                }
                drawPath(path = triangle, color = Color.White.copy(alpha = 0.92f))
            }

            MediaKind.Music -> {
                val k = w / 24f * 0.7f
                translate(left = w * 0.15f, top = w * 0.15f) {
                    scale(k, k, pivot = Offset.Zero) {
                        val tint = Color.White.copy(alpha = 0.92f)
                        drawCircle(color = tint, radius = 2.9f, center = Offset(8f, 17.4f))
                        drawLine(
                            color = tint,
                            start = Offset(10.9f, 17.4f),
                            end = Offset(10.9f, 5f),
                            strokeWidth = 2.2f,
                            cap = StrokeCap.Round,
                        )
                        val flag = Path().apply {
                            moveTo(10.9f, 5f)
                            cubicTo(13.6f, 5.8f, 16.6f, 6.6f, 18f, 10f)
                        }
                        drawPath(
                            path = flag,
                            color = tint,
                            style = Stroke(width = 2.2f, cap = StrokeCap.Round, join = StrokeJoin.Round),
                        )
                    }
                }
            }
        }
    }
}

/* ------------------------------------------------------------------ */
/*  Click without ripple                                               */
/* ------------------------------------------------------------------ */

@Composable
private fun Modifier.plainClickable(onClick: () -> Unit): Modifier {
    val interaction = remember { MutableInteractionSource() }
    return this.clickable(
        interactionSource = interaction,
        indication = null,
        onClick = onClick,
    )
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/MainActivity.kt

```kotlin
package com.xeno.mediaplayer

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.SystemBarStyle
import androidx.activity.compose.BackHandler
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.animation.Crossfade
import androidx.compose.foundation.background
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.navigationBarsPadding
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.statusBarsPadding
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.LifecycleEventObserver
import androidx.lifecycle.LifecycleOwner

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // every screen is dark, so the system bars always use light icons
        enableEdgeToEdge(
            statusBarStyle = SystemBarStyle.dark(android.graphics.Color.TRANSPARENT),
            navigationBarStyle = SystemBarStyle.dark(android.graphics.Color.TRANSPARENT),
        )
        setContent { XenoApp() }
    }
}

/* ------------------------------------------------------------------ */
/*  Permissions                                                        */
/* ------------------------------------------------------------------ */

@Composable
private fun XenoApp() {
    val context = LocalContext.current

    var mediaGranted by remember { mutableStateOf(hasMediaPermission(context)) }
    var allFilesGranted by remember { mutableStateOf(hasAllFilesAccess()) }

    val permissionLauncher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) {
        mediaGranted = hasMediaPermission(context)
    }

    // coming back from the system settings page re-checks both permissions
    DisposableEffect(context) {
        val owner = context as? LifecycleOwner
        val observer = LifecycleEventObserver { _, event ->
            if (event == Lifecycle.Event.ON_RESUME) {
                mediaGranted = hasMediaPermission(context)
                allFilesGranted = hasAllFilesAccess()
            }
        }
        owner?.lifecycle?.addObserver(observer)
        onDispose { owner?.lifecycle?.removeObserver(observer) }
    }

    if (!(mediaGranted || allFilesGranted)) {
        PermissionScreen(
            onAllowAllFiles = { openAllFilesSettings(context) },
            onAllowMedia = { permissionLauncher.launch(mediaPermissions()) },
        )
    } else {
        XenoMain(
            deepScan = deepScanAllowed(mediaGranted, allFilesGranted),
            onAllowAllFiles = { openAllFilesSettings(context) },
        )
    }
}

/* ------------------------------------------------------------------ */
/*  Main app                                                           */
/* ------------------------------------------------------------------ */

@Composable
private fun XenoMain(deepScan: Boolean, onAllowAllFiles: () -> Unit) {
    val dark = isSystemInDarkTheme()

    var selectedTab by rememberSaveable { mutableIntStateOf(0) }
    // null = Auto: Matte Black bar in dark theme, Pure White bar in light theme
    var styleOverride by rememberSaveable { mutableStateOf<PillStyle?>(null) }
    var rescanTick by remember { mutableIntStateOf(0) }

    // -1 means closed
    var videoIndex by rememberSaveable { mutableIntStateOf(-1) }
    var hardwareDecoder by rememberSaveable { mutableStateOf(true) }

    val style = styleOverride ?: if (dark) PillStyle.Black else PillStyle.White

    /* ---------------- library ---------------- */

    val library = rememberMediaLibrary(deepScan = deepScan, rescanTick = rescanTick)

    val cards = remember(library.videos, library.songs) {
        buildLibraryCards(library.videos, library.songs)
    }
    val folderItems = remember(library.folders) {
        library.folders.map { FolderUiItem(it.name, it.itemCount) }
    }
    val playbackTracks = remember(library.songs) {
        library.songs.map { PlaybackTrack(it.uri, it.title, it.artist, it.durationMs) }
    }

    /* ---------------- music playback ---------------- */

    val playback = rememberMusicPlayback(playbackTracks)
    val playerTracks = remember(playback.tracks) {
        playback.tracks.map { MusicTrack(it.title, it.durationMs) }
    }
    val currentTrack = playback.currentTrack

    fun openVideo(index: Int) {
        if (index !in library.videos.indices) return
        playback.stop()
        videoIndex = index
    }

    fun playSong(index: Int) {
        if (index >= 0) playback.play(index)
    }

    // music closes first, then tabs return to Home (the video player handles its own back)
    BackHandler(enabled = playback.currentIndex >= 0 && videoIndex < 0) { playback.stop() }
    BackHandler(
        enabled = playback.currentIndex < 0 && videoIndex < 0 && selectedTab != 0
    ) { selectedTab = 0 }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.Black),
    ) {
        Crossfade(targetState = selectedTab, label = "tabScreen") { tab ->
            when (tab) {
                0 -> HomeScreen(
                    continueWatching = emptyList(),
                    recentVideos = cards.recentVideos,
                    recentMusic = cards.recentSongs,
                    onItemClick = { section, item ->
                        when (section) {
                            HomeSection.RecentVideos -> openVideo(cards.videoIndexOf(item))
                            HomeSection.RecentMusic -> playSong(cards.songIndexOf(item))
                            HomeSection.ContinueWatching -> Unit
                        }
                    },
                )

                1 -> VideosScreen(
                    items = cards.allVideos,
                    onItemClick = { item -> openVideo(cards.videoIndexOf(item)) },
                )

                2 -> MusicScreen(
                    items = cards.allSongs,
                    onItemClick = { item -> playSong(cards.songIndexOf(item)) },
                )

                3 -> FoldersScreen(folders = folderItems)

                else -> SettingsScreen(
                    styleOverride = styleOverride,
                    onStyleChange = { styleOverride = it },
                    scanSummary = "${library.videos.size} videos, ${library.songs.size} songs, " +
                        "${library.folders.size} folders",
                    isScanning = library.isScanning,
                    deepScanGranted = deepScan,
                    onAllowAllFiles = onAllowAllFiles,
                    onRescan = { rescanTick++ },
                )
            }
        }

        if (library.isScanning) {
            ScanChip(
                count = library.scannedCount,
                modifier = Modifier
                    .align(Alignment.TopCenter)
                    .statusBarsPadding()
                    .padding(top = 10.dp),
            )
        }

        FloatingPillNav(
            selectedIndex = selectedTab,
            onSelected = { selectedTab = it },
            style = style,
            // tap the X badge to preview White -> Crimson -> Black
            onLogoClick = {
                styleOverride = when (style) {
                    PillStyle.Black -> PillStyle.White
                    PillStyle.White -> PillStyle.Crimson
                    PillStyle.Crimson -> PillStyle.Black
                }
            },
            modifier = Modifier
                .align(Alignment.BottomCenter)
                .navigationBarsPadding()
                .padding(horizontal = 16.dp, vertical = 16.dp),
        )

        // full-screen music player covers the nav bar while open
        if (currentTrack != null) {
            val folderName = library.songs.getOrNull(playback.currentIndex)?.folderName ?: "Music"

            MusicPlayerScreen(
                title = currentTrack.title,
                artist = currentTrack.artist,
                folderName = folderName,
                duration = if (playback.durationMs > 0L) playback.durationMs else currentTrack.durationMs,
                tracks = playerTracks,
                currentIndex = playback.currentIndex,
                position = playback.positionMs,
                isPlaying = playback.isPlaying,
                isShuffleOn = playback.shuffleOn,
                isRepeatOn = playback.repeatOn,
                modifier = Modifier.fillMaxSize(),
                onBack = { playback.stop() },
                onPlayPause = { playback.togglePlayPause() },
                onPrevious = { playback.previous() },
                onNext = { playback.next() },
                onShuffle = { playback.toggleShuffle() },
                onRepeat = { playback.toggleRepeat() },
                onSeek = { fraction -> playback.seekToFraction(fraction) },
                onTrackClick = { index -> playback.play(index) },
            )
        }

        // full-screen video player
        val video = library.videos.getOrNull(videoIndex)
        if (video != null) {
            VideoPlayerScreen(
                videoUri = video.uri,
                videoTitle = video.title,
                videoSubtitle = "${video.folderName} \u2022 ${if (hardwareDecoder) "HW" else "SW"}",
                modifier = Modifier.fillMaxSize(),
                initialHardwareDecoder = hardwareDecoder,
                onBack = { videoIndex = -1 },
                onPrevious = {
                    val size = library.videos.size
                    if (size > 0) videoIndex = (videoIndex - 1 + size) % size
                },
                onNext = {
                    val size = library.videos.size
                    if (size > 0) videoIndex = (videoIndex + 1) % size
                },
                onDecoderChange = { hardwareDecoder = it },
            )
        }
    }
}

@Composable
private fun ScanChip(count: Int, modifier: Modifier = Modifier) {
    Row(
        modifier = modifier
            .clip(CircleShape)
            .background(Color(0xE6161618))
            .padding(horizontal = 12.dp, vertical = 8.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        CircularProgressIndicator(
            color = Color(0xFFC8102E),
            strokeWidth = 2.dp,
            modifier = Modifier.size(14.dp),
        )
        Spacer(Modifier.width(8.dp))
        Text(
            text = "Scanning... $count",
            color = Color(0xFFF5F5F7),
            fontSize = 12.sp,
        )
    }
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/MediaLibrary.kt

```kotlin
package com.xeno.mediaplayer

import android.Manifest
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.net.Uri
import android.os.Build
import android.os.Environment
import android.provider.Settings
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.core.content.ContextCompat
import java.io.File
import java.util.IdentityHashMap

/* ------------------------------------------------------------------ */
/*  Permissions                                                        */
/* ------------------------------------------------------------------ */

fun mediaPermissions(): Array<String> =
    if (Build.VERSION.SDK_INT >= 33) {
        arrayOf(Manifest.permission.READ_MEDIA_VIDEO, Manifest.permission.READ_MEDIA_AUDIO)
    } else {
        arrayOf(Manifest.permission.READ_EXTERNAL_STORAGE)
    }

fun hasMediaPermission(context: Context): Boolean =
    mediaPermissions().all {
        ContextCompat.checkSelfPermission(context, it) == PackageManager.PERMISSION_GRANTED
    }

/** "All files access" (Android 11+). It lets the deep scan open hidden and app folders. */
fun hasAllFilesAccess(): Boolean =
    Build.VERSION.SDK_INT >= 30 && Environment.isExternalStorageManager()

/** Android 10 and older give full file access with the normal storage permission. */
fun deepScanAllowed(mediaGranted: Boolean, allFilesGranted: Boolean): Boolean =
    if (Build.VERSION.SDK_INT >= 30) allFilesGranted else mediaGranted

fun openAllFilesSettings(context: Context) {
    if (Build.VERSION.SDK_INT < 30) return
    val packageUri = Uri.parse("package:${context.packageName}")
    try {
        context.startActivity(
            Intent(Settings.ACTION_MANAGE_APP_ALL_FILES_ACCESS_PERMISSION, packageUri)
        )
    } catch (e: Exception) {
        context.startActivity(Intent(Settings.ACTION_MANAGE_ALL_FILES_ACCESS_PERMISSION))
    }
}

/* ------------------------------------------------------------------ */
/*  Library state                                                      */
/* ------------------------------------------------------------------ */

data class FolderGroup(
    val name: String,
    val path: String,
    val itemCount: Int,
)

class MediaLibraryState {
    var videos by mutableStateOf<List<ScannedMedia>>(emptyList())
        private set

    var songs by mutableStateOf<List<ScannedMedia>>(emptyList())
        private set

    var folders by mutableStateOf<List<FolderGroup>>(emptyList())
        private set

    var isScanning by mutableStateOf(false)
        private set

    var scannedCount by mutableIntStateOf(0)
        private set

    internal fun begin() {
        isScanning = true
        scannedCount = 0
    }

    internal fun progress(count: Int) {
        scannedCount = count
    }

    internal fun finish(result: ScanResult) {
        videos = result.videos
        songs = result.songs
        folders = buildFolders(result.videos, result.songs)
        scannedCount = result.videos.size + result.songs.size
    }

    internal fun end() {
        isScanning = false
    }
}

/** Scans on start and again whenever [deepScan] or [rescanTick] changes. */
@Composable
fun rememberMediaLibrary(deepScan: Boolean, rescanTick: Int): MediaLibraryState {
    val context = LocalContext.current.applicationContext
    val state = remember { MediaLibraryState() }

    LaunchedEffect(deepScan, rescanTick) {
        state.begin()
        try {
            val result = MediaScanner.scan(context, deepScan) { state.progress(it) }
            state.finish(result)
        } finally {
            state.end()
        }
    }

    return state
}

private fun buildFolders(
    videos: List<ScannedMedia>,
    songs: List<ScannedMedia>,
): List<FolderGroup> {
    val raw = (videos + songs)
        .groupBy { it.folderPath }
        .map { (path, items) -> FolderGroup(File(path).name.ifBlank { path }, path, items.size) }

    // several folders can share a name (for example "Sent"), so add the parent folder
    val duplicated = raw.groupingBy { it.name }.eachCount().filter { it.value > 1 }.keys

    return raw
        .map { group ->
            if (group.name in duplicated) {
                val parent = File(group.path).parentFile?.name.orEmpty()
                group.copy(name = "${group.name} ($parent)")
            } else {
                group
            }
        }
        .sortedBy { it.name.lowercase() }
}

/* ------------------------------------------------------------------ */
/*  Cards for the existing screens                                     */
/* ------------------------------------------------------------------ */

private val CardPalette = listOf(
    listOf(Color(0xFF1E3A5F), Color(0xFF4A90B8)),
    listOf(Color(0xFF5B2333), Color(0xFFD97B4F)),
    listOf(Color(0xFF1F3D2B), Color(0xFF6BAA75)),
    listOf(Color(0xFF3B1F6E), Color(0xFF8E5BD6)),
    listOf(Color(0xFF6E2A1F), Color(0xFFE08A4B)),
    listOf(Color(0xFF5E1F4A), Color(0xFFD96BA6)),
    listOf(Color(0xFF1F2A5E), Color(0xFF5B74D9)),
    listOf(Color(0xFF6E4A1F), Color(0xFFE0B04B)),
)

private fun gradientFor(key: String): List<Color> =
    CardPalette[(key.hashCode() and Int.MAX_VALUE) % CardPalette.size]

/**
 * Cards for the Home, Videos and Music screens. A card knows which list index it came from,
 * so a tap can open the right file even when two files share a name.
 */
class LibraryCards(
    val allVideos: List<MediaCardItem>,
    val allSongs: List<MediaCardItem>,
    val recentVideos: List<MediaCardItem>,
    val recentSongs: List<MediaCardItem>,
    private val videoIndex: IdentityHashMap<MediaCardItem, Int>,
    private val songIndex: IdentityHashMap<MediaCardItem, Int>,
) {
    fun videoIndexOf(card: MediaCardItem): Int = videoIndex[card] ?: -1

    fun songIndexOf(card: MediaCardItem): Int = songIndex[card] ?: -1
}

fun buildLibraryCards(videos: List<ScannedMedia>, songs: List<ScannedMedia>): LibraryCards {
    val videoIndex = IdentityHashMap<MediaCardItem, Int>()
    val songIndex = IdentityHashMap<MediaCardItem, Int>()

    val videoCards = videos.mapIndexed { index, video ->
        MediaCardItem(
            title = video.title,
            subtitle = video.folderName,
            gradient = gradientFor(video.path),
        ).also { videoIndex[it] = index }
    }

    val songCards = songs.mapIndexed { index, song ->
        MediaCardItem(
            title = song.title,
            subtitle = song.artist,
            gradient = gradientFor(song.path),
        ).also { songIndex[it] = index }
    }

    val recentVideos = videos.indices
        .sortedByDescending { videos[it].dateAddedSec }
        .take(20)
        .map { videoCards[it] }

    val recentSongs = songs.indices
        .sortedByDescending { songs[it].dateAddedSec }
        .take(20)
        .map { songCards[it] }

    return LibraryCards(
        allVideos = videoCards,
        allSongs = songCards,
        recentVideos = recentVideos,
        recentSongs = recentSongs,
        videoIndex = videoIndex,
        songIndex = songIndex,
    )
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/MediaScanner.kt

```kotlin
package com.xeno.mediaplayer

import android.content.ContentUris
import android.content.Context
import android.media.MediaMetadataRetriever
import android.net.Uri
import android.os.Environment
import android.provider.MediaStore
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.ensureActive
import kotlinx.coroutines.withContext
import java.io.File

/** One video or song found on the phone. */
data class ScannedMedia(
    val uri: Uri,
    val path: String,
    val title: String,
    /** Song: artist (or the folder name when the tag is empty). Video: the folder name. */
    val artist: String,
    val folderPath: String,
    val folderName: String,
    val durationMs: Long,
    val sizeBytes: Long,
    val dateAddedSec: Long,
    val isVideo: Boolean,
)

data class ScanResult(
    val videos: List<ScannedMedia>,
    val songs: List<ScannedMedia>,
)

/**
 * Two passes:
 * 1. MediaStore, the fast list the system already knows about.
 * 2. Deep scan (needs All files access): walks every folder, hidden ones and
 *    folders with a .nomedia file included, so WhatsApp, Telegram, TikTok and
 *    other app folders are not missed. Files found twice are kept once.
 *
 * Android/data and Android/obb are blocked by Android itself for every normal app.
 */
object MediaScanner {

    private val VideoExtensions = setOf(
        "mp4", "mkv", "webm", "avi", "mov", "3gp", "3gpp", "m4v",
        "ts", "flv", "wmv", "mpg", "mpeg", "mts", "m2ts",
    )

    private val AudioExtensions = setOf(
        "mp3", "m4a", "aac", "wav", "flac", "ogg", "oga", "opus",
        "amr", "awb", "wma", "mka", "3ga", "aif", "aiff", "m4b",
    )

    private const val MinFileBytes = 1024L
    private const val MaxDepth = 24
    private const val MaxDurationReads = 300

    suspend fun scan(
        context: Context,
        deepScan: Boolean,
        onProgress: (Int) -> Unit,
    ): ScanResult = withContext(Dispatchers.IO) {
        val videos = ArrayList<ScannedMedia>()
        val songs = ArrayList<ScannedMedia>()
        val seen = HashSet<String>()
        var counter = 0

        fun bump() {
            counter++
            if (counter % 50 == 0) onProgress(counter)
        }

        queryVideos(context, videos, seen) { bump() }
        queryAudio(context, songs, seen) { bump() }

        if (deepScan) {
            walk(storageRoots(context), videos, songs, seen) { bump() }
        }

        onProgress(counter)

        ScanResult(
            videos = videos.sortedByDescending { it.dateAddedSec },
            songs = songs.sortedBy { it.title.lowercase() },
        )
    }

    /* ---------------------------------------------------------------- */
    /*  Pass 1: MediaStore                                               */
    /* ---------------------------------------------------------------- */

    private fun CoroutineScope.queryVideos(
        context: Context,
        out: MutableList<ScannedMedia>,
        seen: MutableSet<String>,
        onItem: () -> Unit,
    ) {
        val collection = MediaStore.Video.Media.EXTERNAL_CONTENT_URI
        val projection = arrayOf(
            MediaStore.Video.Media._ID,
            MediaStore.Video.Media.DISPLAY_NAME,
            MediaStore.Video.Media.DURATION,
            MediaStore.Video.Media.SIZE,
            MediaStore.Video.Media.DATE_ADDED,
            MediaStore.Video.Media.DATA,
        )
        val cursor = (try {
            context.contentResolver.query(collection, projection, null, null, null)
        } catch (e: Exception) {
            null
        }) ?: return

        cursor.use { c ->
            val idCol = c.getColumnIndexOrThrow(MediaStore.Video.Media._ID)
            val nameCol = c.getColumnIndexOrThrow(MediaStore.Video.Media.DISPLAY_NAME)
            val durationCol = c.getColumnIndexOrThrow(MediaStore.Video.Media.DURATION)
            val sizeCol = c.getColumnIndexOrThrow(MediaStore.Video.Media.SIZE)
            val dateCol = c.getColumnIndexOrThrow(MediaStore.Video.Media.DATE_ADDED)
            val dataCol = c.getColumnIndexOrThrow(MediaStore.Video.Media.DATA)

            while (c.moveToNext()) {
                ensureActive()

                val size = c.getLong(sizeCol)
                if (size < MinFileBytes) continue

                val uri = ContentUris.withAppendedId(collection, c.getLong(idCol))
                val path = c.getString(dataCol)
                if (!seen.add(path ?: uri.toString())) continue

                val displayName = c.getString(nameCol) ?: "Video"
                val folderPath = path?.let { File(it).parent } ?: "Unknown"
                val folderName = folderLabel(folderPath)

                out += ScannedMedia(
                    uri = uri,
                    path = path ?: uri.toString(),
                    title = displayName.substringBeforeLast('.'),
                    artist = folderName,
                    folderPath = folderPath,
                    folderName = folderName,
                    durationMs = c.getLong(durationCol).coerceAtLeast(0L),
                    sizeBytes = size,
                    dateAddedSec = c.getLong(dateCol),
                    isVideo = true,
                )
                onItem()
            }
        }
    }

    private fun CoroutineScope.queryAudio(
        context: Context,
        out: MutableList<ScannedMedia>,
        seen: MutableSet<String>,
        onItem: () -> Unit,
    ) {
        val collection = MediaStore.Audio.Media.EXTERNAL_CONTENT_URI
        val projection = arrayOf(
            MediaStore.Audio.Media._ID,
            MediaStore.Audio.Media.DISPLAY_NAME,
            MediaStore.Audio.Media.TITLE,
            MediaStore.Audio.Media.ARTIST,
            MediaStore.Audio.Media.DURATION,
            MediaStore.Audio.Media.SIZE,
            MediaStore.Audio.Media.DATE_ADDED,
            MediaStore.Audio.Media.DATA,
        )
        val cursor = (try {
            context.contentResolver.query(collection, projection, null, null, null)
        } catch (e: Exception) {
            null
        }) ?: return

        cursor.use { c ->
            val idCol = c.getColumnIndexOrThrow(MediaStore.Audio.Media._ID)
            val nameCol = c.getColumnIndexOrThrow(MediaStore.Audio.Media.DISPLAY_NAME)
            val titleCol = c.getColumnIndexOrThrow(MediaStore.Audio.Media.TITLE)
            val artistCol = c.getColumnIndexOrThrow(MediaStore.Audio.Media.ARTIST)
            val durationCol = c.getColumnIndexOrThrow(MediaStore.Audio.Media.DURATION)
            val sizeCol = c.getColumnIndexOrThrow(MediaStore.Audio.Media.SIZE)
            val dateCol = c.getColumnIndexOrThrow(MediaStore.Audio.Media.DATE_ADDED)
            val dataCol = c.getColumnIndexOrThrow(MediaStore.Audio.Media.DATA)

            while (c.moveToNext()) {
                ensureActive()

                val size = c.getLong(sizeCol)
                if (size < MinFileBytes) continue

                val uri = ContentUris.withAppendedId(collection, c.getLong(idCol))
                val path = c.getString(dataCol)
                if (!seen.add(path ?: uri.toString())) continue

                val displayName = (c.getString(nameCol) ?: "Audio").substringBeforeLast('.')
                val title = c.getString(titleCol)?.takeIf { it.isNotBlank() } ?: displayName
                val folderPath = path?.let { File(it).parent } ?: "Unknown"
                val folderName = folderLabel(folderPath)
                val artist = c.getString(artistCol)
                    ?.takeIf { it.isNotBlank() && it != "<unknown>" }
                    ?: folderName

                out += ScannedMedia(
                    uri = uri,
                    path = path ?: uri.toString(),
                    title = title,
                    artist = artist,
                    folderPath = folderPath,
                    folderName = folderName,
                    durationMs = c.getLong(durationCol).coerceAtLeast(0L),
                    sizeBytes = size,
                    dateAddedSec = c.getLong(dateCol),
                    isVideo = false,
                )
                onItem()
            }
        }
    }

    /* ---------------------------------------------------------------- */
    /*  Pass 2: deep scan of the file system                             */
    /* ---------------------------------------------------------------- */

    private fun CoroutineScope.walk(
        roots: List<File>,
        videos: MutableList<ScannedMedia>,
        songs: MutableList<ScannedMedia>,
        seen: MutableSet<String>,
        onItem: () -> Unit,
    ) {
        var durationReads = 0
        val stack = ArrayDeque<Pair<File, Int>>()
        roots.forEach { stack.addLast(it to 0) }

        while (stack.isNotEmpty()) {
            ensureActive()

            val (dir, depth) = stack.removeLast()
            val children = (try {
                dir.listFiles()
            } catch (e: SecurityException) {
                null
            }) ?: continue

            for (file in children) {
                val name = file.name

                if (file.isDirectory) {
                    if (depth + 1 > MaxDepth) continue
                    if (isBlockedDirectory(file)) continue
                    stack.addLast(file to depth + 1)
                    continue
                }

                if (name.startsWith(".trashed-") || name.startsWith(".pending-")) continue

                val extension = name.substringAfterLast('.', "").lowercase()
                val isVideo = extension in VideoExtensions
                val isAudio = !isVideo && extension in AudioExtensions
                if (!isVideo && !isAudio) continue

                val size = file.length()
                if (size < MinFileBytes) continue

                val path = file.absolutePath
                if (!seen.add(path)) continue

                val duration = if (durationReads < MaxDurationReads) {
                    durationReads++
                    readDuration(path)
                } else {
                    0L
                }

                val folderPath = file.parent ?: "Unknown"
                val folderName = folderLabel(folderPath)

                val item = ScannedMedia(
                    uri = Uri.fromFile(file),
                    path = path,
                    title = name.substringBeforeLast('.'),
                    artist = folderName,
                    folderPath = folderPath,
                    folderName = folderName,
                    durationMs = duration,
                    sizeBytes = size,
                    dateAddedSec = file.lastModified() / 1000L,
                    isVideo = isVideo,
                )
                if (isVideo) videos += item else songs += item
                onItem()
            }
        }
    }

    private fun isBlockedDirectory(dir: File): Boolean {
        val path = dir.absolutePath
        return path.endsWith("/Android/data") ||
            path.endsWith("/Android/obb") ||
            dir.name == ".thumbnails" ||
            dir.name == ".thumbs"
    }

    private fun storageRoots(context: Context): List<File> {
        val roots = LinkedHashSet<File>()
        roots.add(Environment.getExternalStorageDirectory())

        // memory card or other volumes
        context.getExternalFilesDirs(null).forEach { dir ->
            val path = dir?.absolutePath ?: return@forEach
            val index = path.indexOf("/Android/")
            if (index > 0) roots.add(File(path.substring(0, index)))
        }
        return roots.filter { it.exists() && it.canRead() }
    }

    private fun readDuration(path: String): Long {
        val retriever = MediaMetadataRetriever()
        return try {
            retriever.setDataSource(path)
            retriever.extractMetadata(MediaMetadataRetriever.METADATA_KEY_DURATION)
                ?.toLongOrNull() ?: 0L
        } catch (e: Exception) {
            0L
        } finally {
            try {
                retriever.release()
            } catch (e: Exception) {
                // nothing to do
            }
        }
    }

    private fun folderLabel(folderPath: String): String =
        File(folderPath).name.ifBlank { folderPath }
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/MusicPlaybackController.kt

```kotlin
package com.xeno.mediaplayer

import android.content.Context
import android.media.MediaMetadataRetriever
import android.media.audiofx.BassBoost
import android.media.audiofx.Equalizer
import android.media.audiofx.LoudnessEnhancer
import android.net.Uri
import android.os.SystemClock
import android.provider.MediaStore
import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableFloatStateOf
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableLongStateOf
import androidx.compose.runtime.mutableStateListOf
import androidx.compose.runtime.mutableStateMapOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.platform.LocalContext
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.Player
import androidx.media3.exoplayer.ExoPlayer
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.delay
import kotlinx.coroutines.withContext
import java.io.File
import kotlin.math.roundToInt

/**
 * One playable song. [uri] is the content Uri of the audio file.
 * A track with a null [uri] has nothing to play, so the controller only
 * runs a silent clock for it (used by the demo list).
 */
data class PlaybackTrack(
    val uri: Uri?,
    val title: String,
    val artist: String,
    val durationMs: Long,
)

/** Equalizer presets. Slider levels go from -1f (cut) to +1f (boost). */
enum class EqPreset(
    val label: String,
    val bench: Float,
    val low: Float,
    val mid: Float,
    val high: Float,
    val bass: Float,
    val saturation: Float,
) {
    NORMAL("NORMAL", 0f, 0f, 0f, 0f, 0f, 0f),
    BASS("BASS", 0.9f, 0.6f, 0f, -0.1f, 0.75f, 0.15f),
    ROCK("ROCK", 0.5f, 0.3f, -0.35f, 0.55f, 0.3f, 0.35f),
    POP("POP", -0.15f, 0.3f, 0.45f, 0.3f, 0.2f, 0.2f),
}

data class AudioInfo(
    val bitrateKbps: Int?,
    val format: String,
    val folderPath: String,
)

/**
 * ExoPlayer wrapper that exposes its state as Compose state.
 * Real audio is played when every track in the list has a [PlaybackTrack.uri].
 *
 * Besides playback it owns:
 * - the equalizer: Android [Equalizer] (4 sliders), [BassBoost] (Bass dial) and
 *   [LoudnessEnhancer] (Saturation dial, Android has no separate saturation effect),
 * - the sleep timer with a fade out,
 * - playback speed,
 * - track renaming (the new name is kept inside the app, the file is not renamed).
 */
class MusicPlaybackController(context: Context) {

    private val appContext = context.applicationContext
    private val prefs = appContext.getSharedPreferences("xeno_music", Context.MODE_PRIVATE)

    var tracks by mutableStateOf<List<PlaybackTrack>>(emptyList())
        private set

    /** -1 means nothing is open. */
    var currentIndex by mutableIntStateOf(-1)
        private set

    var isPlaying by mutableStateOf(false)
        private set

    var positionMs by mutableLongStateOf(0L)
        private set

    var durationMs by mutableLongStateOf(0L)
        private set

    var shuffleOn by mutableStateOf(false)
        private set

    var repeatOn by mutableStateOf(false)
        private set

    val currentTrack: PlaybackTrack?
        get() = tracks.getOrNull(currentIndex)

    /* ---------------- equalizer state ---------------- */

    var eqEnabled by mutableStateOf(true)
        private set

    /** 0f..1f, drives [BassBoost]. */
    var bass by mutableFloatStateOf(0f)
        private set

    /** 0f..1f, drives [LoudnessEnhancer]. */
    var saturation by mutableFloatStateOf(0f)
        private set

    /** Bench, Low, Mid, High, each -1f..+1f. */
    val bandLevels = mutableStateListOf(0f, 0f, 0f, 0f)

    /** The active preset, or null once a dial or slider was moved by hand. */
    var preset by mutableStateOf<EqPreset?>(EqPreset.NORMAL)
        private set

    var eqAvailable by mutableStateOf(false)
        private set

    /** Boost range of the device equalizer in dB (used to label the sliders). */
    var eqMaxDb by mutableFloatStateOf(12f)
        private set

    /* ---------------- sleep timer, speed, rename ---------------- */

    /** 0 means the sleep timer is off. */
    var sleepMinutes by mutableIntStateOf(0)
        private set

    var sleepRemainingMs by mutableLongStateOf(0L)
        private set

    var speed by mutableFloatStateOf(1f)
        private set

    /** Track key -> new name. */
    val titleOverrides = mutableStateMapOf<String, String>()

    /* ---------------- internals ---------------- */

    private var audioMode = false
    private var sleepEndAt = 0L

    private var equalizer: Equalizer? = null
    private var bassBoost: BassBoost? = null
    private var loudness: LoudnessEnhancer? = null
    private var effectSessionId = C.AUDIO_SESSION_ID_UNSET
    private var bandMin = -1500
    private var bandMax = 1500
    private var bandGroups: List<List<Int>> = List(4) { emptyList() }

    private val player: ExoPlayer = ExoPlayer.Builder(context).build()

    private val listener = object : Player.Listener {
        override fun onPlayWhenReadyChanged(playWhenReady: Boolean, reason: Int) {
            if (audioMode && currentIndex >= 0) isPlaying = playWhenReady
        }

        override fun onPlaybackStateChanged(playbackState: Int) {
            if (!audioMode || currentIndex < 0) return
            when (playbackState) {
                Player.STATE_READY -> {
                    val length = player.duration
                    if (length != C.TIME_UNSET && length > 0L) durationMs = length
                }

                Player.STATE_ENDED -> isPlaying = false
                else -> Unit
            }
        }

        override fun onMediaItemTransition(mediaItem: MediaItem?, reason: Int) {
            if (!audioMode || currentIndex < 0) return
            currentIndex = player.currentMediaItemIndex
            positionMs = 0L
            durationMs = tracks.getOrNull(currentIndex)?.durationMs ?: 0L
        }

        override fun onShuffleModeEnabledChanged(shuffleModeEnabled: Boolean) {
            shuffleOn = shuffleModeEnabled
        }

        override fun onRepeatModeChanged(repeatMode: Int) {
            repeatOn = repeatMode != Player.REPEAT_MODE_OFF
        }

        override fun onAudioSessionIdChanged(audioSessionId: Int) {
            attachEffects(audioSessionId)
        }
    }

    init {
        player.setAudioAttributes(
            AudioAttributes.Builder()
                .setUsage(C.USAGE_MEDIA)
                .setContentType(C.AUDIO_CONTENT_TYPE_MUSIC)
                .build(),
            true,
        )
        player.setHandleAudioBecomingNoisy(true)
        player.setWakeMode(C.WAKE_MODE_LOCAL)
        player.addListener(listener)

        for ((key, value) in prefs.all) {
            if (key.startsWith(TitlePrefix) && value is String) {
                titleOverrides[key.removePrefix(TitlePrefix)] = value
            }
        }

        attachEffects(player.audioSessionId)
        active = this
    }

    /* ---------------- tracks and transport ---------------- */

    fun setTracks(newTracks: List<PlaybackTrack>) {
        if (newTracks == tracks) return

        tracks = newTracks
        audioMode = newTracks.isNotEmpty() && newTracks.all { it.uri != null }

        player.stop()
        player.clearMediaItems()
        if (audioMode) {
            player.setMediaItems(newTracks.map { MediaItem.fromUri(it.uri!!) }, false)
        }

        currentIndex = -1
        isPlaying = false
        positionMs = 0L
        durationMs = 0L
    }

    fun play(index: Int) {
        if (index !in tracks.indices) return

        currentIndex = index
        positionMs = 0L
        durationMs = tracks[index].durationMs
        isPlaying = true

        if (audioMode) {
            player.seekTo(index, 0L)
            if (player.playbackState == Player.STATE_IDLE) player.prepare()
            player.play()
        }
    }

    fun togglePlayPause() {
        if (currentIndex < 0) return

        if (audioMode) {
            if (player.playbackState == Player.STATE_ENDED) {
                player.seekTo(currentIndex, 0L)
                positionMs = 0L
                player.play()
            } else if (player.playWhenReady) {
                player.pause()
            } else {
                player.play()
            }
        } else {
            isPlaying = !isPlaying
        }
    }

    fun next() {
        if (currentIndex < 0 || tracks.isEmpty()) return

        if (audioMode) {
            if (player.hasNextMediaItem()) player.seekToNextMediaItem() else play(0)
        } else {
            play((currentIndex + 1) % tracks.size)
        }
    }

    fun previous() {
        if (currentIndex < 0 || tracks.isEmpty()) return

        if (positionMs > 3000L) {
            seekToMs(0L)
            return
        }

        if (audioMode) {
            if (player.hasPreviousMediaItem()) player.seekToPreviousMediaItem() else play(tracks.lastIndex)
        } else {
            play((currentIndex - 1 + tracks.size) % tracks.size)
        }
    }

    fun seekToFraction(fraction: Float) {
        val length = if (durationMs > 0L) durationMs else currentTrack?.durationMs ?: 0L
        seekToMs((fraction.coerceIn(0f, 1f) * length).toLong())
    }

    private fun seekToMs(target: Long) {
        if (audioMode) player.seekTo(target)
        positionMs = target
    }

    fun toggleShuffle() {
        if (audioMode) {
            player.shuffleModeEnabled = !player.shuffleModeEnabled
        } else {
            shuffleOn = !shuffleOn
        }
    }

    fun toggleRepeat() {
        if (audioMode) {
            player.repeatMode =
                if (repeatOn) Player.REPEAT_MODE_OFF else Player.REPEAT_MODE_ALL
        } else {
            repeatOn = !repeatOn
        }
    }

    /** Stops playback and closes the player screen. */
    fun stop() {
        if (audioMode) player.stop()
        currentIndex = -1
        isPlaying = false
        positionMs = 0L
        cancelSleepTimer()
    }

    /** Called twice a second by [rememberMusicPlayback]. */
    fun tick(deltaMs: Long) {
        tickSleepTimer()

        if (currentIndex < 0) return

        if (audioMode) {
            positionMs = player.currentPosition.coerceAtLeast(0L)
            val length = player.duration
            if (length != C.TIME_UNSET && length > 0L) durationMs = length
        } else if (isPlaying) {
            positionMs += (deltaMs * speed).toLong()
            if (durationMs > 0L && positionMs >= durationMs) next()
        }
    }

    fun release() {
        releaseEffects()
        if (active === this) active = null
        player.removeListener(listener)
        player.release()
    }

    /* ---------------- equalizer ---------------- */

    fun setEqEnabled(enabled: Boolean) {
        eqEnabled = enabled
        applyEffects()
    }

    fun setBass(value: Float) {
        bass = value.coerceIn(0f, 1f)
        preset = null
        applyEffects()
    }

    fun setSaturation(value: Float) {
        saturation = value.coerceIn(0f, 1f)
        preset = null
        applyEffects()
    }

    /** [index]: 0 Bench, 1 Low, 2 Mid, 3 High. */
    fun setBandLevel(index: Int, level: Float) {
        if (index !in 0..3) return
        bandLevels[index] = level.coerceIn(-1f, 1f)
        preset = null
        applyEffects()
    }

    fun applyPreset(newPreset: EqPreset) {
        preset = newPreset
        bandLevels[0] = newPreset.bench
        bandLevels[1] = newPreset.low
        bandLevels[2] = newPreset.mid
        bandLevels[3] = newPreset.high
        bass = newPreset.bass
        saturation = newPreset.saturation
        eqEnabled = true
        applyEffects()
    }

    private fun attachEffects(sessionId: Int) {
        if (sessionId == C.AUDIO_SESSION_ID_UNSET) return
        if (sessionId == effectSessionId && equalizer != null) return

        releaseEffects()
        effectSessionId = sessionId

        try {
            val eq = Equalizer(0, sessionId)
            val count = eq.numberOfBands.toInt()
            val range = eq.bandLevelRange
            bandMin = range[0].toInt()
            bandMax = range[1].toInt()
            eqMaxDb = bandMax / 100f

            // Bench < 150 Hz, Low < 600 Hz, Mid < 3 kHz, High above
            val groups = List(4) { mutableListOf<Int>() }
            for (band in 0 until count) {
                val hertz = eq.getCenterFreq(band.toShort()) / 1000
                val group = when {
                    hertz < 150 -> 0
                    hertz < 600 -> 1
                    hertz < 3000 -> 2
                    else -> 3
                }
                groups[group].add(band)
            }
            // a device with few bands: an empty slider borrows the nearest band
            if (count > 0) {
                for (group in 0 until 4) {
                    if (groups[group].isEmpty()) {
                        groups[group].add((group * (count - 1) / 3.0).roundToInt())
                    }
                }
            }
            bandGroups = groups
            equalizer = eq
        } catch (e: Exception) {
            equalizer = null
        }

        try {
            bassBoost = BassBoost(0, sessionId)
        } catch (e: Exception) {
            bassBoost = null
        }

        try {
            loudness = LoudnessEnhancer(sessionId)
        } catch (e: Exception) {
            loudness = null
        }

        eqAvailable = equalizer != null
        applyEffects()
    }

    private fun applyEffects() {
        val on = eqEnabled

        try {
            equalizer?.let { eq ->
                eq.enabled = on
                if (on) {
                    for (group in 0 until 4) {
                        val level = bandLevels[group]
                        val millibels = if (level >= 0f) level * bandMax else level * -bandMin
                        val clamped = millibels.roundToInt().coerceIn(bandMin, bandMax)
                        for (band in bandGroups[group]) {
                            eq.setBandLevel(band.toShort(), clamped.toShort())
                        }
                    }
                }
            }
        } catch (e: Exception) {
            // the device rejected the setting
        }

        try {
            bassBoost?.let { boost ->
                if (boost.strengthSupported) {
                    boost.setStrength((bass * 1000f).roundToInt().toShort())
                }
                boost.enabled = on && bass > 0f
            }
        } catch (e: Exception) {
            // the device rejected the setting
        }

        try {
            loudness?.let { enhancer ->
                enhancer.setTargetGain((saturation * SaturationMaxGainMb).roundToInt())
                enhancer.enabled = on && saturation > 0f
            }
        } catch (e: Exception) {
            // the device rejected the setting
        }
    }

    private fun releaseEffects() {
        try {
            equalizer?.release()
        } catch (e: Exception) {
            // already released
        }
        try {
            bassBoost?.release()
        } catch (e: Exception) {
            // already released
        }
        try {
            loudness?.release()
        } catch (e: Exception) {
            // already released
        }
        equalizer = null
        bassBoost = null
        loudness = null
        effectSessionId = C.AUDIO_SESSION_ID_UNSET
        eqAvailable = false
    }

    /* ---------------- sleep timer ---------------- */

    /** [minutes] 15, 30 or 60 starts the timer, 0 turns it off. */
    fun setSleepTimer(minutes: Int) {
        if (minutes <= 0) {
            cancelSleepTimer()
            return
        }
        sleepMinutes = minutes
        sleepEndAt = SystemClock.elapsedRealtime() + minutes * 60_000L
        sleepRemainingMs = minutes * 60_000L
    }

    private fun cancelSleepTimer() {
        sleepMinutes = 0
        sleepEndAt = 0L
        sleepRemainingMs = 0L
        player.volume = 1f
    }

    private fun tickSleepTimer() {
        if (sleepEndAt <= 0L) return

        val remaining = sleepEndAt - SystemClock.elapsedRealtime()
        sleepRemainingMs = remaining.coerceAtLeast(0L)

        if (remaining <= 0L) {
            // faded to silence: pause, then bring the volume back for the next play
            if (audioMode) player.pause()
            isPlaying = false
            cancelSleepTimer()
        } else if (remaining <= SleepFadeMs) {
            player.volume = (remaining.toFloat() / SleepFadeMs).coerceIn(0f, 1f)
        }
    }

    /* ---------------- speed ---------------- */

    fun setSpeed(value: Float) {
        speed = value
        player.setPlaybackSpeed(value)
    }

    /* ---------------- rename ---------------- */

    fun keyOf(track: PlaybackTrack): String = track.uri?.toString() ?: "demo:${track.title}"

    fun displayTitle(track: PlaybackTrack): String = titleOverrides[keyOf(track)] ?: track.title

    /** Saves a new name for the playing track. An empty name restores the original. */
    fun renameCurrent(newTitle: String) {
        val track = currentTrack ?: return
        val key = keyOf(track)
        val cleaned = newTitle.trim()

        if (cleaned.isEmpty() || cleaned == track.title) {
            titleOverrides.remove(key)
            prefs.edit().remove(TitlePrefix + key).apply()
        } else {
            titleOverrides[key] = cleaned
            prefs.edit().putString(TitlePrefix + key, cleaned).apply()
        }
    }

    /* ---------------- audio info ---------------- */

    suspend fun loadAudioInfo(track: PlaybackTrack): AudioInfo = withContext(Dispatchers.IO) {
        val uri = track.uri
            ?: return@withContext AudioInfo(null, "Demo", "-")

        val path: String? = if (uri.scheme == "file") uri.path else queryPath(uri)

        var bitrate: Int? = null
        var mime: String? = null
        val retriever = MediaMetadataRetriever()
        try {
            retriever.setDataSource(appContext, uri)
            bitrate = retriever.extractMetadata(MediaMetadataRetriever.METADATA_KEY_BITRATE)
                ?.toIntOrNull()
                ?.div(1000)
            mime = retriever.extractMetadata(MediaMetadataRetriever.METADATA_KEY_MIMETYPE)
        } catch (e: Exception) {
            // unreadable file: the fields stay empty
        } finally {
            try {
                retriever.release()
            } catch (e: Exception) {
                // nothing to do
            }
        }

        val extension = path?.substringAfterLast('.', "")?.takeIf { it.isNotBlank() }
        val format = extension?.uppercase()
            ?: mime?.substringAfter('/')?.uppercase()
            ?: "Unknown"

        AudioInfo(
            bitrateKbps = bitrate,
            format = format,
            folderPath = path?.let { File(it).parent } ?: "Unknown",
        )
    }

    private fun queryPath(uri: Uri): String? = try {
        appContext.contentResolver
            .query(uri, arrayOf(MediaStore.MediaColumns.DATA), null, null, null)
            ?.use { cursor -> if (cursor.moveToFirst()) cursor.getString(0) else null }
    } catch (e: Exception) {
        null
    }

    companion object {
        private const val TitlePrefix = "title:"
        private const val SleepFadeMs = 10_000L
        private const val SaturationMaxGainMb = 800f

        /** The controller of the running app, so a screen can reach it without extra wiring. */
        @Volatile
        var active: MusicPlaybackController? = null
            private set
    }
}

@Composable
fun rememberMusicPlayback(tracks: List<PlaybackTrack>): MusicPlaybackController {
    val context = LocalContext.current
    val controller = remember { MusicPlaybackController(context.applicationContext) }

    DisposableEffect(controller) {
        onDispose { controller.release() }
    }

    LaunchedEffect(controller, tracks) {
        controller.setTracks(tracks)
    }

    LaunchedEffect(controller) {
        while (true) {
            delay(500L)
            controller.tick(500L)
        }
    }

    return controller
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/MusicPlayerScreen.kt

```kotlin
package com.xeno.mediaplayer

import androidx.activity.compose.BackHandler
import androidx.compose.animation.Crossfade
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.gestures.detectHorizontalDragGestures
import androidx.compose.foundation.gestures.detectTapGestures
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.BoxWithConstraints
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.WindowInsets
import androidx.compose.foundation.layout.aspectRatio
import androidx.compose.foundation.layout.asPaddingValues
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.navigationBars
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.statusBarsPadding
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberUpdatedState
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.ImageBitmap
import androidx.compose.ui.graphics.Path
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.StrokeJoin
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.drawscope.scale
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.semantics.Role
import androidx.compose.ui.semantics.contentDescription
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.coerceAtLeast
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.compose.animation.AnimatedVisibility
import androidx.compose.animation.core.Spring
import androidx.compose.animation.core.animateDpAsState
import androidx.compose.animation.core.animateFloatAsState
import androidx.compose.animation.core.spring
import androidx.compose.animation.fadeIn
import androidx.compose.animation.slideInVertically
import androidx.compose.foundation.gestures.detectDragGestures
import androidx.compose.foundation.gestures.detectVerticalDragGestures
import androidx.compose.foundation.layout.ColumnScope
import androidx.compose.foundation.layout.RowScope
import androidx.compose.foundation.layout.fillMaxHeight
import androidx.compose.foundation.layout.offset
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.text.BasicTextField
import androidx.compose.foundation.verticalScroll
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.produceState
import androidx.compose.ui.draw.alpha
import androidx.compose.ui.geometry.CornerRadius
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.SolidColor
import androidx.compose.ui.graphics.lerp
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.unit.IntOffset
import java.util.Locale
import kotlin.math.abs
import kotlin.math.atan2
import kotlin.math.cos
import kotlin.math.min
import kotlin.math.roundToInt
import kotlin.math.sin

/* ------------------------------------------------------------------ */
/*  Model                                                              */
/* ------------------------------------------------------------------ */

/** One entry of the tracklist. [durationMs] is in milliseconds. */
data class MusicTrack(
    val title: String,
    val durationMs: Long,
)

/* ------------------------------------------------------------------ */
/*  Colors / type                                                      */
/* ------------------------------------------------------------------ */

private val MatteBlack = Color(0xFF141311)
private val AntiqueGold = Color(0xFFD4AF37)
private val SoftWhite = Color(0xFFF1EDE4)
private val DimText = Color(0xFF7D7668)
private val DividerColor = Color(0xFF2A2825)
private val SerifFont = FontFamily.Serif

private val SideMargin = 28.dp
private val ArtSideMargin = 56.dp

/* ------------------------------------------------------------------ */
/*  Screen                                                             */
/* ------------------------------------------------------------------ */

/**
 * Music player with two views: Now Playing and Tracklist.
 * The Queue icon opens the tracklist, the "^" chevron (or system back) closes it.
 *
 * @param duration length of the current track in milliseconds
 * @param position current playback position in milliseconds
 * @param currentIndex index of the playing item inside [tracks]
 * @param bottomPadding space kept free at the bottom (default clears the floating pill bar)
 * @param onSeek called with 0f..1f when the user taps or drags the seek line
 */
@Composable
fun MusicPlayerScreen(
    title: String,
    artist: String,
    folderName: String,
    duration: Long,
    tracks: List<MusicTrack>,
    modifier: Modifier = Modifier,
    currentIndex: Int = 0,
    position: Long = 0L,
    isPlaying: Boolean = false,
    isFavorite: Boolean = false,
    isShuffleOn: Boolean = false,
    isRepeatOn: Boolean = false,
    albumArt: ImageBitmap? = null,
    bottomPadding: Dp = PillNavHeight + 32.dp,
    onBack: () -> Unit = {},
    onFavorite: () -> Unit = {},
    onMore: () -> Unit = {},
    onPlayPause: () -> Unit = {},
    onPrevious: () -> Unit = {},
    onNext: () -> Unit = {},
    onShuffle: () -> Unit = {},
    onRepeat: () -> Unit = {},
    onFolderClick: () -> Unit = {},
    onSeek: (Float) -> Unit = {},
    onTrackClick: (Int) -> Unit = {},
    controller: MusicPlaybackController? = MusicPlaybackController.active,
) {
    var showTracklist by rememberSaveable { mutableStateOf(false) }
    var showOptionsSheet by rememberSaveable { mutableStateOf(false) }
    val navInset = WindowInsets.navigationBars.asPaddingValues().calculateBottomPadding()
    val bottomSpace = bottomPadding + navInset

    // names changed in the options sheet
    val shownTitle = controller?.let { c -> c.currentTrack?.let { c.displayTitle(it) } } ?: title
    val shownTracks = controller?.let { c ->
        if (c.titleOverrides.isEmpty() || c.tracks.size != tracks.size) {
            tracks
        } else {
            tracks.mapIndexed { i, t -> MusicTrack(c.displayTitle(c.tracks[i]), t.durationMs) }
        }
    } ?: tracks

    BackHandler(enabled = showTracklist) { showTracklist = false }
    BackHandler(enabled = showOptionsSheet) { showOptionsSheet = false }

    Box(
        modifier = modifier
            .fillMaxSize()
            .background(MatteBlack),
    ) {
        Crossfade(targetState = showTracklist, label = "musicView") { tracklistVisible ->
            if (tracklistVisible) {
                TracklistView(
                    folderName = folderName,
                    tracks = shownTracks,
                    currentIndex = currentIndex,
                    bottomSpace = bottomSpace,
                    onClose = { showTracklist = false },
                    onTrackClick = onTrackClick,
                )
            } else {
                NowPlayingView(
                    title = shownTitle,
                    artist = artist,
                    duration = duration,
                    position = position,
                    isPlaying = isPlaying,
                    isFavorite = isFavorite,
                    isShuffleOn = isShuffleOn,
                    isRepeatOn = isRepeatOn,
                    albumArt = albumArt,
                    bottomSpace = bottomSpace,
                    onBack = onBack,
                    onQueue = { showTracklist = true },
                    onFavorite = onFavorite,
                    onMore = { showOptionsSheet = true; onMore() },
                    onPlayPause = onPlayPause,
                    onPrevious = onPrevious,
                    onNext = onNext,
                    onShuffle = onShuffle,
                    onRepeat = onRepeat,
                    onFolderClick = onFolderClick,
                    onSeek = onSeek,
                )
            }
        }

        if (showOptionsSheet && controller != null) {
            MusicOptionsOverlay(
                controller = controller,
                onDismiss = { showOptionsSheet = false },
            )
        }
    }
}

/* ------------------------------------------------------------------ */
/*  View 1: Now Playing                                                */
/* ------------------------------------------------------------------ */

@Composable
private fun NowPlayingView(
    title: String,
    artist: String,
    duration: Long,
    position: Long,
    isPlaying: Boolean,
    isFavorite: Boolean,
    isShuffleOn: Boolean,
    isRepeatOn: Boolean,
    albumArt: ImageBitmap?,
    bottomSpace: Dp,
    onBack: () -> Unit,
    onQueue: () -> Unit,
    onFavorite: () -> Unit,
    onMore: () -> Unit,
    onPlayPause: () -> Unit,
    onPrevious: () -> Unit,
    onNext: () -> Unit,
    onShuffle: () -> Unit,
    onRepeat: () -> Unit,
    onFolderClick: () -> Unit,
    onSeek: (Float) -> Unit,
) {
    val progress = if (duration > 0L) {
        (position.toFloat() / duration.toFloat()).coerceIn(0f, 1f)
    } else {
        0f
    }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .statusBarsPadding(),
    ) {
        /* top bar: "<" on the left, Queue / Favorite / More on the right */
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .height(56.dp)
                .padding(horizontal = 12.dp),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            IconTap(MusicGlyph.Back, "Back", onBack)
            Spacer(Modifier.weight(1f))
            IconTap(MusicGlyph.Queue, "Tracklist", onQueue, iconSize = 20.dp)
            IconTap(
                glyph = MusicGlyph.Heart,
                description = "Favorite",
                onClick = onFavorite,
                iconSize = 20.dp,
                filled = isFavorite,
            )
            IconTap(MusicGlyph.More, "More", onMore, iconSize = 20.dp)
        }

        /* title, artist, album art, seek line */
        BoxWithConstraints(
            modifier = Modifier
                .weight(1f)
                .fillMaxWidth(),
        ) {
            val artSize = minOf(maxWidth - ArtSideMargin * 2, maxHeight - 190.dp)
                .coerceAtLeast(120.dp)

            Column(
                modifier = Modifier.align(Alignment.Center),
                horizontalAlignment = Alignment.CenterHorizontally,
            ) {
                Text(
                    text = title,
                    color = SoftWhite,
                    fontFamily = SerifFont,
                    fontSize = 26.sp,
                    lineHeight = 32.sp,
                    fontWeight = FontWeight.Normal,
                    textAlign = TextAlign.Center,
                    maxLines = 2,
                    overflow = TextOverflow.Ellipsis,
                    modifier = Modifier.padding(horizontal = SideMargin),
                )
                Spacer(Modifier.height(8.dp))
                Text(
                    text = artist.uppercase(),
                    color = AntiqueGold,
                    fontFamily = SerifFont,
                    fontSize = 11.sp,
                    letterSpacing = 3.sp,
                    textAlign = TextAlign.Center,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis,
                    modifier = Modifier.padding(horizontal = SideMargin),
                )
                Spacer(Modifier.height(6.dp))
                Box(
                    modifier = Modifier
                        .width(30.dp)
                        .height(1.dp)
                        .background(AntiqueGold),
                )
                Spacer(Modifier.height(26.dp))

                AlbumArt(
                    albumArt = albumArt,
                    modifier = Modifier.size(artSize),
                )

                Spacer(Modifier.height(10.dp))
                SeekLine(
                    progress = progress,
                    onSeek = onSeek,
                    modifier = Modifier.width(artSize),
                )
            }
        }

        /* controls: Repeat, Prev, Play/Pause, Next, Shuffle */
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 20.dp),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.SpaceBetween,
        ) {
            IconTap(
                glyph = MusicGlyph.Repeat,
                description = "Repeat",
                onClick = onRepeat,
                iconSize = 22.dp,
                alpha = if (isRepeatOn) 1f else 0.6f,
            )
            IconTap(MusicGlyph.Prev, "Previous", onPrevious, iconSize = 24.dp)
            PlayPauseButton(isPlaying = isPlaying, onClick = onPlayPause)
            IconTap(MusicGlyph.Next, "Next", onNext, iconSize = 24.dp)
            IconTap(
                glyph = MusicGlyph.Shuffle,
                description = "Shuffle",
                onClick = onShuffle,
                iconSize = 22.dp,
                alpha = if (isShuffleOn) 1f else 0.6f,
            )
        }

        /* small folder icon at the bottom */
        Spacer(Modifier.height(14.dp))
        Box(
            modifier = Modifier.fillMaxWidth(),
            contentAlignment = Alignment.Center,
        ) {
            IconTap(MusicGlyph.Folder, "Folder", onFolderClick, iconSize = 20.dp)
        }
        Spacer(Modifier.height(bottomSpace))
    }
}

@Composable
private fun AlbumArt(albumArt: ImageBitmap?, modifier: Modifier = Modifier) {
    Box(
        modifier = modifier
            .aspectRatio(1f)
            .clip(RoundedCornerShape(2.dp))
            .background(
                Brush.linearGradient(listOf(Color(0xFF2B2824), Color(0xFF191816)))
            ),
        contentAlignment = Alignment.Center,
    ) {
        if (albumArt != null) {
            Image(
                bitmap = albumArt,
                contentDescription = "Album art",
                contentScale = ContentScale.Crop,
                modifier = Modifier.fillMaxSize(),
            )
        } else {
            LineIcon(
                glyph = MusicGlyph.Note,
                tint = AntiqueGold.copy(alpha = 0.55f),
                modifier = Modifier.size(56.dp),
            )
        }
    }
}

@Composable
private fun PlayPauseButton(isPlaying: Boolean, onClick: () -> Unit) {
    val interaction = remember { MutableInteractionSource() }
    Box(
        modifier = Modifier
            .size(56.dp)
            .clip(CircleShape)
            .border(1.5.dp, AntiqueGold, CircleShape)
            .semantics { contentDescription = if (isPlaying) "Pause" else "Play" }
            .clickable(
                interactionSource = interaction,
                indication = null,
                role = Role.Button,
                onClick = onClick,
            ),
        contentAlignment = Alignment.Center,
    ) {
        LineIcon(
            glyph = if (isPlaying) MusicGlyph.Pause else MusicGlyph.Play,
            tint = AntiqueGold,
            modifier = Modifier.size(24.dp),
        )
    }
}

@Composable
private fun SeekLine(
    progress: Float,
    onSeek: (Float) -> Unit,
    modifier: Modifier = Modifier,
) {
    val currentOnSeek by rememberUpdatedState(onSeek)

    Canvas(
        modifier = modifier
            .height(28.dp)
            .pointerInput(Unit) {
                detectTapGestures { offset ->
                    currentOnSeek((offset.x / size.width.toFloat()).coerceIn(0f, 1f))
                }
            }
            .pointerInput(Unit) {
                detectHorizontalDragGestures { change, _ ->
                    currentOnSeek((change.position.x / size.width.toFloat()).coerceIn(0f, 1f))
                }
            },
    ) {
        val y = size.height / 2f
        val x = size.width * progress.coerceIn(0f, 1f)

        drawLine(
            color = AntiqueGold.copy(alpha = 0.32f),
            start = Offset(0f, y),
            end = Offset(size.width, y),
            strokeWidth = 1.dp.toPx(),
        )
        drawLine(
            color = AntiqueGold,
            start = Offset(0f, y),
            end = Offset(x, y),
            strokeWidth = 1.5.dp.toPx(),
            cap = StrokeCap.Round,
        )
        drawLine(
            color = AntiqueGold,
            start = Offset(x, y - 6.dp.toPx()),
            end = Offset(x, y + 6.dp.toPx()),
            strokeWidth = 1.5.dp.toPx(),
            cap = StrokeCap.Round,
        )
    }
}

/* ------------------------------------------------------------------ */
/*  View 2: Tracklist                                                  */
/* ------------------------------------------------------------------ */

@Composable
private fun TracklistView(
    folderName: String,
    tracks: List<MusicTrack>,
    currentIndex: Int,
    bottomSpace: Dp,
    onClose: () -> Unit,
    onTrackClick: (Int) -> Unit,
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .background(MatteBlack)
            .statusBarsPadding(),
    ) {
        Box(modifier = Modifier.padding(start = 12.dp, top = 8.dp)) {
            IconTap(MusicGlyph.Up, "Close tracklist", onClose)
        }
        Text(
            text = folderName.uppercase(),
            color = SoftWhite,
            fontFamily = SerifFont,
            fontSize = 20.sp,
            lineHeight = 26.sp,
            letterSpacing = 3.sp,
            maxLines = 2,
            overflow = TextOverflow.Ellipsis,
            modifier = Modifier.padding(
                start = SideMargin,
                end = SideMargin,
                top = 4.dp,
                bottom = 16.dp,
            ),
        )
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .height(1.dp)
                .background(DividerColor),
        )

        LazyColumn(
            modifier = Modifier.fillMaxSize(),
            contentPadding = PaddingValues(bottom = bottomSpace),
        ) {
            itemsIndexed(tracks) { index, track ->
                TrackRow(
                    track = track,
                    active = index == currentIndex,
                    onClick = { onTrackClick(index) },
                )
            }
        }
    }
}

@Composable
private fun TrackRow(
    track: MusicTrack,
    active: Boolean,
    onClick: () -> Unit,
) {
    val interaction = remember { MutableInteractionSource() }

    Column(
        modifier = Modifier
            .fillMaxWidth()
            .clickable(
                interactionSource = interaction,
                indication = null,
                onClick = onClick,
            ),
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = SideMargin, vertical = 14.dp),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Box(
                modifier = Modifier
                    .width(36.dp)
                    .height(22.dp),
                contentAlignment = Alignment.CenterStart,
            ) {
                if (active) {
                    ActiveDot(modifier = Modifier.size(22.dp))
                }
            }
            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = track.title.uppercase(),
                    color = SoftWhite,
                    fontFamily = SerifFont,
                    fontSize = 13.sp,
                    lineHeight = 17.sp,
                    letterSpacing = 2.sp,
                    fontWeight = if (active) FontWeight.Bold else FontWeight.Medium,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis,
                )
                Spacer(Modifier.height(3.dp))
                Text(
                    text = formatTime(track.durationMs),
                    color = DimText,
                    fontFamily = SerifFont,
                    fontSize = 11.sp,
                    letterSpacing = 1.sp,
                )
            }
        }
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .padding(start = SideMargin)
                .height(1.dp)
                .background(DividerColor),
        )
    }
}

@Composable
private fun ActiveDot(modifier: Modifier = Modifier) {
    Canvas(modifier = modifier) {
        val w = size.width
        drawCircle(
            color = AntiqueGold,
            radius = w / 2f - 1.dp.toPx(),
            style = Stroke(width = 1.2.dp.toPx()),
        )
        val triangle = Path().apply {
            moveTo(w * 0.42f, w * 0.30f)
            lineTo(w * 0.70f, w * 0.50f)
            lineTo(w * 0.42f, w * 0.70f)
            close()
        }
        drawPath(path = triangle, color = AntiqueGold)
    }
}

private fun formatTime(ms: Long): String {
    val totalSeconds = (ms / 1000L).coerceAtLeast(0L)
    val minutes = totalSeconds / 60L
    val seconds = totalSeconds % 60L
    return "$minutes:${seconds.toString().padStart(2, '0')}"
}

/* ------------------------------------------------------------------ */
/*  Thin gold line icons (drawn, no icon library needed)               */
/* ------------------------------------------------------------------ */

private enum class MusicGlyph {
    Back, Up, Queue, Heart, More,
    Repeat, Prev, Play, Pause, Next, Shuffle,
    Folder, Note,
}

private fun buildPath(block: Path.() -> Unit): Path = Path().apply(block)

@Composable
private fun IconTap(
    glyph: MusicGlyph,
    description: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    iconSize: Dp = 22.dp,
    alpha: Float = 1f,
    filled: Boolean = false,
) {
    val interaction = remember { MutableInteractionSource() }
    Box(
        modifier = modifier
            .size(44.dp)
            .clip(CircleShape)
            .semantics { contentDescription = description }
            .clickable(
                interactionSource = interaction,
                indication = null,
                role = Role.Button,
                onClick = onClick,
            ),
        contentAlignment = Alignment.Center,
    ) {
        LineIcon(
            glyph = glyph,
            tint = AntiqueGold.copy(alpha = alpha),
            modifier = Modifier.size(iconSize),
            filled = filled,
        )
    }
}

@Composable
private fun LineIcon(
    glyph: MusicGlyph,
    tint: Color,
    modifier: Modifier = Modifier,
    filled: Boolean = false,
) {
    Canvas(modifier = modifier) {
        val k = size.minDimension / 24f
        scale(k, k, pivot = Offset.Zero) {
            val line = Stroke(width = 1.4f, cap = StrokeCap.Round, join = StrokeJoin.Round)

            when (glyph) {
                MusicGlyph.Back -> drawPath(
                    buildPath {
                        moveTo(15f, 4.5f)
                        lineTo(7.5f, 12f)
                        lineTo(15f, 19.5f)
                    },
                    tint,
                    style = line,
                )

                MusicGlyph.Up -> drawPath(
                    buildPath {
                        moveTo(4.5f, 15f)
                        lineTo(12f, 7.5f)
                        lineTo(19.5f, 15f)
                    },
                    tint,
                    style = line,
                )

                MusicGlyph.Queue -> {
                    drawLine(tint, Offset(4f, 7f), Offset(15f, 7f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                    drawLine(tint, Offset(4f, 11.5f), Offset(15f, 11.5f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                    drawLine(tint, Offset(4f, 16f), Offset(10f, 16f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                    drawLine(tint, Offset(17.5f, 13.3f), Offset(17.5f, 19.7f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                    drawLine(tint, Offset(14.3f, 16.5f), Offset(20.7f, 16.5f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                }

                MusicGlyph.Heart -> {
                    val heart = buildPath {
                        moveTo(12f, 20.5f)
                        cubicTo(5f, 15.5f, 3f, 12f, 3f, 8.8f)
                        cubicTo(3f, 6.2f, 5f, 4.5f, 7.3f, 4.5f)
                        cubicTo(9.2f, 4.5f, 11f, 5.6f, 12f, 7.3f)
                        cubicTo(13f, 5.6f, 14.8f, 4.5f, 16.7f, 4.5f)
                        cubicTo(19f, 4.5f, 21f, 6.2f, 21f, 8.8f)
                        cubicTo(21f, 12f, 19f, 15.5f, 12f, 20.5f)
                        close()
                    }
                    if (filled) drawPath(heart, tint)
                    drawPath(heart, tint, style = line)
                }

                MusicGlyph.More -> {
                    drawCircle(tint, radius = 1.6f, center = Offset(12f, 5.5f))
                    drawCircle(tint, radius = 1.6f, center = Offset(12f, 12f))
                    drawCircle(tint, radius = 1.6f, center = Offset(12f, 18.5f))
                }

                MusicGlyph.Repeat -> {
                    drawPath(
                        buildPath {
                            moveTo(5f, 12f)
                            lineTo(5f, 9.5f)
                            quadTo(5f, 7.5f, 7f, 7.5f)
                            lineTo(18.5f, 7.5f)
                            moveTo(16f, 5f)
                            lineTo(18.7f, 7.5f)
                            lineTo(16f, 10f)
                        },
                        tint,
                        style = line,
                    )
                    drawPath(
                        buildPath {
                            moveTo(19f, 12f)
                            lineTo(19f, 14.5f)
                            quadTo(19f, 16.5f, 17f, 16.5f)
                            lineTo(5.5f, 16.5f)
                            moveTo(8f, 14f)
                            lineTo(5.3f, 16.5f)
                            lineTo(8f, 19f)
                        },
                        tint,
                        style = line,
                    )
                }

                MusicGlyph.Prev -> {
                    drawLine(tint, Offset(5.5f, 6f), Offset(5.5f, 18f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                    drawPath(
                        buildPath {
                            moveTo(18.5f, 6f)
                            lineTo(8.5f, 12f)
                            lineTo(18.5f, 18f)
                            close()
                        },
                        tint,
                        style = line,
                    )
                }

                MusicGlyph.Next -> {
                    drawLine(tint, Offset(18.5f, 6f), Offset(18.5f, 18f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                    drawPath(
                        buildPath {
                            moveTo(5.5f, 6f)
                            lineTo(15.5f, 12f)
                            lineTo(5.5f, 18f)
                            close()
                        },
                        tint,
                        style = line,
                    )
                }

                MusicGlyph.Play -> drawPath(
                    buildPath {
                        moveTo(9f, 6.8f)
                        lineTo(18f, 12f)
                        lineTo(9f, 17.2f)
                        close()
                    },
                    tint,
                    style = line,
                )

                MusicGlyph.Pause -> {
                    drawLine(tint, Offset(9.5f, 7f), Offset(9.5f, 17f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                    drawLine(tint, Offset(14.5f, 7f), Offset(14.5f, 17f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                }

                MusicGlyph.Shuffle -> {
                    drawPath(
                        buildPath {
                            moveTo(4f, 17f)
                            lineTo(7f, 17f)
                            cubicTo(11f, 17f, 11.5f, 7f, 16f, 7f)
                            lineTo(19.5f, 7f)
                            moveTo(17f, 4.5f)
                            lineTo(19.5f, 7f)
                            lineTo(17f, 9.5f)
                        },
                        tint,
                        style = line,
                    )
                    drawPath(
                        buildPath {
                            moveTo(4f, 7f)
                            lineTo(7f, 7f)
                            cubicTo(8.8f, 7f, 9.9f, 8.3f, 10.7f, 9.8f)
                            moveTo(13.3f, 14.2f)
                            cubicTo(14.1f, 15.7f, 15.2f, 17f, 17f, 17f)
                            lineTo(19.5f, 17f)
                            moveTo(17f, 14.5f)
                            lineTo(19.5f, 17f)
                            lineTo(17f, 19.5f)
                        },
                        tint,
                        style = line,
                    )
                }

                MusicGlyph.Folder -> drawPath(
                    buildPath {
                        moveTo(3.5f, 18f)
                        lineTo(3.5f, 6.8f)
                        quadTo(3.5f, 5.5f, 4.8f, 5.5f)
                        lineTo(9.4f, 5.5f)
                        lineTo(11.6f, 7.9f)
                        lineTo(19.2f, 7.9f)
                        quadTo(20.5f, 7.9f, 20.5f, 9.2f)
                        lineTo(20.5f, 18f)
                        quadTo(20.5f, 19.3f, 19.2f, 19.3f)
                        lineTo(4.8f, 19.3f)
                        quadTo(3.5f, 19.3f, 3.5f, 18f)
                        close()
                    },
                    tint,
                    style = line,
                )

                MusicGlyph.Note -> {
                    drawCircle(tint, radius = 2.9f, center = Offset(8f, 17.4f), style = line)
                    drawLine(tint, Offset(10.9f, 17.4f), Offset(10.9f, 5f), strokeWidth = 1.4f, cap = StrokeCap.Round)
                    drawPath(
                        buildPath {
                            moveTo(10.9f, 5f)
                            cubicTo(13.6f, 5.8f, 16.6f, 6.6f, 18f, 10f)
                        },
                        tint,
                        style = line,
                    )
                }
            }
        }
    }
}

/* ------------------------------------------------------------------ */
/*  Three-dots sheet: Equalizer + Options                              */
/* ------------------------------------------------------------------ */

private val SheetCrimson = Color(0xFFC8102E)
private val PanelColor = Color(0xFF1B1A17)
private val PanelEdge = Color(0xFF2A2825)

private val BandLabels = listOf("BENCH", "LOW", "MID", "HIGH")

@Composable
private fun Modifier.sheetTap(onClick: () -> Unit): Modifier {
    val interaction = remember { MutableInteractionSource() }
    return this.clickable(
        interactionSource = interaction,
        indication = null,
        onClick = onClick,
    )
}

@Composable
private fun MusicOptionsOverlay(
    controller: MusicPlaybackController,
    onDismiss: () -> Unit,
) {
    var visible by remember { mutableStateOf(false) }
    var page by rememberSaveable { mutableIntStateOf(0) }
    val navInset = WindowInsets.navigationBars.asPaddingValues().calculateBottomPadding()
    val sheetShape = RoundedCornerShape(topStart = 26.dp, topEnd = 26.dp)

    LaunchedEffect(Unit) { visible = true }

    Box(modifier = Modifier.fillMaxSize()) {
        Box(
            modifier = Modifier
                .fillMaxSize()
                .background(Color(0x99000000))
                .sheetTap(onDismiss),
        )

        AnimatedVisibility(
            visible = visible,
            modifier = Modifier.align(Alignment.BottomCenter),
            enter = slideInVertically(initialOffsetY = { it }) + fadeIn(),
        ) {
            Column(
                modifier = Modifier
                    .fillMaxWidth()
                    .fillMaxHeight(0.86f)
                    .clip(sheetShape)
                    .background(MatteBlack)
                    .border(1.dp, PanelEdge, sheetShape)
                    .sheetTap { },
            ) {
                Box(
                    modifier = Modifier
                        .align(Alignment.CenterHorizontally)
                        .padding(top = 10.dp, bottom = 6.dp)
                        .width(40.dp)
                        .height(4.dp)
                        .clip(CircleShape)
                        .background(Color(0x33FFFFFF)),
                )

                Row(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(horizontal = 24.dp, vertical = 6.dp),
                    horizontalArrangement = Arrangement.spacedBy(28.dp),
                ) {
                    SheetTab("EQUALIZER", page == 0) { page = 0 }
                    SheetTab("OPTIONS", page == 1) { page = 1 }
                }

                Box(
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(1.dp)
                        .background(DividerColor),
                )

                Column(
                    modifier = Modifier
                        .weight(1f)
                        .fillMaxWidth()
                        .verticalScroll(rememberScrollState()),
                ) {
                    if (page == 0) {
                        EqualizerPage(controller)
                    } else {
                        OptionsPage(controller)
                    }
                    Spacer(Modifier.height(navInset + 20.dp))
                }
            }
        }
    }
}

@Composable
private fun SheetTab(label: String, selected: Boolean, onClick: () -> Unit) {
    Column(
        modifier = Modifier.sheetTap(onClick),
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Text(
            text = label,
            color = if (selected) AntiqueGold else DimText,
            fontFamily = SerifFont,
            fontSize = 13.sp,
            letterSpacing = 3.sp,
            fontWeight = if (selected) FontWeight.Bold else FontWeight.Medium,
            modifier = Modifier.padding(vertical = 8.dp),
        )
        Box(
            modifier = Modifier
                .width(28.dp)
                .height(1.5.dp)
                .background(if (selected) AntiqueGold else Color.Transparent),
        )
    }
}

/* ------------------------------------------------------------------ */
/*  Equalizer page                                                     */
/* ------------------------------------------------------------------ */

@Composable
private fun EqualizerPage(controller: MusicPlaybackController) {
    val enabled = controller.eqEnabled

    Column(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = 20.dp, vertical = 16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Row(
            modifier = Modifier.fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.SpaceBetween,
        ) {
            Text(
                text = "Equalizer",
                color = SoftWhite,
                fontFamily = SerifFont,
                fontSize = 22.sp,
            )
            EqSwitch(checked = enabled, onChange = { controller.setEqEnabled(it) })
        }

        Spacer(Modifier.height(16.dp))

        Row(
            modifier = Modifier
                .fillMaxWidth()
                .alpha(if (enabled) 1f else 0.4f),
            horizontalArrangement = Arrangement.SpaceEvenly,
        ) {
            RotaryDial(
                label = "BASS",
                value = controller.bass,
                enabled = enabled,
                onChange = { controller.setBass(it) },
            )
            RotaryDial(
                label = "SATURATION",
                value = controller.saturation,
                enabled = enabled,
                onChange = { controller.setSaturation(it) },
            )
        }

        Spacer(Modifier.height(18.dp))

        val panelShape = RoundedCornerShape(22.dp)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .alpha(if (enabled) 1f else 0.4f)
                .clip(panelShape)
                .background(PanelColor)
                .border(1.dp, PanelEdge, panelShape)
                .padding(horizontal = 8.dp, vertical = 14.dp),
            horizontalArrangement = Arrangement.SpaceEvenly,
        ) {
            BandLabels.forEachIndexed { index, label ->
                val level = controller.bandLevels[index]
                Column(horizontalAlignment = Alignment.CenterHorizontally) {
                    Text(
                        text = String.format(Locale.US, "%+.1f", level * controller.eqMaxDb),
                        color = AntiqueGold,
                        fontSize = 10.sp,
                        letterSpacing = 0.5.sp,
                    )
                    Spacer(Modifier.height(6.dp))
                    CapsuleSlider(
                        level = level,
                        enabled = enabled,
                        onChange = { controller.setBandLevel(index, it) },
                    )
                    Spacer(Modifier.height(8.dp))
                    Text(
                        text = label,
                        color = DimText,
                        fontSize = 10.sp,
                        letterSpacing = 1.5.sp,
                        fontWeight = FontWeight.SemiBold,
                    )
                }
            }
        }

        Spacer(Modifier.height(22.dp))

        PresetPillBar(
            selected = controller.preset,
            onSelect = { controller.applyPreset(it) },
        )
    }
}

@Composable
private fun EqSwitch(checked: Boolean, onChange: (Boolean) -> Unit) {
    val thumbOffset by animateDpAsState(
        targetValue = if (checked) 26.dp else 3.dp,
        label = "eqSwitch",
    )

    Box(
        modifier = Modifier
            .width(54.dp)
            .height(30.dp)
            .clip(CircleShape)
            .background(Color(0xFF0E0D0B))
            .border(1.dp, if (checked) AntiqueGold.copy(alpha = 0.6f) else PanelEdge, CircleShape)
            .semantics { contentDescription = "Equalizer on or off" }
            .sheetTap { onChange(!checked) },
    ) {
        Box(
            modifier = Modifier
                .offset(x = thumbOffset, y = 3.dp)
                .size(22.dp)
                .clip(CircleShape)
                .background(if (checked) AntiqueGold else Color(0xFF4A4741)),
        )
    }
}

/* ---------------- rotary dial ---------------- */

/** Angle of the pointer measured from the top, clockwise, mapped to 0f..1f over a 270 degree arc. */
private fun dialValue(position: Offset, width: Int, height: Int): Float? {
    val dx = position.x - width / 2f
    val dy = position.y - height / 2f
    val degrees = Math.toDegrees(atan2(dx.toDouble(), -dy.toDouble()))
    if (abs(degrees) > 150.0) return null
    val clamped = degrees.coerceIn(-135.0, 135.0)
    return ((clamped + 135.0) / 270.0).toFloat()
}

@Composable
private fun RotaryDial(
    label: String,
    value: Float,
    enabled: Boolean,
    onChange: (Float) -> Unit,
) {
    val currentOnChange by rememberUpdatedState(onChange)

    Box(
        modifier = Modifier
            .size(136.dp)
            .pointerInput(enabled) {
                if (enabled) {
                    detectDragGestures(
                        onDragStart = { offset ->
                            dialValue(offset, size.width, size.height)?.let { currentOnChange(it) }
                        },
                        onDrag = { change, _ ->
                            change.consume()
                            dialValue(change.position, size.width, size.height)
                                ?.let { currentOnChange(it) }
                        },
                    )
                }
            }
            .pointerInput(enabled) {
                if (enabled) {
                    detectTapGestures { offset ->
                        dialValue(offset, size.width, size.height)?.let { currentOnChange(it) }
                    }
                }
            },
        contentAlignment = Alignment.Center,
    ) {
        Canvas(modifier = Modifier.fillMaxSize()) {
            val outerRadius = size.minDimension / 2f
            val tickCount = 44
            val sweep = 270f
            val tickInner = outerRadius - 10.dp.toPx()
            val tickOuter = outerRadius - 3.dp.toPx()

            for (i in 0..tickCount) {
                val fraction = i / tickCount.toFloat()
                val angle = Math.toRadians((135f + sweep * fraction).toDouble())
                val active = fraction <= value && value > 0f
                val color = if (active) lerp(AntiqueGold, SheetCrimson, fraction) else Color(0x33FFFFFF)
                val cosA = cos(angle).toFloat()
                val sinA = sin(angle).toFloat()
                drawLine(
                    color = color,
                    start = Offset(center.x + cosA * tickInner, center.y + sinA * tickInner),
                    end = Offset(center.x + cosA * tickOuter, center.y + sinA * tickOuter),
                    strokeWidth = 2.dp.toPx(),
                    cap = StrokeCap.Round,
                )
            }

            // matte metal disc
            val discRadius = outerRadius - 18.dp.toPx()
            drawCircle(
                brush = Brush.verticalGradient(
                    colors = listOf(Color(0xFF34322D), Color(0xFF151411)),
                    startY = center.y - discRadius,
                    endY = center.y + discRadius,
                ),
                radius = discRadius,
                center = center,
            )
            drawCircle(
                color = Color(0x26FFFFFF),
                radius = discRadius,
                center = center,
                style = Stroke(width = 1.dp.toPx()),
            )

            // pointer
            val pointerAngle = Math.toRadians((135f + sweep * value).toDouble())
            val pCos = cos(pointerAngle).toFloat()
            val pSin = sin(pointerAngle).toFloat()
            drawLine(
                color = AntiqueGold,
                start = Offset(center.x + pCos * discRadius * 0.62f, center.y + pSin * discRadius * 0.62f),
                end = Offset(center.x + pCos * discRadius * 0.9f, center.y + pSin * discRadius * 0.9f),
                strokeWidth = 3.dp.toPx(),
                cap = StrokeCap.Round,
            )
        }

        Column(horizontalAlignment = Alignment.CenterHorizontally) {
            Text(
                text = "${(value * 100f).roundToInt()}%",
                color = SoftWhite,
                fontFamily = SerifFont,
                fontSize = 20.sp,
                fontWeight = FontWeight.Bold,
            )
            Text(
                text = label,
                color = DimText,
                fontSize = 8.sp,
                letterSpacing = 1.2.sp,
                fontWeight = FontWeight.SemiBold,
            )
        }
    }
}

/* ---------------- vertical capsule slider ---------------- */

private fun sliderLevel(y: Float, height: Float, padding: Float): Float {
    val usable = (height - padding * 2f).coerceAtLeast(1f)
    val level = (1f - 2f * ((y - padding) / usable)).coerceIn(-1f, 1f)
    return if (abs(level) < 0.04f) 0f else level
}

@Composable
private fun CapsuleSlider(
    level: Float,
    enabled: Boolean,
    onChange: (Float) -> Unit,
    modifier: Modifier = Modifier,
) {
    val currentOnChange by rememberUpdatedState(onChange)

    Canvas(
        modifier = modifier
            .width(44.dp)
            .height(168.dp)
            .pointerInput(enabled) {
                if (enabled) {
                    detectVerticalDragGestures(
                        onDragStart = { offset ->
                            currentOnChange(sliderLevel(offset.y, size.height.toFloat(), 14.dp.toPx()))
                        },
                        onVerticalDrag = { change, _ ->
                            change.consume()
                            currentOnChange(
                                sliderLevel(change.position.y, size.height.toFloat(), 14.dp.toPx())
                            )
                        },
                    )
                }
            }
            .pointerInput(enabled) {
                if (enabled) {
                    detectTapGestures { offset ->
                        currentOnChange(sliderLevel(offset.y, size.height.toFloat(), 14.dp.toPx()))
                    }
                }
            },
    ) {
        val cx = size.width / 2f
        val pad = 14.dp.toPx()
        val top = pad
        val bottom = size.height - pad
        val mid = (top + bottom) / 2f
        val trackWidth = 12.dp.toPx()

        // scale marks on the left
        for (i in 0..8) {
            val y = top + (bottom - top) * i / 8f
            drawLine(
                color = Color(0x33FFFFFF),
                start = Offset(cx - trackWidth / 2f - 9.dp.toPx(), y),
                end = Offset(cx - trackWidth / 2f - 4.dp.toPx(), y),
                strokeWidth = 1.dp.toPx(),
            )
        }

        // recessed capsule
        drawRoundRect(
            brush = Brush.horizontalGradient(
                colors = listOf(Color(0xFF0A0908), Color(0xFF211F1B)),
                startX = cx - trackWidth / 2f,
                endX = cx + trackWidth / 2f,
            ),
            topLeft = Offset(cx - trackWidth / 2f, top - 6.dp.toPx()),
            size = Size(trackWidth, bottom - top + 12.dp.toPx()),
            cornerRadius = CornerRadius(trackWidth / 2f),
        )

        // fill from the centre line to the thumb
        val thumbY = mid - level * (mid - top)
        val fillWidth = 5.dp.toPx()
        drawRoundRect(
            color = if (level >= 0f) SheetCrimson else AntiqueGold.copy(alpha = 0.8f),
            topLeft = Offset(cx - fillWidth / 2f, min(thumbY, mid)),
            size = Size(fillWidth, abs(thumbY - mid)),
            cornerRadius = CornerRadius(fillWidth / 2f),
        )

        // centre line
        drawLine(
            color = AntiqueGold.copy(alpha = 0.55f),
            start = Offset(cx - trackWidth / 2f - 2.dp.toPx(), mid),
            end = Offset(cx + trackWidth / 2f + 2.dp.toPx(), mid),
            strokeWidth = 1.dp.toPx(),
        )

        // metal thumb
        val thumbWidth = 32.dp.toPx()
        val thumbHeight = 20.dp.toPx()
        val thumbTopLeft = Offset(cx - thumbWidth / 2f, thumbY - thumbHeight / 2f)
        drawRoundRect(
            brush = Brush.verticalGradient(
                colors = listOf(Color(0xFF5A574F), Color(0xFF2B2926)),
                startY = thumbY - thumbHeight / 2f,
                endY = thumbY + thumbHeight / 2f,
            ),
            topLeft = thumbTopLeft,
            size = Size(thumbWidth, thumbHeight),
            cornerRadius = CornerRadius(7.dp.toPx()),
        )
        drawRoundRect(
            color = AntiqueGold.copy(alpha = 0.35f),
            topLeft = thumbTopLeft,
            size = Size(thumbWidth, thumbHeight),
            cornerRadius = CornerRadius(7.dp.toPx()),
            style = Stroke(width = 1.dp.toPx()),
        )
        drawLine(
            color = AntiqueGold,
            start = Offset(cx - 6.dp.toPx(), thumbY),
            end = Offset(cx + 6.dp.toPx(), thumbY),
            strokeWidth = 1.5.dp.toPx(),
            cap = StrokeCap.Round,
        )
    }
}

/* ---------------- floating pill preset bar ---------------- */

@Composable
private fun PresetPillBar(
    selected: EqPreset?,
    onSelect: (EqPreset) -> Unit,
    modifier: Modifier = Modifier,
) {
    val presets = EqPreset.entries
    var lastIndex by remember { mutableIntStateOf(0) }
    if (selected != null) lastIndex = selected.ordinal

    val position by animateFloatAsState(
        targetValue = lastIndex.toFloat(),
        animationSpec = spring(dampingRatio = 0.72f, stiffness = Spring.StiffnessMediumLow),
        label = "presetPosition",
    )
    val traceAlpha = if (selected != null) 1f else 0.35f

    BoxWithConstraints(
        modifier = modifier
            .fillMaxWidth()
            .height(72.dp),
    ) {
        val sidePadding = 10.dp
        val barHeight = 64.dp
        val tabWidth = (maxWidth - sidePadding * 2) / presets.size

        // dark lip under the bar, gives the thickness
        Box(
            modifier = Modifier
                .align(Alignment.TopStart)
                .offset(y = 6.dp)
                .fillMaxWidth()
                .height(barHeight)
                .clip(CircleShape)
                .background(Color(0xFF0A0A09)),
        )

        Box(
            modifier = Modifier
                .align(Alignment.TopStart)
                .fillMaxWidth()
                .height(barHeight)
                .clip(CircleShape)
                .background(
                    Brush.verticalGradient(listOf(Color(0xFF282723), Color(0xFF151410)))
                )
                .border(1.dp, Color(0x14FFFFFF), CircleShape),
        ) {
            // curved neon trace that follows the active preset
            Canvas(modifier = Modifier.fillMaxSize()) {
                val w = size.width
                val h = size.height
                val tab = tabWidth.toPx()
                val cx = (sidePadding + tabWidth * (position + 0.5f)).toPx()

                val low = h - 8.dp.toPx()
                val high = 6.dp.toPx()
                val half = tab / 2f - 4.dp.toPx()
                val ramp = 22.dp.toPx()

                val leftFoot = cx - half - ramp
                val leftTop = cx - half + 6.dp.toPx()
                val rightTop = cx + half - 6.dp.toPx()
                val rightRamp = minOf(ramp, w - 12.dp.toPx() - (cx + half)).coerceAtLeast(8.dp.toPx())
                val rightFoot = cx + half + rightRamp
                val startX = 14.dp.toPx()
                val endX = maxOf(rightFoot, w - 26.dp.toPx())

                drawCircle(
                    brush = Brush.radialGradient(
                        colors = listOf(
                            SheetCrimson.copy(alpha = 0.22f * traceAlpha),
                            SheetCrimson.copy(alpha = 0f),
                        ),
                        center = Offset(cx, h * 0.55f),
                        radius = 40.dp.toPx(),
                    ),
                    radius = 40.dp.toPx(),
                    center = Offset(cx, h * 0.55f),
                )

                val trace = Path().apply {
                    moveTo(startX, low)
                    lineTo(leftFoot, low)
                    cubicTo(
                        leftFoot + ramp * 0.55f, low,
                        leftTop - ramp * 0.55f, high,
                        leftTop, high,
                    )
                    lineTo(rightTop, high)
                    cubicTo(
                        rightTop + rightRamp * 0.55f, high,
                        rightFoot - rightRamp * 0.55f, low,
                        rightFoot, low,
                    )
                    lineTo(endX, low)
                }

                val s1 = ((cx - tab * 1.2f) / w).coerceIn(0.02f, 0.9f)
                val s2 = (cx / w).coerceIn(s1 + 0.01f, 0.97f)
                val s3 = ((cx + tab * 1.2f) / w).coerceIn(s2 + 0.01f, 0.99f)

                val crisp = Brush.horizontalGradient(
                    colorStops = arrayOf(
                        0f to SheetCrimson.copy(alpha = 0f),
                        s1 to SheetCrimson.copy(alpha = traceAlpha),
                        s2 to AntiqueGold.copy(alpha = traceAlpha),
                        s3 to SheetCrimson.copy(alpha = traceAlpha),
                        1f to SheetCrimson.copy(alpha = 0.3f * traceAlpha),
                    ),
                    startX = 0f,
                    endX = w,
                )

                drawPath(
                    path = trace,
                    color = SheetCrimson.copy(alpha = 0.16f * traceAlpha),
                    style = Stroke(width = 9.dp.toPx(), cap = StrokeCap.Round, join = StrokeJoin.Round),
                )
                drawPath(
                    path = trace,
                    color = SheetCrimson.copy(alpha = 0.3f * traceAlpha),
                    style = Stroke(width = 5.dp.toPx(), cap = StrokeCap.Round, join = StrokeJoin.Round),
                )
                drawPath(
                    path = trace,
                    brush = crisp,
                    style = Stroke(width = 2.dp.toPx(), cap = StrokeCap.Round, join = StrokeJoin.Round),
                )
            }

            Row(
                modifier = Modifier
                    .padding(horizontal = sidePadding)
                    .fillMaxHeight(),
            ) {
                presets.forEach { entry ->
                    PresetTab(
                        label = entry.label,
                        active = selected == entry,
                        modifier = Modifier
                            .width(tabWidth)
                            .fillMaxHeight(),
                        onClick = { onSelect(entry) },
                    )
                }
            }
        }
    }
}

@Composable
private fun PresetTab(
    label: String,
    active: Boolean,
    modifier: Modifier,
    onClick: () -> Unit,
) {
    Column(
        modifier = modifier.sheetTap(onClick),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {
        Text(
            text = label,
            color = if (active) AntiqueGold else DimText,
            fontFamily = SerifFont,
            fontSize = 11.sp,
            letterSpacing = 2.sp,
            fontWeight = if (active) FontWeight.Bold else FontWeight.Medium,
            maxLines = 1,
            softWrap = false,
        )
        Spacer(Modifier.height(5.dp))
        Box(
            modifier = Modifier
                .size(4.dp)
                .clip(CircleShape)
                .background(if (active) SheetCrimson else Color.Transparent),
        )
    }
}

/* ------------------------------------------------------------------ */
/*  Options page                                                       */
/* ------------------------------------------------------------------ */

private val SpeedChoices = listOf(
    "0.8x" to 0.8f,
    "0.9x" to 0.9f,
    "1.0x" to 1.0f,
    "1.1x" to 1.1f,
    "1.25x" to 1.25f,
    "1.5x" to 1.5f,
)

private val SleepChoices = listOf(
    "15m" to 15,
    "30m" to 30,
    "60m" to 60,
    "Off" to 0,
)

@Composable
private fun OptionsPage(controller: MusicPlaybackController) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = 20.dp, vertical = 16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        OptionCard(
            title = "Sleep Timer",
            trailing = if (controller.sleepMinutes > 0) {
                formatCountdown(controller.sleepRemainingMs)
            } else {
                "Off"
            },
        ) {
            ChipRow(
                options = SleepChoices,
                isSelected = { controller.sleepMinutes == it },
                onSelect = { controller.setSleepTimer(it) },
            )
            Text(
                text = "The volume fades out over the last 10 seconds, then playback pauses.",
                color = DimText,
                fontSize = 11.sp,
                lineHeight = 15.sp,
            )
        }

        OptionCard(
            title = "Playback Speed",
            trailing = String.format(Locale.US, "%.2fx", controller.speed).replace(".00x", ".0x"),
        ) {
            ChipRow(
                options = SpeedChoices,
                isSelected = { abs(controller.speed - it) < 0.01f },
                onSelect = { controller.setSpeed(it) },
            )
        }

        RenameCard(controller)

        AudioInfoCard(controller)
    }
}

private fun formatCountdown(ms: Long): String {
    val totalSeconds = (ms / 1000L).coerceAtLeast(0L)
    val minutes = totalSeconds / 60L
    val seconds = totalSeconds % 60L
    return "$minutes:${seconds.toString().padStart(2, '0')}"
}

@Composable
private fun OptionCard(
    title: String,
    trailing: String? = null,
    content: @Composable ColumnScope.() -> Unit,
) {
    val shape = RoundedCornerShape(18.dp)

    Column(
        modifier = Modifier
            .fillMaxWidth()
            .clip(shape)
            .background(PanelColor)
            .border(1.dp, PanelEdge, shape)
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        Row(
            modifier = Modifier.fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.SpaceBetween,
        ) {
            Text(
                text = title,
                color = SoftWhite,
                fontFamily = SerifFont,
                fontSize = 15.sp,
            )
            if (trailing != null) {
                Text(
                    text = trailing,
                    color = AntiqueGold,
                    fontSize = 12.sp,
                    fontWeight = FontWeight.SemiBold,
                )
            }
        }
        content()
    }
}

@Composable
private fun <T> ChipRow(
    options: List<Pair<String, T>>,
    isSelected: (T) -> Boolean,
    onSelect: (T) -> Unit,
) {
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.spacedBy(6.dp),
    ) {
        options.forEach { (label, value) ->
            val selected = isSelected(value)
            Box(
                modifier = Modifier
                    .weight(1f)
                    .clip(CircleShape)
                    .background(if (selected) SheetCrimson else Color(0x14FFFFFF))
                    .sheetTap { onSelect(value) }
                    .padding(vertical = 9.dp),
                contentAlignment = Alignment.Center,
            ) {
                Text(
                    text = label,
                    color = Color.White,
                    fontSize = 11.sp,
                    fontWeight = FontWeight.SemiBold,
                    maxLines = 1,
                )
            }
        }
    }
}

@Composable
private fun RowScope.SheetButton(label: String, filled: Boolean, onClick: () -> Unit) {
    Box(
        modifier = Modifier
            .weight(1f)
            .clip(CircleShape)
            .background(if (filled) SheetCrimson else Color(0x14FFFFFF))
            .sheetTap(onClick)
            .padding(vertical = 10.dp),
        contentAlignment = Alignment.Center,
    ) {
        Text(
            text = label,
            color = Color.White,
            fontSize = 12.sp,
            fontWeight = FontWeight.SemiBold,
            maxLines = 1,
        )
    }
}

@Composable
private fun RenameCard(controller: MusicPlaybackController) {
    val track = controller.currentTrack
    var editing by rememberSaveable { mutableStateOf(false) }
    var text by remember(track) {
        mutableStateOf(track?.let { controller.displayTitle(it) } ?: "")
    }

    OptionCard(title = "Rename Track") {
        if (!editing) {
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .sheetTap { editing = true },
                verticalAlignment = Alignment.CenterVertically,
            ) {
                Text(
                    text = track?.let { controller.displayTitle(it) } ?: "-",
                    color = SoftWhite,
                    fontSize = 13.sp,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis,
                    modifier = Modifier.weight(1f),
                )
                Spacer(Modifier.width(12.dp))
                Text(
                    text = "EDIT",
                    color = AntiqueGold,
                    fontSize = 11.sp,
                    letterSpacing = 2.sp,
                    fontWeight = FontWeight.SemiBold,
                )
            }
        } else {
            val fieldShape = RoundedCornerShape(12.dp)
            Box(
                modifier = Modifier
                    .fillMaxWidth()
                    .clip(fieldShape)
                    .background(Color(0xFF0E0D0B))
                    .border(1.dp, PanelEdge, fieldShape)
                    .padding(horizontal = 14.dp, vertical = 12.dp),
            ) {
                BasicTextField(
                    value = text,
                    onValueChange = { text = it },
                    singleLine = true,
                    textStyle = TextStyle(color = SoftWhite, fontSize = 14.sp),
                    cursorBrush = SolidColor(AntiqueGold),
                    modifier = Modifier.fillMaxWidth(),
                )
            }
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.spacedBy(8.dp),
            ) {
                SheetButton("Save", true) {
                    controller.renameCurrent(text)
                    editing = false
                }
                SheetButton("Reset", false) {
                    controller.renameCurrent("")
                    text = track?.title ?: ""
                    editing = false
                }
                SheetButton("Cancel", false) {
                    text = track?.let { controller.displayTitle(it) } ?: ""
                    editing = false
                }
            }
        }
    }
}

@Composable
private fun AudioInfoCard(controller: MusicPlaybackController) {
    val track = controller.currentTrack
    var expanded by rememberSaveable { mutableStateOf(false) }

    val info by produceState<AudioInfo?>(null, track, expanded) {
        value = if (expanded && track != null) controller.loadAudioInfo(track) else null
    }

    OptionCard(title = "Audio Info") {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .sheetTap { expanded = !expanded },
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Text(
                text = "Bitrate, format and folder path",
                color = SoftWhite,
                fontSize = 13.sp,
                modifier = Modifier.weight(1f),
            )
            Text(
                text = if (expanded) "HIDE" else "SHOW",
                color = AntiqueGold,
                fontSize = 11.sp,
                letterSpacing = 2.sp,
                fontWeight = FontWeight.SemiBold,
            )
        }

        if (expanded) {
            val data = info
            if (data == null) {
                Text(text = "Reading file...", color = DimText, fontSize = 12.sp)
            } else {
                InfoLine("Bitrate", data.bitrateKbps?.let { "$it kbps" } ?: "Unknown")
                InfoLine("Format", data.format)
                InfoLine("Folder path", data.folderPath)
            }
        }
    }
}

@Composable
private fun InfoLine(label: String, value: String) {
    Column {
        Text(
            text = label.uppercase(),
            color = DimText,
            fontSize = 10.sp,
            letterSpacing = 1.5.sp,
            fontWeight = FontWeight.SemiBold,
        )
        Spacer(Modifier.height(2.dp))
        Text(
            text = value,
            color = SoftWhite,
            fontSize = 13.sp,
            lineHeight = 17.sp,
        )
    }
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/PermissionScreen.kt

```kotlin
package com.xeno.mediaplayer

import android.os.Build
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.statusBarsPadding
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

private val GateCrimson = Color(0xFFC8102E)

/** Shown until the app may read the phone's media. */
@Composable
fun PermissionScreen(
    onAllowAllFiles: () -> Unit,
    onAllowMedia: () -> Unit,
    modifier: Modifier = Modifier,
) {
    val allFilesAvailable = Build.VERSION.SDK_INT >= 30

    Column(
        modifier = modifier
            .fillMaxSize()
            .background(Color.Black)
            .statusBarsPadding()
            .padding(horizontal = 28.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {
        Text(
            text = "Allow access",
            color = Color(0xFFF5F5F7),
            fontSize = 28.sp,
            fontWeight = FontWeight.ExtraBold,
        )
        Spacer(Modifier.height(12.dp))
        Text(
            text = "XENO needs to see your files to find every video and song on this phone, " +
                "including the WhatsApp, Telegram and TikTok folders. Everything stays on your device.",
            color = Color(0xFF8E8E93),
            fontSize = 14.sp,
            lineHeight = 20.sp,
            textAlign = TextAlign.Center,
        )
        Spacer(Modifier.height(28.dp))

        if (allFilesAvailable) {
            GateButton(
                label = "Allow all files access (full deep scan)",
                filled = true,
                onClick = onAllowAllFiles,
            )
            Spacer(Modifier.height(12.dp))
            GateButton(
                label = "Allow media access only",
                filled = false,
                onClick = onAllowMedia,
            )
        } else {
            GateButton(
                label = "Allow access",
                filled = true,
                onClick = onAllowMedia,
            )
        }
    }
}

@Composable
private fun GateButton(label: String, filled: Boolean, onClick: () -> Unit) {
    val interaction = remember { MutableInteractionSource() }

    Box(
        modifier = Modifier
            .fillMaxWidth()
            .clip(CircleShape)
            .background(if (filled) GateCrimson else Color.Transparent)
            .border(1.5.dp, GateCrimson, CircleShape)
            .clickable(
                interactionSource = interaction,
                indication = null,
                onClick = onClick,
            )
            .padding(vertical = 14.dp),
        contentAlignment = Alignment.Center,
    ) {
        Text(
            text = label,
            color = Color.White,
            fontSize = 14.sp,
            fontWeight = FontWeight.SemiBold,
            textAlign = TextAlign.Center,
        )
    }
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/TabScreens.kt

```kotlin
package com.xeno.mediaplayer

import androidx.compose.foundation.Canvas
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.RowScope
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.WindowInsets
import androidx.compose.foundation.layout.aspectRatio
import androidx.compose.foundation.layout.asPaddingValues
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.navigationBars
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.statusBars
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.Path
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.StrokeJoin
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.drawscope.scale
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

/* ------------------------------------------------------------------ */
/*  Colors                                                             */
/* ------------------------------------------------------------------ */

private val TabBackground = Color(0xFF000000)
private val TabSurface = Color(0xFF1B1B1E)
private val TabWhite = Color(0xFFF5F5F7)
private val TabGrey = Color(0xFF8E8E93)
private val TabCrimson = Color(0xFFC8102E)

/* ------------------------------------------------------------------ */
/*  Videos                                                             */
/* ------------------------------------------------------------------ */

@Composable
fun VideosScreen(
    modifier: Modifier = Modifier,
    items: List<MediaCardItem> = DemoRecentVideos,
    onItemClick: (MediaCardItem) -> Unit = {},
) {
    MediaListScreen(
        title = "Videos",
        items = items,
        isVideo = true,
        modifier = modifier,
        onItemClick = onItemClick,
    )
}

/* ------------------------------------------------------------------ */
/*  Music                                                              */
/* ------------------------------------------------------------------ */

@Composable
fun MusicScreen(
    modifier: Modifier = Modifier,
    items: List<MediaCardItem> = DemoRecentMusic,
    onItemClick: (MediaCardItem) -> Unit = {},
) {
    MediaListScreen(
        title = "Music",
        items = items,
        isVideo = false,
        modifier = modifier,
        onItemClick = onItemClick,
    )
}

@Composable
private fun MediaListScreen(
    title: String,
    items: List<MediaCardItem>,
    isVideo: Boolean,
    modifier: Modifier,
    onItemClick: (MediaCardItem) -> Unit,
) {
    val topInset = WindowInsets.statusBars.asPaddingValues().calculateTopPadding()
    val bottomInset = WindowInsets.navigationBars.asPaddingValues().calculateBottomPadding()

    LazyColumn(
        modifier = modifier
            .fillMaxSize()
            .background(TabBackground),
        contentPadding = PaddingValues(
            start = 16.dp,
            end = 16.dp,
            top = topInset + 18.dp,
            // keeps the last row clear of the floating pill bar
            bottom = PillNavHeight + bottomInset + 48.dp,
        ),
        verticalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        item {
            Text(
                text = title,
                color = TabWhite,
                fontSize = 28.sp,
                fontWeight = FontWeight.ExtraBold,
                modifier = Modifier.padding(bottom = 4.dp),
            )
        }

        if (items.isEmpty()) {
            item {
                Text(
                    text = "Nothing here yet",
                    color = TabGrey,
                    fontSize = 14.sp,
                    textAlign = TextAlign.Center,
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(top = 48.dp),
                )
            }
        } else {
            items(items) { entry ->
                MediaRow(
                    item = entry,
                    isVideo = isVideo,
                    onClick = { onItemClick(entry) },
                )
            }
        }
    }
}

@Composable
private fun MediaRow(
    item: MediaCardItem,
    isVideo: Boolean,
    onClick: () -> Unit,
) {
    val interaction = remember { MutableInteractionSource() }

    Row(
        modifier = Modifier
            .fillMaxWidth()
            .clip(RoundedCornerShape(14.dp))
            .background(TabSurface)
            .clickable(
                interactionSource = interaction,
                indication = null,
                onClick = onClick,
            )
            .padding(10.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Box(
            modifier = Modifier
                .width(if (isVideo) 124.dp else 56.dp)
                .aspectRatio(if (isVideo) 16f / 10f else 1f)
                .clip(RoundedCornerShape(10.dp))
                .background(Brush.linearGradient(item.gradient)),
            contentAlignment = Alignment.Center,
        ) {
            if (item.thumbnail != null) {
                Image(
                    bitmap = item.thumbnail,
                    contentDescription = item.title,
                    contentScale = ContentScale.Crop,
                    modifier = Modifier.fillMaxSize(),
                )
            } else {
                ThumbGlyph(
                    isVideo = isVideo,
                    modifier = Modifier.size(if (isVideo) 30.dp else 26.dp),
                )
            }
        }

        Spacer(Modifier.width(12.dp))

        Column(modifier = Modifier.weight(1f)) {
            Text(
                text = item.title,
                color = TabWhite,
                fontSize = 14.sp,
                lineHeight = 18.sp,
                fontWeight = FontWeight.Bold,
                maxLines = 1,
                overflow = TextOverflow.Ellipsis,
            )
            Spacer(Modifier.height(2.dp))
            Text(
                text = item.subtitle,
                color = TabGrey,
                fontSize = 12.sp,
                lineHeight = 15.sp,
                maxLines = 1,
                overflow = TextOverflow.Ellipsis,
            )
        }
    }
}

@Composable
private fun ThumbGlyph(isVideo: Boolean, modifier: Modifier = Modifier) {
    Canvas(modifier = modifier) {
        val w = size.width
        drawCircle(color = Color.White.copy(alpha = 0.16f))

        if (isVideo) {
            val triangle = Path().apply {
                moveTo(w * 0.41f, w * 0.30f)
                lineTo(w * 0.71f, w * 0.50f)
                lineTo(w * 0.41f, w * 0.70f)
                close()
            }
            drawPath(path = triangle, color = Color.White.copy(alpha = 0.92f))
        } else {
            val k = w / 24f * 0.7f
            val tint = Color.White.copy(alpha = 0.92f)
            scale(k, k, pivot = Offset.Zero) {
                // shift the note into the middle of the circle
                val dx = 3.6f
                val dy = 3.6f
                drawCircle(color = tint, radius = 2.9f, center = Offset(8f + dx, 17.4f + dy))
                drawLine(
                    color = tint,
                    start = Offset(10.9f + dx, 17.4f + dy),
                    end = Offset(10.9f + dx, 5f + dy),
                    strokeWidth = 2.2f,
                    cap = StrokeCap.Round,
                )
                val flag = Path().apply {
                    moveTo(10.9f + dx, 5f + dy)
                    cubicTo(13.6f + dx, 5.8f + dy, 16.6f + dx, 6.6f + dy, 18f + dx, 10f + dy)
                }
                drawPath(
                    path = flag,
                    color = tint,
                    style = Stroke(width = 2.2f, cap = StrokeCap.Round, join = StrokeJoin.Round),
                )
            }
        }
    }
}

/* ------------------------------------------------------------------ */
/*  Settings                                                           */
/* ------------------------------------------------------------------ */

/**
 * @param styleOverride null means Auto (White in light theme, Matte Black in dark theme)
 */
@Composable
fun SettingsScreen(
    styleOverride: PillStyle?,
    onStyleChange: (PillStyle?) -> Unit,
    modifier: Modifier = Modifier,
    scanSummary: String = "",
    isScanning: Boolean = false,
    deepScanGranted: Boolean = true,
    onAllowAllFiles: () -> Unit = {},
    onRescan: () -> Unit = {},
) {
    val topInset = WindowInsets.statusBars.asPaddingValues().calculateTopPadding()
    val bottomInset = WindowInsets.navigationBars.asPaddingValues().calculateBottomPadding()

    val options: List<Pair<String, PillStyle?>> = listOf(
        "Auto" to null,
        "White" to PillStyle.White,
        "Crimson" to PillStyle.Crimson,
        "Black" to PillStyle.Black,
    )

    Column(
        modifier = modifier
            .fillMaxSize()
            .background(TabBackground)
            .verticalScroll(rememberScrollState())
            .padding(
                start = 16.dp,
                end = 16.dp,
                top = topInset + 18.dp,
                bottom = PillNavHeight + bottomInset + 48.dp,
            ),
        verticalArrangement = Arrangement.spacedBy(14.dp),
    ) {
        Text(
            text = "Settings",
            color = TabWhite,
            fontSize = 28.sp,
            fontWeight = FontWeight.ExtraBold,
        )

        Column(
            modifier = Modifier
                .fillMaxWidth()
                .clip(RoundedCornerShape(16.dp))
                .background(TabSurface)
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp),
        ) {
            Text(
                text = "Navigation bar style",
                color = TabWhite,
                fontSize = 15.sp,
                fontWeight = FontWeight.Bold,
            )
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.spacedBy(8.dp),
            ) {
                options.forEach { (label, value) ->
                    StyleChip(
                        label = label,
                        selected = styleOverride == value,
                        onClick = { onStyleChange(value) },
                    )
                }
            }
            Text(
                text = "Auto uses the White bar in light theme and the Matte Black bar in dark theme.",
                color = TabGrey,
                fontSize = 12.sp,
                lineHeight = 16.sp,
            )
        }

        ScanCard(
            summary = scanSummary,
            isScanning = isScanning,
            deepScanGranted = deepScanGranted,
            onAllowAllFiles = onAllowAllFiles,
            onRescan = onRescan,
        )
    }
}

@Composable
private fun ScanCard(
    summary: String,
    isScanning: Boolean,
    deepScanGranted: Boolean,
    onAllowAllFiles: () -> Unit,
    onRescan: () -> Unit,
) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .clip(RoundedCornerShape(16.dp))
            .background(TabSurface)
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(10.dp),
    ) {
        Text(
            text = "Library scan",
            color = TabWhite,
            fontSize = 15.sp,
            fontWeight = FontWeight.Bold,
        )
        Text(
            text = if (isScanning) "Scanning... $summary" else summary,
            color = TabGrey,
            fontSize = 12.sp,
            lineHeight = 16.sp,
        )
        Text(
            text = if (deepScanGranted) {
                "Deep scan is on: every folder is checked, including WhatsApp, Telegram and TikTok."
            } else {
                "Deep scan is off. Allow all files access so hidden and app folders " +
                    "(WhatsApp, Telegram, TikTok) are included."
            },
            color = TabGrey,
            fontSize = 12.sp,
            lineHeight = 16.sp,
        )
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.spacedBy(8.dp),
        ) {
            if (!deepScanGranted) {
                ScanButton(label = "Allow all files", filled = true, onClick = onAllowAllFiles)
            }
            ScanButton(label = "Scan again", filled = deepScanGranted, onClick = onRescan)
        }
    }
}

@Composable
private fun RowScope.ScanButton(label: String, filled: Boolean, onClick: () -> Unit) {
    val interaction = remember { MutableInteractionSource() }

    Box(
        modifier = Modifier
            .weight(1f)
            .clip(CircleShape)
            .background(if (filled) TabCrimson else Color(0x14FFFFFF))
            .clickable(
                interactionSource = interaction,
                indication = null,
                onClick = onClick,
            )
            .padding(vertical = 10.dp),
        contentAlignment = Alignment.Center,
    ) {
        Text(
            text = label,
            color = Color.White,
            fontSize = 12.sp,
            fontWeight = FontWeight.SemiBold,
            textAlign = TextAlign.Center,
            maxLines = 1,
        )
    }
}

@Composable
private fun RowScope.StyleChip(label: String, selected: Boolean, onClick: () -> Unit) {
    val interaction = remember { MutableInteractionSource() }

    Box(
        modifier = Modifier
            .weight(1f)
            .clip(CircleShape)
            .background(if (selected) TabCrimson else Color(0x14FFFFFF))
            .clickable(
                interactionSource = interaction,
                indication = null,
                onClick = onClick,
            )
            .padding(vertical = 10.dp),
        contentAlignment = Alignment.Center,
    ) {
        Text(
            text = label,
            color = if (selected) Color.White else TabWhite,
            fontSize = 12.sp,
            fontWeight = FontWeight.SemiBold,
            textAlign = TextAlign.Center,
            maxLines = 1,
        )
    }
}
```

## FILE: app/src/main/java/com/xeno/mediaplayer/VideoPlayerScreen.kt

```kotlin
package com.xeno.mediaplayer

import android.app.Activity
import android.content.Context
import android.content.ContextWrapper
import android.content.pm.ActivityInfo
import android.content.pm.PackageManager
import android.app.PictureInPictureParams
import android.media.AudioManager
import android.net.Uri
import android.os.Build
import android.provider.Settings
import android.util.Rational
import android.view.WindowManager
import androidx.activity.ComponentActivity
import androidx.activity.compose.BackHandler
import androidx.annotation.OptIn
import androidx.compose.animation.AnimatedVisibility
import androidx.compose.animation.fadeIn
import androidx.compose.animation.fadeOut
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.gestures.detectHorizontalDragGestures
import androidx.compose.foundation.gestures.detectTapGestures
import androidx.compose.foundation.gestures.detectVerticalDragGestures
import androidx.compose.foundation.interaction.MutableInteractionSource
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.ColumnScope
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.WindowInsets
import androidx.compose.foundation.layout.fillMaxHeight
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.heightIn
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.safeDrawing
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.layout.windowInsetsPadding
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableFloatStateOf
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableLongStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberUpdatedState
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.geometry.CornerRadius
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Rect
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.Path
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.StrokeJoin
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.drawscope.scale
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.platform.LocalView
import androidx.compose.ui.semantics.Role
import androidx.compose.ui.semantics.contentDescription
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.compose.ui.viewinterop.AndroidView
import androidx.core.app.PictureInPictureModeChangedInfo
import androidx.core.util.Consumer
import androidx.core.view.WindowCompat
import androidx.core.view.WindowInsetsCompat
import androidx.core.view.WindowInsetsControllerCompat
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.LifecycleEventObserver
import androidx.lifecycle.LifecycleOwner
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.Player
import androidx.media3.common.TrackSelectionOverride
import androidx.media3.common.TrackSelectionParameters
import androidx.media3.common.Tracks
import androidx.media3.common.util.UnstableApi
import androidx.media3.exoplayer.DefaultRenderersFactory
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.exoplayer.mediacodec.MediaCodecSelector
import androidx.media3.ui.AspectRatioFrameLayout
import androidx.media3.ui.PlayerView
import kotlinx.coroutines.delay
import java.util.Locale
import kotlin.math.cos
import kotlin.math.roundToInt
import kotlin.math.sin

/* ------------------------------------------------------------------ */
/*  Constants / small models                                           */
/* ------------------------------------------------------------------ */

private val PlayerCrimson = Color(0xFFC8102E)
private val SeekStepMs = 10_000L

@OptIn(UnstableApi::class)
private enum class ResizeOption(val label: String, val mode: Int) {
    Fit("Fit", AspectRatioFrameLayout.RESIZE_MODE_FIT),
    Zoom("Zoom", AspectRatioFrameLayout.RESIZE_MODE_ZOOM),
    Stretch("Stretch", AspectRatioFrameLayout.RESIZE_MODE_FILL);

    fun next(): ResizeOption = entries[(ordinal + 1) % entries.size]
}

private enum class PlayerPanel { None, Speed, Decoder, Audio }

private enum class PlayerGlyph {
    Back, Headphones, Pip, Chip, Prev, Next, Play, Pause,
    Expand, Shrink, Lock, Unlock, More, Captions, Sun, Volume,
}

private data class GestureIndicator(val isBrightness: Boolean, val value: Float)

private data class SeekFlash(val forward: Boolean, val tick: Int)

private data class TrackChoice(
    val label: String,
    val group: Tracks.Group,
    val index: Int,
    val selected: Boolean,
)

private val SpeedOptions = listOf(
    "0.5x" to 0.5f,
    "0.75x" to 0.75f,
    "1.0x" to 1.0f,
    "1.25x" to 1.25f,
    "1.5x" to 1.5f,
    "1.75x" to 1.75f,
    "2.0x" to 2.0f,
)

/* ------------------------------------------------------------------ */
/*  Screen                                                             */
/* ------------------------------------------------------------------ */

/**
 * Full-screen video player built on AndroidX Media3.
 *
 * @param videoSubtitle small line under the title (for example "1080p • HW")
 * @param onDecoderChange called with true (HW) or false (SW) after the decoder was switched,
 *                        so the caller can refresh [videoSubtitle]
 */
@OptIn(UnstableApi::class)
@Composable
fun VideoPlayerScreen(
    videoUri: Uri,
    videoTitle: String,
    videoSubtitle: String,
    modifier: Modifier = Modifier,
    initialPositionMs: Long = 0L,
    initialHardwareDecoder: Boolean = true,
    onBack: () -> Unit = {},
    onPrevious: () -> Unit = {},
    onNext: () -> Unit = {},
    onDecoderChange: (Boolean) -> Unit = {},
    onPlaybackEnded: () -> Unit = {},
) {
    val context = LocalContext.current
    val view = LocalView.current
    val activity = remember(context) { context.findActivity() }

    /* ---------------- player ---------------- */

    var useHardware by rememberSaveable { mutableStateOf(initialHardwareDecoder) }
    var speed by rememberSaveable { mutableFloatStateOf(1f) }
    var resumePosition by remember { mutableLongStateOf(initialPositionMs) }
    var resumePlay by remember { mutableStateOf(true) }

    val player = remember(videoUri, useHardware) {
        val renderers = DefaultRenderersFactory(context)
            .setMediaCodecSelector(
                if (useHardware) MediaCodecSelector.DEFAULT else softwareFirstSelector()
            )
            .setEnableDecoderFallback(true)

        ExoPlayer.Builder(context, renderers).build().apply {
            setAudioAttributes(
                AudioAttributes.Builder()
                    .setUsage(C.USAGE_MEDIA)
                    .setContentType(C.AUDIO_CONTENT_TYPE_MOVIE)
                    .build(),
                true,
            )
            setHandleAudioBecomingNoisy(true)
            setMediaItem(MediaItem.fromUri(videoUri))
            setPlaybackSpeed(speed)
            playWhenReady = resumePlay
            if (resumePosition > 0L) seekTo(resumePosition)
            prepare()
        }
    }

    val viewHolder = remember { arrayOfNulls<PlayerView>(1) }

    DisposableEffect(player) {
        onDispose {
            val holder = viewHolder[0]
            if (holder != null && holder.player === player) holder.player = null
            player.release()
        }
    }

    /* ---------------- ui state ---------------- */

    var isPlayWhenReady by remember { mutableStateOf(player.playWhenReady) }
    var playbackState by remember { mutableIntStateOf(player.playbackState) }
    var tracks by remember { mutableStateOf(Tracks.EMPTY) }
    var tracksTick by remember { mutableIntStateOf(0) }
    var positionMs by remember { mutableLongStateOf(0L) }
    var durationMs by remember { mutableLongStateOf(0L) }
    var scrubFraction by remember { mutableStateOf<Float?>(null) }

    var controlsVisible by remember { mutableStateOf(true) }
    var interactionTick by remember { mutableIntStateOf(0) }
    var locked by remember { mutableStateOf(false) }
    var resize by rememberSaveable { mutableStateOf(ResizeOption.Fit) }
    var backgroundAudio by rememberSaveable { mutableStateOf(false) }
    var panel by remember { mutableStateOf(PlayerPanel.None) }
    var inPip by remember { mutableStateOf(false) }

    var indicator by remember { mutableStateOf<GestureIndicator?>(null) }
    var indicatorTick by remember { mutableIntStateOf(0) }
    var seekFlash by remember { mutableStateOf<SeekFlash?>(null) }
    var flashText by remember { mutableStateOf<String?>(null) }
    var flashTick by remember { mutableIntStateOf(0) }

    val audioManager = remember(context) {
        context.getSystemService(Context.AUDIO_SERVICE) as AudioManager
    }
    var brightness by remember { mutableFloatStateOf(readBrightness(activity)) }
    var volume by remember { mutableFloatStateOf(readVolume(audioManager)) }

    fun flash(text: String) {
        flashText = text
        flashTick++
    }

    fun touch() {
        interactionTick++
    }

    /* ---------------- player listener ---------------- */

    DisposableEffect(player) {
        val listener = object : Player.Listener {
            override fun onPlayWhenReadyChanged(playWhenReady: Boolean, reason: Int) {
                isPlayWhenReady = playWhenReady
            }

            override fun onPlaybackStateChanged(state: Int) {
                playbackState = state
                if (state == Player.STATE_READY) {
                    durationMs = if (player.duration == C.TIME_UNSET) 0L else player.duration
                }
                if (state == Player.STATE_ENDED) {
                    controlsVisible = true
                    onPlaybackEnded()
                }
            }

            override fun onTracksChanged(newTracks: Tracks) {
                tracks = newTracks
                tracksTick++
            }

            override fun onTrackSelectionParametersChanged(parameters: TrackSelectionParameters) {
                tracksTick++
            }
        }
        player.addListener(listener)
        isPlayWhenReady = player.playWhenReady
        playbackState = player.playbackState
        onDispose { player.removeListener(listener) }
    }

    LaunchedEffect(player, controlsVisible) {
        while (true) {
            if (scrubFraction == null) positionMs = player.currentPosition
            if (player.duration != C.TIME_UNSET) durationMs = player.duration
            delay(if (controlsVisible) 250L else 1000L)
        }
    }

    LaunchedEffect(controlsVisible, isPlayWhenReady, interactionTick, panel, locked) {
        if (controlsVisible && isPlayWhenReady && panel == PlayerPanel.None) {
            delay(if (locked) 2000L else 3500L)
            controlsVisible = false
        }
    }

    LaunchedEffect(indicatorTick) {
        if (indicator != null) {
            delay(800L)
            indicator = null
        }
    }

    LaunchedEffect(seekFlash?.tick) {
        if (seekFlash != null) {
            delay(650L)
            seekFlash = null
        }
    }

    LaunchedEffect(flashTick) {
        if (flashText != null) {
            delay(1100L)
            flashText = null
        }
    }

    /* ---------------- window: rotation, immersive, brightness ---------------- */

    DisposableEffect(activity) {
        val act = activity
        if (act == null) {
            onDispose { }
        } else {
            val window = act.window
            val previousOrientation = act.requestedOrientation
            val previousBrightness = window.attributes.screenBrightness
            val previousCutout =
                if (Build.VERSION.SDK_INT >= 28) window.attributes.layoutInDisplayCutoutMode else 0

            act.requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_SENSOR

            val controller = WindowCompat.getInsetsController(window, view)
            controller.systemBarsBehavior =
                WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE
            controller.hide(WindowInsetsCompat.Type.systemBars())

            if (Build.VERSION.SDK_INT >= 28) {
                val lp = window.attributes
                lp.layoutInDisplayCutoutMode =
                    WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES
                window.attributes = lp
            }

            onDispose {
                act.requestedOrientation = previousOrientation
                controller.show(WindowInsetsCompat.Type.systemBars())
                val lp = window.attributes
                lp.screenBrightness = previousBrightness
                if (Build.VERSION.SDK_INT >= 28) lp.layoutInDisplayCutoutMode = previousCutout
                window.attributes = lp
            }
        }
    }

    /* ---------------- background audio (screen off / app hidden) ---------------- */

    DisposableEffect(player, backgroundAudio, activity) {
        val owner = activity as? LifecycleOwner
        fun setVideoDisabled(disabled: Boolean) {
            player.trackSelectionParameters = player.trackSelectionParameters
                .buildUpon()
                .setTrackTypeDisabled(C.TRACK_TYPE_VIDEO, disabled)
                .build()
        }

        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_STOP -> {
                    if (backgroundAudio) setVideoDisabled(true) else player.pause()
                }

                Lifecycle.Event.ON_START -> setVideoDisabled(false)
                else -> Unit
            }
        }
        owner?.lifecycle?.addObserver(observer)
        onDispose { owner?.lifecycle?.removeObserver(observer) }
    }

    /* ---------------- picture in picture state ---------------- */

    DisposableEffect(activity) {
        val componentActivity = activity as? ComponentActivity
        val listener = Consumer<PictureInPictureModeChangedInfo> { info ->
            inPip = info.isInPictureInPictureMode
        }
        componentActivity?.addOnPictureInPictureModeChangedListener(listener)
        onDispose { componentActivity?.removeOnPictureInPictureModeChangedListener(listener) }
    }

    /* ---------------- actions ---------------- */

    fun seekRelative(deltaMs: Long) {
        val limit = if (player.duration == C.TIME_UNSET) Long.MAX_VALUE else player.duration
        val target = (player.currentPosition + deltaMs).coerceIn(0L, limit)
        player.seekTo(target)
        positionMs = target
    }

    fun togglePlay() {
        if (playbackState == Player.STATE_ENDED) {
            player.seekTo(0L)
            player.play()
        } else if (player.playWhenReady) {
            player.pause()
        } else {
            player.play()
        }
    }

    fun switchDecoder(hardware: Boolean) {
        if (hardware == useHardware) return
        resumePosition = player.currentPosition
        resumePlay = player.playWhenReady
        useHardware = hardware
        onDecoderChange(hardware)
        flash(if (hardware) "Decoder: HW" else "Decoder: SW")
    }

    fun enterPip() {
        val act = activity ?: return
        if (Build.VERSION.SDK_INT < 26 ||
            !act.packageManager.hasSystemFeature(PackageManager.FEATURE_PICTURE_IN_PICTURE)
        ) {
            flash("PiP not supported")
            return
        }
        try {
            val size = player.videoSize
            val ratio = if (size.width > 0 && size.height > 0) {
                Rational(size.width, size.height)
            } else {
                Rational(16, 9)
            }
            act.enterPictureInPictureMode(
                PictureInPictureParams.Builder().setAspectRatio(ratio).build()
            )
        } catch (e: Exception) {
            flash("PiP not available")
        }
    }

    fun selectTrack(choice: TrackChoice, type: Int) {
        player.trackSelectionParameters = player.trackSelectionParameters
            .buildUpon()
            .setTrackTypeDisabled(type, false)
            .setOverrideForType(TrackSelectionOverride(choice.group.mediaTrackGroup, choice.index))
            .build()
    }

    fun disableSubtitles() {
        player.trackSelectionParameters = player.trackSelectionParameters
            .buildUpon()
            .setTrackTypeDisabled(C.TRACK_TYPE_TEXT, true)
            .build()
    }

    BackHandler {
        when {
            panel != PlayerPanel.None -> panel = PlayerPanel.None
            locked -> flash("Screen locked")
            else -> onBack()
        }
    }

    /* ---------------- layout ---------------- */

    Box(
        modifier = modifier
            .fillMaxSize()
            .background(Color.Black),
    ) {
        AndroidView(
            modifier = Modifier.fillMaxSize(),
            factory = { ctx ->
                PlayerView(ctx).apply {
                    useController = false
                    keepScreenOn = true
                    viewHolder[0] = this
                }
            },
            update = { playerView ->
                playerView.player = player
                playerView.resizeMode = resize.mode
            },
        )

        if (!inPip) {
            /* gesture layer */
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .pointerInput(player, locked) {
                        detectTapGestures(
                            onTap = {
                                controlsVisible = !controlsVisible
                                touch()
                            },
                            onDoubleTap = { offset ->
                                if (!locked) {
                                    val forward = offset.x > size.width / 2f
                                    seekRelative(if (forward) SeekStepMs else -SeekStepMs)
                                    seekFlash = SeekFlash(forward, (seekFlash?.tick ?: 0) + 1)
                                }
                            },
                        )
                    }
                    .pointerInput(player, locked) {
                        if (!locked) {
                            var leftSide = true
                            detectVerticalDragGestures(
                                onDragStart = { offset ->
                                    leftSide = offset.x < size.width / 2f
                                    if (leftSide) brightness = readBrightness(activity)
                                    else volume = readVolume(audioManager)
                                },
                                onVerticalDrag = { change, dragAmount ->
                                    change.consume()
                                    val delta = -dragAmount / size.height.toFloat() * 1.3f
                                    if (leftSide) {
                                        brightness = (brightness + delta).coerceIn(0.02f, 1f)
                                        applyBrightness(activity, brightness)
                                        indicator = GestureIndicator(true, brightness)
                                    } else {
                                        volume = (volume + delta).coerceIn(0f, 1f)
                                        applyVolume(audioManager, volume)
                                        indicator = GestureIndicator(false, volume)
                                    }
                                    indicatorTick++
                                },
                            )
                        }
                    },
            )

            /* controls */
            AnimatedVisibility(
                visible = controlsVisible && !locked,
                enter = fadeIn(),
                exit = fadeOut(),
            ) {
                Box(modifier = Modifier.fillMaxSize()) {
                    Box(
                        modifier = Modifier
                            .align(Alignment.TopCenter)
                            .fillMaxWidth()
                            .height(120.dp)
                            .background(
                                Brush.verticalGradient(
                                    listOf(Color(0xCC000000), Color(0x00000000))
                                )
                            ),
                    )
                    Box(
                        modifier = Modifier
                            .align(Alignment.BottomCenter)
                            .fillMaxWidth()
                            .height(150.dp)
                            .background(
                                Brush.verticalGradient(
                                    listOf(Color(0x00000000), Color(0xE6000000))
                                )
                            ),
                    )

                    /* top bar */
                    Row(
                        modifier = Modifier
                            .align(Alignment.TopCenter)
                            .fillMaxWidth()
                            .windowInsetsPadding(WindowInsets.safeDrawing)
                            .padding(horizontal = 12.dp, vertical = 6.dp),
                        verticalAlignment = Alignment.CenterVertically,
                    ) {
                        GlyphButton(
                            glyph = PlayerGlyph.Back,
                            description = "Back",
                            onClick = { touch(); onBack() },
                            iconSize = 20.dp,
                            strokeWidth = 2.1f,
                        )
                        Column(modifier = Modifier.weight(1f)) {
                            Text(
                                text = videoTitle,
                                color = Color.White,
                                fontSize = 15.sp,
                                fontWeight = FontWeight.Bold,
                                maxLines = 1,
                                overflow = TextOverflow.Ellipsis,
                            )
                            if (videoSubtitle.isNotBlank()) {
                                Text(
                                    text = videoSubtitle,
                                    color = Color(0xB3FFFFFF),
                                    fontSize = 12.sp,
                                    maxLines = 1,
                                    overflow = TextOverflow.Ellipsis,
                                )
                            }
                        }
                        GlyphButton(
                            glyph = PlayerGlyph.Headphones,
                            description = "Background audio",
                            onClick = {
                                touch()
                                backgroundAudio = !backgroundAudio
                                flash(if (backgroundAudio) "Background audio on" else "Background audio off")
                            },
                            tint = if (backgroundAudio) PlayerCrimson else Color.White,
                        )
                        GlyphButton(
                            glyph = PlayerGlyph.Pip,
                            description = "Pop-up player",
                            onClick = { touch(); enterPip() },
                        )
                        GlyphButton(
                            glyph = PlayerGlyph.Chip,
                            description = "Decoder",
                            onClick = { touch(); switchDecoder(!useHardware) },
                        )
                    }

                    /* center: previous, play / pause, next */
                    Row(
                        modifier = Modifier.align(Alignment.Center),
                        verticalAlignment = Alignment.CenterVertically,
                        horizontalArrangement = Arrangement.spacedBy(44.dp),
                    ) {
                        GlyphButton(
                            glyph = PlayerGlyph.Prev,
                            description = "Previous",
                            onClick = {
                                touch()
                                if (player.currentPosition > 3000L) {
                                    player.seekTo(0L)
                                    positionMs = 0L
                                } else {
                                    onPrevious()
                                }
                            },
                            iconSize = 30.dp,
                            hitSize = 56.dp,
                            strokeWidth = 1.9f,
                        )
                        Box(
                            modifier = Modifier.size(64.dp),
                            contentAlignment = Alignment.Center,
                        ) {
                            if (playbackState == Player.STATE_BUFFERING && isPlayWhenReady) {
                                CircularProgressIndicator(
                                    color = PlayerCrimson,
                                    strokeWidth = 2.5.dp,
                                    modifier = Modifier.size(40.dp),
                                )
                            } else {
                                GlyphButton(
                                    glyph = if (isPlayWhenReady && playbackState != Player.STATE_ENDED) {
                                        PlayerGlyph.Pause
                                    } else {
                                        PlayerGlyph.Play
                                    },
                                    description = "Play or pause",
                                    onClick = { touch(); togglePlay() },
                                    iconSize = 42.dp,
                                    hitSize = 64.dp,
                                    strokeWidth = 1.7f,
                                )
                            }
                        }
                        GlyphButton(
                            glyph = PlayerGlyph.Next,
                            description = "Next",
                            onClick = { touch(); onNext() },
                            iconSize = 30.dp,
                            hitSize = 56.dp,
                            strokeWidth = 1.9f,
                        )
                    }

                    /* bottom: seek bar + action row */
                    Column(
                        modifier = Modifier
                            .align(Alignment.BottomCenter)
                            .fillMaxWidth()
                            .windowInsetsPadding(WindowInsets.safeDrawing)
                            .padding(horizontal = 16.dp, vertical = 6.dp),
                    ) {
                        val shownPosition = scrubFraction?.let { (it * durationMs).toLong() } ?: positionMs
                        val fraction = scrubFraction
                            ?: if (durationMs > 0L) (positionMs.toFloat() / durationMs.toFloat()).coerceIn(0f, 1f) else 0f

                        Row(verticalAlignment = Alignment.CenterVertically) {
                            Text(
                                text = formatClock(shownPosition),
                                color = Color.White,
                                fontSize = 12.sp,
                            )
                            PlayerSeekBar(
                                fraction = fraction,
                                dragging = scrubFraction != null,
                                onScrub = { scrubFraction = it; touch() },
                                onScrubEnd = {
                                    scrubFraction?.let {
                                        val target = (it * durationMs).toLong()
                                        player.seekTo(target)
                                        positionMs = target
                                    }
                                    scrubFraction = null
                                },
                                onTapSeek = {
                                    val target = (it * durationMs).toLong()
                                    player.seekTo(target)
                                    positionMs = target
                                    touch()
                                },
                                modifier = Modifier
                                    .weight(1f)
                                    .padding(horizontal = 6.dp),
                            )
                            Text(
                                text = formatClock(durationMs),
                                color = Color.White,
                                fontSize = 12.sp,
                            )
                            GlyphButton(
                                glyph = if (resize == ResizeOption.Fit) PlayerGlyph.Expand else PlayerGlyph.Shrink,
                                description = "Aspect ratio",
                                onClick = {
                                    touch()
                                    resize = resize.next()
                                    flash(resize.label)
                                },
                                iconSize = 20.dp,
                                hitSize = 40.dp,
                            )
                        }

                        Row(
                            modifier = Modifier.fillMaxWidth(),
                            horizontalArrangement = Arrangement.SpaceEvenly,
                            verticalAlignment = Alignment.CenterVertically,
                        ) {
                            ActionItem(PlayerGlyph.Lock, "Lock") {
                                touch()
                                locked = true
                                controlsVisible = true
                            }
                            ActionItem(PlayerGlyph.More, "More") {
                                touch()
                                panel = PlayerPanel.Speed
                            }
                            ActionItem(PlayerGlyph.Chip, "Decoder") {
                                touch()
                                panel = PlayerPanel.Decoder
                            }
                            ActionItem(PlayerGlyph.Captions, "Audio & Subtitles") {
                                touch()
                                panel = PlayerPanel.Audio
                            }
                        }
                    }
                }
            }

            /* locked: only an unlock button */
            AnimatedVisibility(
                visible = locked && controlsVisible,
                enter = fadeIn(),
                exit = fadeOut(),
                modifier = Modifier.align(Alignment.CenterStart),
            ) {
                Box(
                    modifier = Modifier
                        .windowInsetsPadding(WindowInsets.safeDrawing)
                        .padding(start = 16.dp),
                ) {
                    GlyphButton(
                        glyph = PlayerGlyph.Unlock,
                        description = "Unlock",
                        onClick = {
                            locked = false
                            controlsVisible = true
                            touch()
                        },
                        iconSize = 24.dp,
                        hitSize = 52.dp,
                    )
                }
            }

            /* double-tap seek feedback */
            seekFlash?.let { flashState ->
                Box(
                    modifier = Modifier
                        .align(if (flashState.forward) Alignment.CenterEnd else Alignment.CenterStart)
                        .padding(horizontal = 56.dp)
                        .clip(CircleShape)
                        .background(Color(0x66000000))
                        .padding(horizontal = 16.dp, vertical = 10.dp),
                ) {
                    Text(
                        text = if (flashState.forward) "10s  ››" else "‹‹  10s",
                        color = Color.White,
                        fontSize = 14.sp,
                        fontWeight = FontWeight.SemiBold,
                    )
                }
            }

            /* brightness / volume feedback */
            indicator?.let { ind ->
                Column(
                    modifier = Modifier
                        .align(if (ind.isBrightness) Alignment.CenterStart else Alignment.CenterEnd)
                        .windowInsetsPadding(WindowInsets.safeDrawing)
                        .padding(horizontal = 28.dp)
                        .clip(RoundedCornerShape(22.dp))
                        .background(Color(0x99000000))
                        .padding(horizontal = 12.dp, vertical = 14.dp),
                    horizontalAlignment = Alignment.CenterHorizontally,
                ) {
                    PlayerIcon(
                        glyph = if (ind.isBrightness) PlayerGlyph.Sun else PlayerGlyph.Volume,
                        tint = Color.White,
                        modifier = Modifier.size(20.dp),
                        strokeWidth = 1.7f,
                    )
                    Spacer(Modifier.height(10.dp))
                    Box(
                        modifier = Modifier
                            .width(4.dp)
                            .height(90.dp)
                            .clip(CircleShape)
                            .background(Color(0x4DFFFFFF)),
                        contentAlignment = Alignment.BottomCenter,
                    ) {
                        Box(
                            modifier = Modifier
                                .fillMaxWidth()
                                .fillMaxHeight(ind.value.coerceIn(0f, 1f))
                                .background(PlayerCrimson),
                        )
                    }
                    Spacer(Modifier.height(8.dp))
                    Text(
                        text = "${(ind.value * 100f).roundToInt()}%",
                        color = Color.White,
                        fontSize = 12.sp,
                    )
                }
            }

            /* short messages (aspect mode, decoder, background audio) */
            flashText?.let { message ->
                Box(
                    modifier = Modifier
                        .align(Alignment.TopCenter)
                        .windowInsetsPadding(WindowInsets.safeDrawing)
                        .padding(top = 64.dp)
                        .clip(CircleShape)
                        .background(Color(0xB3000000))
                        .padding(horizontal = 16.dp, vertical = 8.dp),
                ) {
                    Text(
                        text = message,
                        color = Color.White,
                        fontSize = 13.sp,
                        fontWeight = FontWeight.Medium,
                    )
                }
            }

            /* panels */
            when (panel) {
                PlayerPanel.Speed -> PlayerPanel(
                    title = "Playback speed",
                    onDismiss = { panel = PlayerPanel.None },
                ) {
                    SpeedOptions.forEach { (label, value) ->
                        PanelOption(
                            text = label,
                            selected = speed == value,
                            onClick = {
                                speed = value
                                player.setPlaybackSpeed(value)
                                panel = PlayerPanel.None
                            },
                        )
                    }
                }

                PlayerPanel.Decoder -> PlayerPanel(
                    title = "Decoder",
                    onDismiss = { panel = PlayerPanel.None },
                ) {
                    PanelOption(
                        text = "HW (hardware)",
                        selected = useHardware,
                        onClick = { switchDecoder(true); panel = PlayerPanel.None },
                    )
                    PanelOption(
                        text = "SW (software)",
                        selected = !useHardware,
                        onClick = { switchDecoder(false); panel = PlayerPanel.None },
                    )
                }

                PlayerPanel.Audio -> {
                    // re-read whenever the track selection changes
                    val version = tracksTick
                    val audioChoices = remember(tracks, version) { trackChoices(tracks, C.TRACK_TYPE_AUDIO) }
                    val textChoices = remember(tracks, version) { trackChoices(tracks, C.TRACK_TYPE_TEXT) }
                    val subtitlesOff = player.trackSelectionParameters
                        .disabledTrackTypes.contains(C.TRACK_TYPE_TEXT)

                    PlayerPanel(
                        title = "Audio & Subtitles",
                        onDismiss = { panel = PlayerPanel.None },
                    ) {
                        PanelHeading("Audio")
                        if (audioChoices.isEmpty()) {
                            PanelOption("Default", true) { panel = PlayerPanel.None }
                        } else {
                            audioChoices.forEach { choice ->
                                PanelOption(choice.label, choice.selected) {
                                    selectTrack(choice, C.TRACK_TYPE_AUDIO)
                                }
                            }
                        }
                        PanelHeading("Subtitles")
                        PanelOption("Off", subtitlesOff || textChoices.isEmpty()) {
                            disableSubtitles()
                        }
                        textChoices.forEach { choice ->
                            PanelOption(choice.label, choice.selected && !subtitlesOff) {
                                selectTrack(choice, C.TRACK_TYPE_TEXT)
                            }
                        }
                    }
                }

                PlayerPanel.None -> Unit
            }
        }
    }
}

/* ------------------------------------------------------------------ */
/*  Helpers                                                            */
/* ------------------------------------------------------------------ */

private tailrec fun Context.findActivity(): Activity? = when (this) {
    is Activity -> this
    is ContextWrapper -> baseContext.findActivity()
    else -> null
}

/** Software decoders first, hardware decoders after them. */
@OptIn(UnstableApi::class)
private fun softwareFirstSelector(): MediaCodecSelector =
    MediaCodecSelector { mimeType, requiresSecureDecoder, requiresTunnelingDecoder ->
        MediaCodecSelector.DEFAULT
            .getDecoderInfos(mimeType, requiresSecureDecoder, requiresTunnelingDecoder)
            .sortedBy { if (it.hardwareAccelerated) 1 else 0 }
    }

private fun trackChoices(tracks: Tracks, type: Int): List<TrackChoice> {
    val result = mutableListOf<TrackChoice>()
    for (group in tracks.groups) {
        if (group.type != type) continue
        for (i in 0 until group.length) {
            if (!group.isTrackSupported(i)) continue
            val format = group.getTrackFormat(i)
            val language = format.language
                ?.takeIf { it.isNotBlank() && it != "und" }
                ?.let { Locale(it).displayLanguage }
                ?.takeIf { it.isNotBlank() }
            val label = format.label ?: language ?: "Track ${result.size + 1}"
            result += TrackChoice(label, group, i, group.isTrackSelected(i))
        }
    }
    return result
}

private fun readBrightness(activity: Activity?): Float {
    val window = activity?.window ?: return 0.5f
    val current = window.attributes.screenBrightness
    if (current >= 0f) return current
    val system = Settings.System.getInt(
        activity.contentResolver,
        Settings.System.SCREEN_BRIGHTNESS,
        128,
    )
    return (system / 255f).coerceIn(0.02f, 1f)
}

private fun applyBrightness(activity: Activity?, value: Float) {
    val window = activity?.window ?: return
    val lp = window.attributes
    lp.screenBrightness = value
    window.attributes = lp
}

private fun readVolume(audioManager: AudioManager): Float {
    val max = audioManager.getStreamMaxVolume(AudioManager.STREAM_MUSIC).coerceAtLeast(1)
    return audioManager.getStreamVolume(AudioManager.STREAM_MUSIC).toFloat() / max
}

private fun applyVolume(audioManager: AudioManager, value: Float) {
    val max = audioManager.getStreamMaxVolume(AudioManager.STREAM_MUSIC).coerceAtLeast(1)
    audioManager.setStreamVolume(
        AudioManager.STREAM_MUSIC,
        (value * max).roundToInt().coerceIn(0, max),
        0,
    )
}

/** h:mm:ss, for example 0:15:32 */
private fun formatClock(ms: Long): String {
    val totalSeconds = (ms / 1000L).coerceAtLeast(0L)
    val hours = totalSeconds / 3600L
    val minutes = (totalSeconds % 3600L) / 60L
    val seconds = totalSeconds % 60L
    return "$hours:${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}"
}

@Composable
private fun Modifier.tapNoRipple(onClick: () -> Unit): Modifier {
    val interaction = remember { MutableInteractionSource() }
    return this.clickable(
        interactionSource = interaction,
        indication = null,
        onClick = onClick,
    )
}

/* ------------------------------------------------------------------ */
/*  Seek bar                                                           */
/* ------------------------------------------------------------------ */

@Composable
private fun PlayerSeekBar(
    fraction: Float,
    dragging: Boolean,
    onScrub: (Float) -> Unit,
    onScrubEnd: () -> Unit,
    onTapSeek: (Float) -> Unit,
    modifier: Modifier = Modifier,
) {
    val currentOnScrub by rememberUpdatedState(onScrub)
    val currentOnScrubEnd by rememberUpdatedState(onScrubEnd)
    val currentOnTapSeek by rememberUpdatedState(onTapSeek)

    Canvas(
        modifier = modifier
            .height(32.dp)
            .pointerInput(Unit) {
                detectTapGestures { offset ->
                    currentOnTapSeek((offset.x / size.width.toFloat()).coerceIn(0f, 1f))
                }
            }
            .pointerInput(Unit) {
                detectHorizontalDragGestures(
                    onDragStart = { offset ->
                        currentOnScrub((offset.x / size.width.toFloat()).coerceIn(0f, 1f))
                    },
                    onDragEnd = { currentOnScrubEnd() },
                    onDragCancel = { currentOnScrubEnd() },
                    onHorizontalDrag = { change, _ ->
                        change.consume()
                        currentOnScrub((change.position.x / size.width.toFloat()).coerceIn(0f, 1f))
                    },
                )
            },
    ) {
        val pad = 8.dp.toPx()
        val y = size.height / 2f
        val usable = (size.width - pad * 2f).coerceAtLeast(1f)
        val x = pad + usable * fraction.coerceIn(0f, 1f)

        drawLine(
            color = Color(0x4DFFFFFF),
            start = Offset(pad, y),
            end = Offset(pad + usable, y),
            strokeWidth = 3.dp.toPx(),
            cap = StrokeCap.Round,
        )
        drawLine(
            color = PlayerCrimson,
            start = Offset(pad, y),
            end = Offset(x, y),
            strokeWidth = 3.dp.toPx(),
            cap = StrokeCap.Round,
        )
        drawCircle(
            color = PlayerCrimson,
            radius = if (dragging) 8.dp.toPx() else 6.dp.toPx(),
            center = Offset(x, y),
        )
    }
}

/* ------------------------------------------------------------------ */
/*  Buttons and panels                                                 */
/* ------------------------------------------------------------------ */

@Composable
private fun GlyphButton(
    glyph: PlayerGlyph,
    description: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    iconSize: Dp = 22.dp,
    hitSize: Dp = 44.dp,
    tint: Color = Color.White,
    strokeWidth: Float = 1.7f,
) {
    val interaction = remember { MutableInteractionSource() }
    Box(
        modifier = modifier
            .size(hitSize)
            .clip(CircleShape)
            .semantics { contentDescription = description }
            .clickable(
                interactionSource = interaction,
                indication = null,
                role = Role.Button,
                onClick = onClick,
            ),
        contentAlignment = Alignment.Center,
    ) {
        PlayerIcon(
            glyph = glyph,
            tint = tint,
            modifier = Modifier.size(iconSize),
            strokeWidth = strokeWidth,
        )
    }
}

@Composable
private fun ActionItem(glyph: PlayerGlyph, label: String, onClick: () -> Unit) {
    val interaction = remember { MutableInteractionSource() }
    Row(
        modifier = Modifier
            .clip(RoundedCornerShape(10.dp))
            .clickable(
                interactionSource = interaction,
                indication = null,
                role = Role.Button,
                onClick = onClick,
            )
            .padding(horizontal = 6.dp, vertical = 8.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        PlayerIcon(
            glyph = glyph,
            tint = Color.White,
            modifier = Modifier.size(18.dp),
            strokeWidth = 1.6f,
        )
        Spacer(Modifier.width(6.dp))
        Text(
            text = label,
            color = Color.White,
            fontSize = 11.sp,
            maxLines = 1,
            softWrap = false,
        )
    }
}

@Composable
private fun PlayerPanel(
    title: String,
    onDismiss: () -> Unit,
    content: @Composable ColumnScope.() -> Unit,
) {
    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color(0x80000000))
            .tapNoRipple(onDismiss),
        contentAlignment = Alignment.Center,
    ) {
        Column(
            modifier = Modifier
                .fillMaxWidth(0.86f)
                .widthIn(max = 320.dp)
                .heightIn(max = 300.dp)
                .clip(RoundedCornerShape(18.dp))
                .background(Color(0xF2161616))
                .tapNoRipple { }
                .verticalScroll(rememberScrollState())
                .padding(vertical = 14.dp),
        ) {
            Text(
                text = title,
                color = Color.White,
                fontSize = 16.sp,
                fontWeight = FontWeight.Bold,
                textAlign = TextAlign.Start,
                modifier = Modifier.padding(horizontal = 20.dp, vertical = 6.dp),
            )
            content()
        }
    }
}

@Composable
private fun PanelHeading(text: String) {
    Text(
        text = text,
        color = Color(0xFF8E8E93),
        fontSize = 12.sp,
        fontWeight = FontWeight.SemiBold,
        modifier = Modifier.padding(start = 20.dp, end = 20.dp, top = 10.dp, bottom = 2.dp),
    )
}

@Composable
private fun PanelOption(text: String, selected: Boolean, onClick: () -> Unit) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .tapNoRipple(onClick)
            .padding(horizontal = 20.dp, vertical = 12.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Text(
            text = text,
            color = if (selected) PlayerCrimson else Color.White,
            fontSize = 14.sp,
            fontWeight = if (selected) FontWeight.SemiBold else FontWeight.Normal,
            maxLines = 1,
            overflow = TextOverflow.Ellipsis,
            modifier = Modifier.weight(1f),
        )
        if (selected) {
            Box(
                modifier = Modifier
                    .size(8.dp)
                    .clip(CircleShape)
                    .background(PlayerCrimson),
            )
        }
    }
}

/* ------------------------------------------------------------------ */
/*  Crisp outline icons (drawn, no icon library needed)                */
/* ------------------------------------------------------------------ */

private fun iconPath(block: Path.() -> Unit): Path = Path().apply(block)

@Composable
private fun PlayerIcon(
    glyph: PlayerGlyph,
    tint: Color,
    modifier: Modifier = Modifier,
    strokeWidth: Float = 1.7f,
) {
    Canvas(modifier = modifier) {
        val k = size.minDimension / 24f
        scale(k, k, pivot = Offset.Zero) {
            val line = Stroke(width = strokeWidth, cap = StrokeCap.Round, join = StrokeJoin.Round)

            when (glyph) {
                PlayerGlyph.Back -> drawPath(
                    iconPath {
                        moveTo(15f, 4.5f)
                        lineTo(7.5f, 12f)
                        lineTo(15f, 19.5f)
                    },
                    tint,
                    style = line,
                )

                PlayerGlyph.Headphones -> {
                    drawPath(
                        iconPath {
                            moveTo(4f, 15f)
                            lineTo(4f, 12f)
                            arcTo(Rect(4f, 4f, 20f, 20f), 180f, 180f, false)
                            lineTo(20f, 15f)
                        },
                        tint,
                        style = line,
                    )
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(3f, 13.5f),
                        size = Size(5f, 7f),
                        cornerRadius = CornerRadius(1.8f),
                        style = line,
                    )
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(16f, 13.5f),
                        size = Size(5f, 7f),
                        cornerRadius = CornerRadius(1.8f),
                        style = line,
                    )
                }

                PlayerGlyph.Pip -> {
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(3f, 5f),
                        size = Size(18f, 14f),
                        cornerRadius = CornerRadius(2.8f),
                        style = line,
                    )
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(12.2f, 11.4f),
                        size = Size(6.4f, 5f),
                        cornerRadius = CornerRadius(1.2f),
                        style = line,
                    )
                }

                PlayerGlyph.Chip -> {
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(7f, 7f),
                        size = Size(10f, 10f),
                        cornerRadius = CornerRadius(1.8f),
                        style = line,
                    )
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(10.3f, 10.3f),
                        size = Size(3.4f, 3.4f),
                        cornerRadius = CornerRadius(0.6f),
                        style = line,
                    )
                    val pins = listOf(
                        Offset(10f, 4f) to Offset(10f, 7f),
                        Offset(14f, 4f) to Offset(14f, 7f),
                        Offset(10f, 17f) to Offset(10f, 20f),
                        Offset(14f, 17f) to Offset(14f, 20f),
                        Offset(4f, 10f) to Offset(7f, 10f),
                        Offset(4f, 14f) to Offset(7f, 14f),
                        Offset(17f, 10f) to Offset(20f, 10f),
                        Offset(17f, 14f) to Offset(20f, 14f),
                    )
                    pins.forEach { (a, b) ->
                        drawLine(tint, a, b, strokeWidth = strokeWidth, cap = StrokeCap.Round)
                    }
                }

                PlayerGlyph.Prev -> {
                    drawLine(tint, Offset(6f, 5.5f), Offset(6f, 18.5f), strokeWidth = strokeWidth, cap = StrokeCap.Round)
                    drawPath(
                        iconPath {
                            moveTo(19f, 5.5f)
                            lineTo(8.8f, 12f)
                            lineTo(19f, 18.5f)
                            close()
                        },
                        tint,
                        style = line,
                    )
                }

                PlayerGlyph.Next -> {
                    drawLine(tint, Offset(18f, 5.5f), Offset(18f, 18.5f), strokeWidth = strokeWidth, cap = StrokeCap.Round)
                    drawPath(
                        iconPath {
                            moveTo(5f, 5.5f)
                            lineTo(15.2f, 12f)
                            lineTo(5f, 18.5f)
                            close()
                        },
                        tint,
                        style = line,
                    )
                }

                PlayerGlyph.Play -> drawPath(
                    iconPath {
                        moveTo(7f, 4.5f)
                        lineTo(19.5f, 12f)
                        lineTo(7f, 19.5f)
                        close()
                    },
                    tint,
                    style = line,
                )

                PlayerGlyph.Pause -> {
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(6f, 5f),
                        size = Size(4f, 14f),
                        cornerRadius = CornerRadius(1.2f),
                        style = line,
                    )
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(14f, 5f),
                        size = Size(4f, 14f),
                        cornerRadius = CornerRadius(1.2f),
                        style = line,
                    )
                }

                PlayerGlyph.Expand -> {
                    drawPath(iconPath { moveTo(4f, 9f); lineTo(4f, 4f); lineTo(9f, 4f) }, tint, style = line)
                    drawPath(iconPath { moveTo(15f, 4f); lineTo(20f, 4f); lineTo(20f, 9f) }, tint, style = line)
                    drawPath(iconPath { moveTo(20f, 15f); lineTo(20f, 20f); lineTo(15f, 20f) }, tint, style = line)
                    drawPath(iconPath { moveTo(9f, 20f); lineTo(4f, 20f); lineTo(4f, 15f) }, tint, style = line)
                }

                PlayerGlyph.Shrink -> {
                    drawPath(iconPath { moveTo(9f, 4f); lineTo(9f, 9f); lineTo(4f, 9f) }, tint, style = line)
                    drawPath(iconPath { moveTo(15f, 4f); lineTo(15f, 9f); lineTo(20f, 9f) }, tint, style = line)
                    drawPath(iconPath { moveTo(20f, 15f); lineTo(15f, 15f); lineTo(15f, 20f) }, tint, style = line)
                    drawPath(iconPath { moveTo(4f, 15f); lineTo(9f, 15f); lineTo(9f, 20f) }, tint, style = line)
                }

                PlayerGlyph.Lock, PlayerGlyph.Unlock -> {
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(5.5f, 10.5f),
                        size = Size(13f, 9.5f),
                        cornerRadius = CornerRadius(2.2f),
                        style = line,
                    )
                    drawPath(
                        iconPath {
                            moveTo(8.5f, 10.5f)
                            lineTo(8.5f, 8f)
                            arcTo(Rect(8.5f, 4.5f, 15.5f, 11.5f), 180f, 180f, false)
                            if (glyph == PlayerGlyph.Lock) lineTo(15.5f, 10.5f)
                        },
                        tint,
                        style = line,
                    )
                }

                PlayerGlyph.More -> {
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(3.5f, 3.5f),
                        size = Size(17f, 17f),
                        cornerRadius = CornerRadius(3.5f),
                        style = line,
                    )
                    drawPath(
                        iconPath {
                            moveTo(13.6f, 8.4f)
                            lineTo(10f, 12f)
                            lineTo(13.6f, 15.6f)
                        },
                        tint,
                        style = line,
                    )
                }

                PlayerGlyph.Captions -> {
                    drawRoundRect(
                        color = tint,
                        topLeft = Offset(3f, 5.5f),
                        size = Size(18f, 13f),
                        cornerRadius = CornerRadius(3f),
                        style = line,
                    )
                    drawLine(tint, Offset(6.8f, 10.6f), Offset(10.8f, 10.6f), strokeWidth = strokeWidth, cap = StrokeCap.Round)
                    drawLine(tint, Offset(13.2f, 10.6f), Offset(17.2f, 10.6f), strokeWidth = strokeWidth, cap = StrokeCap.Round)
                    drawLine(tint, Offset(6.8f, 14f), Offset(9.6f, 14f), strokeWidth = strokeWidth, cap = StrokeCap.Round)
                    drawLine(tint, Offset(11.6f, 14f), Offset(17.2f, 14f), strokeWidth = strokeWidth, cap = StrokeCap.Round)
                }

                PlayerGlyph.Sun -> {
                    drawCircle(tint, radius = 4f, center = Offset(12f, 12f), style = line)
                    for (i in 0 until 8) {
                        val angle = Math.toRadians(i * 45.0)
                        val dx = cos(angle).toFloat()
                        val dy = sin(angle).toFloat()
                        drawLine(
                            color = tint,
                            start = Offset(12f + dx * 6.8f, 12f + dy * 6.8f),
                            end = Offset(12f + dx * 9.2f, 12f + dy * 9.2f),
                            strokeWidth = strokeWidth,
                            cap = StrokeCap.Round,
                        )
                    }
                }

                PlayerGlyph.Volume -> {
                    drawPath(
                        iconPath {
                            moveTo(4f, 9.5f)
                            lineTo(8f, 9.5f)
                            lineTo(12.5f, 5.5f)
                            lineTo(12.5f, 18.5f)
                            lineTo(8f, 14.5f)
                            lineTo(4f, 14.5f)
                            close()
                        },
                        tint,
                        style = line,
                    )
                    drawPath(
                        iconPath {
                            moveTo(15.5f, 9f)
                            cubicTo(17.2f, 10.4f, 17.2f, 13.6f, 15.5f, 15f)
                        },
                        tint,
                        style = line,
                    )
                    drawPath(
                        iconPath {
                            moveTo(17.8f, 6.5f)
                            cubicTo(21f, 9.5f, 21f, 14.5f, 17.8f, 17.5f)
                        },
                        tint,
                        style = line,
                    )
                }
            }
        }
    }
}
```
