// ============================================================================
//  ВЕРСИЯ 21  (английский язык: главный экран и все окна)
//
//  Проверка, что файл новый:
//      EDIT_ENTER_MS = 460 — карточка правки входит медленнее
//      R.string.main_* / R.string.pay_* / R.string.backup_* — подписи из ресурсов
//      R.plurals.events_count — слово «событие» склоняется по языку
// ============================================================================
package ru.dnyushnik.app.ui.screens

import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.animation.AnimatedVisibility
import androidx.compose.animation.core.Animatable
import androidx.compose.animation.core.CubicBezierEasing
import androidx.compose.animation.core.FastOutSlowInEasing
import androidx.compose.animation.core.LinearEasing
import androidx.compose.animation.core.RepeatMode
import androidx.compose.animation.core.animateFloat
import androidx.compose.animation.core.animateFloatAsState
import androidx.compose.animation.core.infiniteRepeatable
import androidx.compose.animation.core.keyframes
import androidx.compose.animation.core.rememberInfiniteTransition
import androidx.compose.animation.core.tween
import androidx.compose.animation.expandVertically
import androidx.compose.animation.fadeIn
import androidx.compose.animation.fadeOut
import androidx.compose.animation.shrinkVertically
import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.BoxWithConstraints
import androidx.compose.foundation.border
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.clickable
import androidx.compose.foundation.gestures.detectTapGestures
import androidx.compose.foundation.gestures.FlingBehavior
import androidx.compose.foundation.gestures.ScrollScope
import androidx.compose.foundation.gestures.ScrollableDefaults
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.BasicTextField
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.alpha
import androidx.compose.ui.draw.clip
import androidx.compose.ui.draw.drawWithContent
import androidx.compose.ui.focus.onFocusEvent
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.BlendMode
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.CompositingStrategy
import androidx.compose.ui.graphics.SolidColor
import androidx.compose.ui.graphics.graphicsLayer
import androidx.compose.ui.graphics.luminance
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.platform.LocalConfiguration
import androidx.compose.ui.layout.onSizeChanged
import androidx.compose.ui.platform.LocalDensity
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.res.pluralStringResource
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.DpOffset
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewmodel.compose.viewModel
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.withTimeoutOrNull
import kotlinx.coroutines.launch
import androidx.compose.ui.platform.LocalFocusManager
import androidx.compose.ui.platform.LocalView
import androidx.compose.ui.window.Dialog
import androidx.compose.ui.window.DialogProperties
import androidx.compose.ui.window.DialogWindowProvider
import ru.dnyushnik.app.ui.components.DialogFontScale
import androidx.compose.ui.platform.LocalSoftwareKeyboardController
import ru.dnyushnik.app.BuildConfig
import ru.dnyushnik.app.R
import ru.dnyushnik.app.backup.BackupManager
import ru.dnyushnik.app.backup.ImportMode
import ru.dnyushnik.app.data.model.Event
import ru.dnyushnik.app.data.model.EventType
import ru.dnyushnik.app.data.settings.FREE_EVENT_LIMIT
import ru.dnyushnik.app.ui.components.AppDialog
import ru.dnyushnik.app.ui.components.LocalLanguageAnimate
import ru.dnyushnik.app.ui.components.LocalLanguagePreviousIsEnglish
import ru.dnyushnik.app.ui.components.AppDialogAction
import ru.dnyushnik.app.ui.components.EventCard
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.ui.unit.Density
import android.content.Intent
import android.net.Uri
import android.os.Build
import android.provider.Settings
import ru.dnyushnik.app.data.settings.PermissionState
import ru.dnyushnik.app.ui.components.PermissionPromptHost
import ru.dnyushnik.app.ui.theme.LocalAppFontScale
import ru.dnyushnik.app.viewmodel.AddOutcome
import ru.dnyushnik.app.viewmodel.MainViewModel
import ru.dnyushnik.app.viewmodel.SettingsViewModel
import ru.dnyushnik.app.viewmodel.SortOrder
import java.time.LocalDate
import kotlin.math.ceil

/**
 * ЦЕНА ПОЛНОЙ ВЕРСИИ — ОДНО МЕСТО.
 *
 * Раньше строка «Купить за 349 ₽» была склеена целиком в разметке окна, и цену
 * нельзя было ни перевести, ни взять из магазина. Теперь в ресурсах лежит только
 * каркас подписи («Купить за %1$s» / «Buy for %1$s»), а само значение подставляется
 * отсюда.
 *
 * Когда цена придёт из Google Play, менять нужно только эту строку — или подставлять
 * её в вызов вместо константы.
 */
private const val PRICE_TEXT = "349 ₽"

/**
 * Пауза перед волной после закрытия календаря, миллисекунды.
 *
 * 200 — столько же, сколько длится уход окна календаря (CLOSE_MS в CalendarScreen).
 * За это время календарь успевает погаснуть, и волна идёт по чистому экрану.
 * Больше — человек увидит пустой экран и решит, что список пропал.
 */
private const val CALENDAR_CLOSE_MS = 200L

/** Сколько миллисекунд блик идёт по названию слева направо. */
private const val SHIMMER_SWEEP_MS = 1200

/** Сколько миллисекунд после блика ничего не происходит (пауза перед следующим проходом). */
private const val SHIMMER_PAUSE_MS = 3000

/** Цвет блика в тёмной теме: буквы белые, поэтому блик тёмно-серый. */
private val ShimmerGleamDark = Color(0xFF4A4A4A)

/** Цвет блика в светлой теме: буквы чёрные, поэтому блик белый. */
private val ShimmerGleamLight = Color.White

/** Сколько миллисекунд длится появление одной карточки списка. */
private const val APPEAR_MS = 1400

/** Пауза после последнего изменения строки поиска перед показом результатов волной. */
private const val SEARCH_WAVE_DEBOUNCE_MS = 220L

/** Через сколько миллисекунд после предыдущей начинает появляться следующая карточка. */
private const val APPEAR_STEP_MS = 45

/**
 * После какой карточки очередь перестаёт растягиваться. Двадцатая и все следующие
 * появляются одновременно: иначе на длинном списке ожидание внизу тянулось бы секундами.
 */
private const val APPEAR_MAX_STEPS = 20

/** На сколько карточка приподнята в начале появления. */
private val APPEAR_RISE = 24.dp

/**
 * Пауза перед началом волны появления. За неё список успевает разложиться и нарисовать
 * первый кадр, поэтому все карточки стартуют одинаково.
 */
private const val APPEAR_LEAD_IN_MS = 120L

/**
 * Наименьший отрезок, за который карточка успевает проявиться: страхует от деления
 * на ноль у самых дальних карточек списка.
 */
private const val APPEAR_MIN_SPAN_MS = 120f

/*
 * ЗАКРЫТИЕ СПИСКА ПЕРЕД УДАЛЕНИЕМ.
 *
 * Раньше список в миг нажатия «Удалить» гас целиком, и только потом
 * проявлялся волной заново — выглядело как рывок. Теперь он сначала
 * складывается построчно вверх (строка за строкой, сверху вниз),
 * и лишь когда последняя погасла, показывается новый список волной.
 */

/** Сколько миллисекунд гаснет и уезжает вверх одна строка. */
private const val ROW_EXIT_MS = 200f

/** Через сколько миллисекунд после предыдущей начинает закрываться следующая строка. */
private const val ROW_EXIT_STEP_MS = 26

/** После какой строки очередь перестаёт растягиваться: остальные закрываются разом. */
private const val ROW_EXIT_MAX_STEPS = 16

/** На сколько строка приподнимается, пока гаснет. */
private val ROW_EXIT_RISE = 18.dp

/**
 * Полная длительность закрытия списка: задержка последней очереди плюс время
 * закрытия самой строки. По ней считается прогресс в graphicsLayer.
 */
private const val ROW_EXIT_TOTAL_MS = ROW_EXIT_MAX_STEPS * ROW_EXIT_STEP_MS + ROW_EXIT_MS

/*
 * РАСТВОРЕНИЕ СПИСКА В ХАОТИЧНЫЕ ТОЧКИ
 * (показывается при смене сортировки: прежний список съедают растущие точки, затем новый
 * проявляется волной). Приём тот же, что и в редакторе базы.
 */

/** Сколько миллисекунд длится растворение списка в точки. */
private const val DISSOLVE_MS = 380

/** Шаг сетки точек, в котором они лежат. Меньше — точки мельче и их больше. */
private val DISSOLVE_CELL = 16.dp

/** Насколько точка смещена от центра своей клетки, в долях шага сетки. */
private const val DISSOLVE_JITTER = 0.9f

/** Радиус точки в конце роста, в долях шага сетки. Больше единицы — соседние перекрываются. */
private const val DISSOLVE_RADIUS = 1.25f

/**
 * Какую долю анимации точка растёт. У ВСЕХ точек она одинаковая — этим и обеспечивается
 * ровный, читаемый фронт волны.
 */
private const val DISSOLVE_GROWTH = 0.28f

/**
 * Разброс задержки внутри ряда, в долях ШАГА РЯДА (не всей длительности).
 *
 * Здесь была причина «рассыпается сразу всё». Раньше разброс задавался долей от всей анимации
 * (0,25) и оказывался в разы больше шага между рядами: на списке в двадцать рядов шаг выходил
 * около 0,04, то есть в шесть раз меньше разброса. Точки верхних рядов просыпались раньше
 * нижних, и порядок терялся полностью.
 *
 * Теперь разброс — 0,6 шага и не может его превысить. Самая поздняя точка нижнего ряда
 * просыпается раньше самой ранней точки ряда выше: порядок снизу вверх держится при любой
 * длине списка. Внутри ряда точки всё равно идут вразнобой, поэтому край волны рваный.
 */
private const val DISSOLVE_ROW_JITTER = 0.6f

/** Устойчивое «случайное» число из 0..1 по индексу точки.
 *
 * Точки должны стоять на одних и тех же местах от кадра к кадру — иначе на экране будет
 * мельтешение вместо расплывающихся пятен. Поэтому берём не Random, а простую арифметику
 * по индексу: результат всегда один и тот же.
 */
private fun dissolveRand(index: Int, salt: Int): Float {
    var h = index * 374761393 + salt * 668265263
    h = (h xor (h shr 13)) * 1274126177
    h = h xor (h shr 16)
    return (h and 0x7FFFFFFF) / 2147483647f
}

/**
 * Растворение: содержимое стирается растущими точками СНИЗУ ВВЕРХ.
 *
 * Содержимое рисуется в отдельный слой (CompositingStrategy.Offscreen), и поверх него в ТОМ ЖЕ
 * слое вырезаются круги (BlendMode.Clear). Отдельный слой обязателен: без него вырезались бы
 * и подложка, и фон окна — на карточках появились бы сквозные дырки. Внутри слоя лежат и фон
 * карточки, и текст, поэтому исчезают они вместе.
 *
 * ПОРЯДОК РЯДОВ ГАРАНТИРОВАН. Задержка ряда считается по шагу: step = (1 - рост) / (рядов + разброс).
 * Разброс внутри ряда не превышает 0,6 шага, поэтому самая поздняя точка нижнего ряда просыпается
 * РАНЬШЕ самой ранней точки ряда выше. Это верно при любой длине списка и не зависит от подбора
 * «удачного» числа: порядок снизу вверх заложен в саму формулу.
 *
 * @param progress   от 0 (ничего не стёрто) до 1 (стёрто всё).
 * @param contentFraction какая часть поля списка занята карточками (1 — на всю высоту).
 */
private fun Modifier.dissolveToDots(
    progress: () -> Float,
    contentFraction: () -> Float
): Modifier = this
    .graphicsLayer(compositingStrategy = CompositingStrategy.Offscreen)
    .drawWithContent {
        drawContent()
        val p = progress()
        if (p <= 0f) return@drawWithContent
        // В конце стираем разом весь слой: так не остаётся недоетых пикселей.
        if (p >= 1f) {
            drawRect(color = Color.Black, blendMode = BlendMode.Clear)
            return@drawWithContent
        }
        val cellPx = DISSOLVE_CELL.toPx()
        val cols = ceil(size.width / cellPx).toInt()
        val rows = ceil(size.height / cellPx).toInt()
        /*
         * Волна идёт только по области, где реально лежат карточки, а не по всему полю списка.
         * Под последней карточкой часто остаётся больше половины экрана: если тянуть фронт на всё
         * поле, пустые ряды забирают половину задержек на себя, и карточки успевают раствориться
         * почти одновременно. Поэтому фронт сжат до области с содержимым.
         */
        val band = (rows * contentFraction().coerceIn(0.05f, 1f)).toInt().coerceIn(2, rows.coerceAtLeast(2))
        val lastRow = (band - 1).coerceAtLeast(1)
        /*
         * Шаг задержки на один ряд. Весь путь снизу вверх вместе с разбросом укладывается
         * в (1 - рост), поэтому последняя точка догоняет свой рост ровно к концу анимации.
         */
        val step = (1f - DISSOLVE_GROWTH) / (lastRow + DISSOLVE_ROW_JITTER)
        val jitter = step * DISSOLVE_ROW_JITTER
        for (r in 0 until rows) {
            /*
             * Нижний ряд области получает задержку 0 и уходит первым, верхний — наибольшую.
             * Ряды ниже области (пустое место под списком) приравнены к нижнему: стираются первыми,
             * но они пустые, и глаз этого не замечает.
             */
            val base = (lastRow - r.coerceAtMost(lastRow)) * step
            for (c in 0 until cols) {
                val i = r * cols + c
                val delay = base + dissolveRand(i, 1) * jitter
                /*
                 * Рост у всех точек одинаковый по времени, поэтому фронт виден как фронт.
                 * Раньше каждая точка делилась на свой остаток (p - delay) / (1 - delay):
                 * верхние вырастали мгновенно, нижние вяло — вместо волны получалась каша.
                 */
                val local = ((p - delay) / DISSOLVE_GROWTH).coerceIn(0f, 1f)
                if (local <= 0f) continue
                val radius = cellPx * DISSOLVE_RADIUS * local
                if (radius < 1f) continue
                val jx = (dissolveRand(i, 2) - .5f) * cellPx * DISSOLVE_JITTER
                val jy = (dissolveRand(i, 3) - .5f) * cellPx * DISSOLVE_JITTER
                drawCircle(
                    color = Color.Black,
                    radius = radius,
                    center = Offset(c * cellPx + cellPx / 2f + jx, r * cellPx + cellPx / 2f + jy),
                    blendMode = BlendMode.Clear
                )
            }
        }
    }

/**
 * Коричневый акцент приложения. В тёмной теме синий цвет темы читается плохо,
 * поэтому выбранный фильтр выделяется этим коричневым.
 */
private val FilterAccentDark = Color(0xFFFFB37A)

/*
 * ДВИЖЕНИЕ КАРТОЧКИ ПРАВКИ.
 *
 * Было: 300 мс вход, 300 мс выход, масштаб 0,92, подъём 28 dp, кривая FastOutSlowInEasing.
 * На глаз это читалось как рывок. Причина не только в 300 мс: за такое время карточка
 * успевала измениться по масштабу всего на 8 %, а глаз такой малый ход не замечает —
 * видит только появление. Отсюда ощущение «вспыхнула».
 *
 * Стало: дольше, больше ход по масштабу и подъёму, мягче кривая.
 *
 * 460 и 400 мс — это заметно, но не медленно: человек не ждёт, а видит движение.
 * Дальше 600 мс уже начинает раздражать при частом открытии карточки.
 *
 * Выход короче входа намеренно: закрытие не должно заставлять ждать. Разница
 * в 60 мс достаточна, чтобы уход читался мягче, но не тянулся.
 *
 * EDIT_MIN_SCALE 0,86 вместо 0,92 — ход 14 % вместо 8 %. Это главное, что даёт
 * ощущение плавности: движение видно, а не угадывается.
 *
 * EDIT_RISE 40 dp вместо 28 — карточка заметнее «поднимается» на место.
 */
private const val EDIT_ENTER_MS = 460
private const val EDIT_EXIT_MS = 400
private const val EDIT_MIN_SCALE = 0.86f
private val EDIT_RISE = 40.dp

/**
 * Кривая движения карточки правки.
 *
 * FastOutSlowInEasing — стандартная кривая Material, но у неё разгон занимает около
 * трети времени. На коротком отрезке это читается как толчок в начале.
 *
 * Здесь разгон мягкий и короткий, а торможение длинное и пологое: карточка выплывает
 * и останавливается без ощущения удара. Значения близки к CSS-кривой ease.
 *
 * ЧТО МЕНЯТЬ, ЕСЛИ НУЖНО ИНАЧЕ:
 *   (0.4f, 0f, 0.2f, 1f)   — резче, как было;
 *   (0.2f, 0f, 0.1f, 1f)   — ещё мягче в начале, дольше тормозит;
 *   (0.15f, 0.5f, 0.1f, 1f) — с лёгким «догоном»: сначала медленно, потом быстрее.
 */
private val EDIT_EASING = CubicBezierEasing(0.24f, 0f, 0.12f, 1f)

/**
 * Отступ от верха экрана до верхнего края карточки правки.
 *
 * Карточка держится на одном месте — сразу под панелью с заголовком — и не сдвигается
 * при открытии клавиатуры: клавиатура поднимается снизу и до верха экрана не достаёт.
 *
 * 72 dp — это высота панели с заголовком плюс небольшой просвет.
 * Мало или много — меняется только это число.
 */
private val EDIT_TOP_GAP = 72.dp

/**
 * Плотность затемнения под карточкой правки.
 *
 * 0.55 — то же значение, что у окон приложения (SCRIM_MAX_ALPHA в AppDialog.kt).
 * Одинаковая плотность во всех слоях, иначе карточка правки выглядела бы
 * «светлее» или «темнее» остальных окон.
 */
private const val EDIT_SCRIM_ALPHA = 0.55f


/**
 * Предельная высота карточки правки от высоты экрана. Высокая карточка упирается
 * в этот предел и прокручивается внутри себя, поэтому кнопки не уезжают за край.
 */
private const val EDIT_MAX_HEIGHT_FRACTION = 0.92f

/*
 * ФОН ПРИЛОЖЕНИЯ — ФОТОГРАФИЯ.
 *
 * Картинки лежат в res/drawable под именами bg_dark и bg_light.
 * bg_dark  — тёмная фотография (ноутбук и кофе на дереве), показывается в ТЁМНОЙ теме.
 * bg_light — светлая фотография (бумага и листья), показывается в СВЕТЛОЙ теме.
 *
 * Имя ресурса пишется только строчными латинскими буквами, цифрами и знаком подчёркивания.
 * Заглавные буквы, пробелы и точки в имени недопустимы — сборка их не примет.
 */

/**
 * Яркость фона, когда в базе есть события или открыто окно.
 *
 * Здесь фотография уходит на второй план: список событий и окна — это работа,
 * ради которой приложение и открыли, а фон лишь задаёт настроение. 0,22 — примерно
 * пятая часть яркости: картинку видно, но она ничего не перебивает.
 *
 * Мало или много — меняется только это число. Больше — фон заметнее, меньше — глуше.
 */
private const val BACKGROUND_DIM = 0.22f

/**
 * Яркость фона, когда событий в базе нет.
 *
 * Единица означает «показать фотографию как есть»: в пустой базе она и есть главное, что видит человек на экране, и её незачем скрывать.
 */
private const val BACKGROUND_FULL = 1f

/**
 * Яркость фоновой картинки в СВЕТЛОЙ теме. ОДНО ЧИСЛО, без анимации.
 *
 * 0,55 — картинка видна сразу и всегда одинаково: ни до загрузки, ни после
 * она не меняется. Меняться ей нечем — значение берётся напрямую, минуя анимацию,
 * и не зависит ни от загрузки базы, ни от пустого списка.
 *
 * Нужно светлее или глуше — меняйте только это число:
 *     0,22 — едва различимый фон, как в тёмной теме;
 *     0,55 — сейчас: снимок виден, но не спорит со списком;
 *     1,00 — во всю яркость, как на пустом экране.
 *
 * Больше яркость светлой темы НИГДЕ не задаётся — только здесь.
 */
private const val BACKGROUND_LIGHT_ALPHA = 0.55f

/**
 * За сколько миллисекунд фон переходит между ярким и приглушённым состоянием.
 *
 * Переход занимает почти полсекунды и идёт по той же кривой, что и остальные движения
 * в приложении. Мгновенная смена читалась бы как рывок: человек успевал бы поймать
 * момент, когда картинка скачком темнеет.
 */
private const val BACKGROUND_FADE_MS = 450

/** Цвет выделения фильтра: в тёмной теме коричневый, в светлой — цвет темы. */
@Composable
private fun filterAccent(): Color =
    if (MaterialTheme.colorScheme.background.red < .5f) FilterAccentDark
    else MaterialTheme.colorScheme.primary

@OptIn(ExperimentalMaterial3Api::class)
@Composable
// Добавление и редактирование живут прямо здесь, карточкой EventCard: отдельного экрана
// для этого нет. Наверх уходят только настройки и запрос прокрутки к нужному событию.
fun MainScreen(onOpenSettings: () -> Unit, onOpenDatabaseEditor: () -> Unit = {}, databaseEditorOpen: Boolean = false, reopenBackupDialog: Boolean = false, onBackupDialogReopened: () -> Unit = {}, scrollToEventId: Long? = null, onScrollToEventHandled: () -> Unit = {}, waveDelayMs: Long = 0L, onBackgroundBrightChange: (Boolean) -> Unit = {}, viewModel: MainViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    val isLoading by viewModel.isLoading.collectAsStateWithLifecycle()

    /*
     * ОТЛАДОЧНЫЙ ТУМБЛЕР ЛИМИТА.
     *
     * В релизной сборке всегда false — переключатель в окне базы не рисуется.
     * Здесь читается один раз на экран: значение меняется только из этого же окна.
     */
    val debugLimitOn by viewModel.debugLimitOn.collectAsStateWithLifecycle()
    var menuExpanded by remember { mutableStateOf(false) }
    val sortFocusManager = LocalFocusManager.current
    val sortKeyboard = LocalSoftwareKeyboardController.current
    /*
     * ШИРИНЫ ДЛЯ ВЫРАВНИВАНИЯ ВЫПАДАЮЩЕГО СПИСКА.
     *
     * Нужны, чтобы правый край меню встал ровно под правым краем подписи сортировки,
     * а не уезжал в сторону.
     *
     * Почему нельзя задать смещение числом: ширина подписи зависит от выбранного
     * пункта и от размера шрифта, а ширина меню — от самой длинной подписи внутри.
     * Оба числа известны только после отрисовки, поэтому измеряем их на месте.
     *
     * Смещение = ширина подписи минус ширина меню. При равных ширинах смещение ноль,
     * при более широком меню — отрицательное, и меню уходит влево, оставаясь
     * правым краем на одной вертикали с подписью.
     */
    var sortAnchorWidth by remember { mutableStateOf(0.dp) }
    var sortMenuWidth by remember { mutableStateOf(0.dp) }
    val sortDensity = LocalDensity.current
    var editingId by remember { mutableStateOf<Long?>(null) }
    var addingEvent by remember { mutableStateOf(false) }
    // Дата, выбранная долгим нажатием в календаре. null — обычное добавление (+).
    var addDate by remember { mutableStateOf<LocalDate?>(null) }
    var calendarOpen by remember { mutableStateOf(false) }
    // Флаг «редактирование началось из календаря»: после сохранения, отмены или удаления
    // главный экран снова показывает календарь, а не список событий.
    var calendarReturn by remember { mutableStateOf(false) }
    // Карточка события открыта из календаря (после Сохранить/Отмена).
    // Нужен, чтобы «Изменить» → «Сохранить» снова возвращало в карточку, а не в список.
    var detailsFromCalendar by remember { mutableStateOf(false) }
    /*
     * ПРАВКА ОТКРЫТА ИЗ КАРТОЧКИ СОБЫТИЯ (а не из календаря).
     *
     * Нужен, чтобы «Отмена» и «Сохранить» возвращали в ту же карточку события,
     * из которой человек пришёл. Раньше оба действия всегда уводили в список:
     * флаг calendarReturn покрывал только путь «календарь → правка», и путь
     * «список → карточка события → правка» терял карточку.
     */
    var detailsReturn by remember { mutableStateOf(false) }
    /*
     * ПРАВКА ОТКРЫТА ИЗ КАЛЕНДАРЯ.
     *
     * Нужно, чтобы понять, куда возвращаться после правки: в карточку события
     * или в список. Календарь при этом не закрывается — карточка правки теперь
     * отдельное окно и ложится поверх него сама.
     *
     * Флаг взводится по «Изменить» и снимается, когда возвращаемся в календарь.
     */
    var editingFromCalendar by remember { mutableStateOf(false) }
    // Показываемый месяц календаря живёт здесь. Иначе при закрытии календаря на время
    // редактирования его состояние терялось и после возврата открывался текущий месяц.
    val today = remember { LocalDate.now() }
    var calendarYear by remember { mutableStateOf(today.year) }
    var calendarMonth by remember { mutableStateOf(today.monthValue) }
    val listState = rememberLazyListState()
    val editScroll = rememberScrollState()
    val scope = rememberCoroutineScope()
    val context = LocalContext.current

    /*
     * ОКНА РАЗРЕШЕНИЙ ПОКАЗЫВАЕТ ТОЛЬКО ПОМОЩНИК.
     *
     * Раньше здесь было отдельное окно полноэкранного разрешения
     * (FullscreenPrompt). Оно спрашивало то же самое, что и помощник, и два окна
     * могли встать друг на друга. Окно удалено вместе с файлом FullscreenPrompt:
     * остался единственный механизм — PermissionPromptHost ниже.
     *
     * Строки fullscreen_prompt_* тоже удалены из обеих локализаций.
     */

    /*
     * ViewModel настроек нужен ровно для одного: включить «Будить экран» из окна
     * первого запуска тем же вызовом, что и переключатель в настройках.
     *
     * Почему не свой ключ в настройках: тогда галочка в настройках осталась бы
     * выключенной, а окно считало бы, что включило. Два места с одним значением
     * расходятся — и человек снова получает шторку вместо полного экрана.
     *
     * viewModel() вернёт тот же экземпляр, что и экран настроек: тип один,
     * хранилище в Android на тип одно.
     */
    val settingsViewModel: SettingsViewModel = viewModel()


    /*
     * ПОМОЩНИК РАЗРЕШЕНИЙ.
     *
     * Показывается, когда не хватает разрешения на уведомления, точные будильники
     * или полноэкранный показ. Какие именно шаги показать, решает PermissionState:
     * при первой установке — всё, чего не хватает; после обновления — только
     * потерянное; при обычном запуске — ничего.
     *
     * «Будить экран» включается через тот же SettingsViewModel, что и переключатель
     * в настройках: одно значение, одно место.
     */
    PermissionPromptHost(
        onEnableWakeScreen = { settingsViewModel.setWakeScreen(true) }
    )

    var backupDialog by remember { mutableStateOf(false) }
    // ID события, для которого открыто общее с календарём окно деталей.
    var eventDetailsId by remember { mutableStateOf<Long?>(null) }
    // Идёт ли сейчас запись нового события в базу (см. addInlineEvent в MainViewModel).
    val addInFlight by viewModel.addInFlight.collectAsStateWithLifecycle()
    /*
     * ИДЁТ ОБРАЩЕНИЕ К МАГАЗИНУ.
     *
     * Нужно только окну оплаты: пока запрос не вернулся, кнопка покупки показывает ожидание
     * и не даёт нажать второй раз. Само состояние живёт в MainViewModel (purchaseInProgress).
     */
    val purchaseInProgress by viewModel.purchaseInProgress.collectAsStateWithLifecycle()

    /*
     * ОШИБКА ОПЛАТЫ — ОТДЕЛЬНО ОТ ПЛАШКИ.
     *
     * Раньше текст ошибки уходил в uiState.backupMessage, а он рисуется
     * плашкой ВНИЗУ экрана. Окно оплаты — отдельное окно поверх экрана,
     * поэтому плашка оказывалась под ним: человек нажимал «Купить», не видел
     * ничего, кнопка снова становилась активной — и он жал второй раз.
     *
     * Теперь текст приходит сюда и рисуется прямо в окне, над кнопками.
     */
    val paywallError by viewModel.paywallError.collectAsStateWithLifecycle()

    /*
     * НАЧАЛО ДОБАВЛЕНИЯ С ПРОВЕРКОЙ ПРЕДЕЛА.
     *
     * Раньше предел проверялся только при СОХРАНЕНИИ: человек нажимал «+», заполнял
     * имя и дату, жал галочку — и только тут узнавал, что нужно платить. Работа
     * впустую.
     *
     * Теперь проверка стоит на входе, до открытия карточки. Предела нет — карточка
     * открывается как обычно. Предел достигнут — сразу окно полной версии.
     *
     * Считаем по uiState.allEvents: это уже отфильтрованный список, в бесплатной
     * версии в нём не больше FREE_EVENT_LIMIT записей. Проверка proUnlocked обязательна:
     * у купивших в этом списке лежит вся база, и без неё окно вылезало бы у них.
     */
    val startAdding: () -> Unit = {
        if (uiState.proUnlocked || uiState.allEvents.size < FREE_EVENT_LIMIT) {
            addDate = null
            addingEvent = true
            editingId = null
        } else {
            viewModel.showPaywall()
        }
    }
    /*
     * Добавление с датой из календаря. Карточка открывается поверх календаря,
     * calendarReturn возвращает в календарь после Сохранить или Отмена
     * (тот же механизм, что у правки из календаря).
     */
    val startAddingOnDate: (LocalDate) -> Unit = { date ->
        if (uiState.proUnlocked || uiState.allEvents.size < FREE_EVENT_LIMIT) {
            addDate = date
            addingEvent = true
            editingId = null
            calendarReturn = true
        } else {
            viewModel.showPaywall()
        }
    }
    /*
     * Чем закончилась попытка добавления. Нужно, чтобы не закрывать карточку вслепую:
     * при срабатывании предела в 10 событий запись не создаётся, и форма должна остаться
     * открытой с введёнными данными, а не уехать вниз, оставив человека без результата.
     */
    val addOutcome by viewModel.addOutcome.collectAsStateWithLifecycle()
    /*
     * Окно «Сохранить под своим названием».
     *
     * Отдельное окно, а не строка в окне базы: человеку нужно место, куда писать,
     * и он должен видеть, что получится в итоге. В окне базы для этого нет ни поля,
     * ни места — там четыре кнопки.
     */
    var saveNameDialog by remember { mutableStateOf(false) }
    var backupName by remember { mutableStateOf("") }

    /*
     * Снимки чисел для окон.
     *
     * Окно живёт в разметке ещё секунду после закрытия, пока проигрывается анимация.
     * Если бы текст брал число напрямую из базы, при удалении всех событий в этот момент
     * успевало мелькнуть «Удалено 0 событий». Поэтому число запоминается в момент
     * открытия окна и дальше не меняется.
     */
    var backupCountSnapshot by remember { mutableStateOf(0) }

    // Содержимое выбранного файла ждёт здесь, пока пользователь не выберет режим загрузки.
    var pendingImportJson by remember { mutableStateOf<String?>(null) }
    // Снимок содержимого файла для окна выбора режима — по той же причине, что и числа.
    var importJsonSnapshot by remember { mutableStateOf<String?>(null) }
    var importCountSnapshot by remember { mutableStateOf(0) }
    /*
     * ЖДЁМ ОКОНЧАНИЯ ЗАГРУЗКИ БАЗЫ, ЧТОБЫ ПУСТИТЬ ВОЛНУ.
     *
     * Волну нельзя запускать по нажатию «Объединить»: запись в базу идёт в отдельной
     * корутине, и список в этот момент ещё старый. Флаг поднимается при нажатии,
     * а волну пускает эффект ниже — когда от базы пришло сообщение о результате.
     */
    var importWavePending by remember { mutableStateOf(false) }

    val importLauncher = rememberLauncherForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
        val text = uri?.let { context.contentResolver.openInputStream(it)?.bufferedReader()?.readText() }
        if (text != null) {
            // Событий в базе нет — терять нечего, спрашивать не о чем: сразу загрузка.
            if (uiState.allEvents.isEmpty()) {
                viewModel.importBackup(text, ImportMode.OVERWRITE)
            } else {
                importJsonSnapshot = text
                importCountSnapshot = uiState.allEvents.size
                pendingImportJson = text
            }
        } else {
            // Файл не выбран: пользователь закрыл выбор стрелкой «назад».
            backupCountSnapshot = uiState.allEvents.size
            backupDialog = true
        }
    }

    /** Открывает окно базы, запоминая число событий на этот момент. */
    fun openBackupDialog() {
        backupCountSnapshot = uiState.allEvents.size
        backupDialog = true
    }

    /*
     * Состояние слоя карточки правки объявлено здесь, ДО волны появления списка.
     * Если правку закрыли с возвратом в календарь, волна не проигрывается: она прошла бы
     * за календарём, и к его закрытию список стоял бы уже готовым — без поочерёдного появления.
     * Эффект волны должен знать, ушла ли карточка с экрана (editRendered == false),
     * а порядок объявлений в Compose-функции — обычный порядок Kotlin: что объявлено
     * раньше, то доступно и дальше.
     */
    var editRendered by remember { mutableStateOf(false) }
    var editSettled by remember { mutableStateOf(false) }
    val editProgress = remember { Animatable(0f) }

    /*
     * Билет волны. Число растёт при каждом нажатии кнопки в карточке правки —
     * «Сохранить», «Отмена» или «Удалить». Эффект волны стоит на нём в ключах, поэтому
     * список проявляется поочерёдно после любой из трёх кнопок, а не только после
     * того, как карточка ушла с экрана.
     */
    var waveTicket by remember { mutableStateOf(0) }

    /*
     * Список, который СЕЙЧАС нарисован, и сортировка, для которой он построен.
     *
     * Обычно здесь ровно то же, что в uiState.events. Расхождение бывает только на время
     * растворения: новый порядок приходит из ViewModel сразу, но показать его раньше нельзя —
     * растворяться должен ПРЕЖНИЙ список, иначе эффект бьёт не по тому, что видно.
     */
    var shownEvents by remember { mutableStateOf(uiState.events) }
    var shownOrder by remember { mutableStateOf(uiState.sortOrder) }
    /** Идёт ли сейчас растворение: пока да, список не подменяем. */
    var dissolving by remember { mutableStateOf(false) }

    /*
     * Куда вернуть список, когда карточка закроется.
     * pendingScrollId — прокрутить к конкретному событию: правка уже существующего.
     */
        var pendingScrollId by remember { mutableStateOf<Long?>(null) }

    /**
     * ПРОКРУТКА БЕЗ ВОЛНЫ.
     *
     * ViewModel после сохранения правки просит прокрутить список к изменённой
     * записи. Эффект прокрутки трактовал это как «список нужен заново»: гасил
     * прозрачность в ноль и запускал волну. Отсюда жалоба «нажал Сохранить —
     * список исчез и появился волной».
     *
     * true — это сохранение правки: список уже на фоне, его надо только
     * прокрутить. Волну запускает лишь добавление нового события, где список
     * действительно меняется.
     */
    var scrollWithoutWave by remember { mutableStateOf(false) }

    /*
     * Анимация появления списка.
     *
     * Animatable создаётся заново на каждый «билет волны» (remember(waveTicket)). Это ключевой момент:
     * раньше объект жил один на всё окно, и в кадре, где список уже перестроился под новую сортировку,
     * строки читали старое значение 1 — то есть мелькали во всю непрозрачность, и только потом
     * приходил сброс. Теперь новый объект рождается со значением 0, поэтому строки невидимы
     * ровно с того кадра, в котором появился новый порядок, и сразу начинают проявляться волной.
     */
    /*
     * Ключи анимации: билет волны И выбранная сортировка.
     *
     * Сортировка нужна здесь не для красоты. Новый порядок приходит из ViewModel и рисуется
     * в СВОЁМ кадре, а LaunchedEffect с waveTicket++ успевает выполниться только после этого кадра.
     * Пока сортировки не было в ключах, в том кадре строки читали старое значение 1 — то есть
     * показывалась готовая непрозрачная простыня: это и был «мелькнувший старый список».
     * Теперь при смене сортировки анимация рождается заново прямо в этом же кадре со значением 0,
     * поэтому список гаснет мгновенно, без промежуточного показа.
     */
    val appear = remember(waveTicket, waveDelayMs) { Animatable(0f) }

    /** Растворение списка в точки: 0 — список цел, 1 — стёрт целиком. */
    val dissolve = remember { Animatable(0f) }

    /*
     * ПЛАВНОЕ ЗАТУХАНИЕ СПИСКА ПРИ ОТКРЫТИИ КАРТОЧКИ ДОБАВЛЕНИЯ.
     *
     * Значение берётся напрямую из addingEvent, поэтому в первом же кадре после нажатия «+»
     * оно равно 1 и сразу начинает плавно идти к 0: строки гаснут и уезжают вверх
     * параллельно с появлением карточки. Раньше здесь стоял мгновенный ноль по флагу
     * в LaunchedEffect — эффект срабатывает уже после кадра, поэтому список успевал
     * пропасть и вернуться, отсюда мигание.
     */
    val addFade by animateFloatAsState(
        targetValue = if (addingEvent) 0f else 1f,
        animationSpec = tween(ROW_EXIT_TOTAL_MS.toInt(), easing = LinearEasing),
        label = "add_fade"
    )

    /*
     * С КАКОЙ СТРОКИ НАЧИНАЕТСЯ ВОЛНА.
     *
     * Отсчёт задержки появления идёт не от начала списка, а от этой строки. Строки выше
     * считаются уже показанными: они стоят над началом волны и в кадр не попадают.
     * 0 — обычный случай (загрузка, смена сортировки): волна сверху вниз.
     */
    var waveAnchor by remember { mutableStateOf(0) }

    // Поиск: запоминаем текст, для которого уже можно показывать результаты.
    // Пока пользователь продолжает ввод, результаты остаются прозрачными.
    var searchWaveQuery by remember { mutableStateOf(uiState.searchQuery) }

    /*
     * ЗАПРОС ВОЛНЫ ЕЩЁ НЕ ГОТОВ.
     *
     * true — карточка правки уже ушла с экрана, но список показывать нельзя: ждём, пока
     * запись появится в базе (добавление) или исчезнет из неё (удаление), и пока список
     * не встанет на нужное место. Пока флаг поднят, эффект волны не запускается, поэтому
     * старый список перед волной не мелькает.
     */
    var waveGate by remember { mutableStateOf(false) }

    /*
     * ЗАКРЫТИЕ СПИСКА ПЕРЕД УДАЛЕНИЕМ.
     *
     * collapseBusy поднят, пока список складывается построчно. Пока он поднят,
     * shownEvents НЕ обновляется: удалённая строка остаётся на экране и гаснет
     * вместе с остальными. Без этого строка исчезала бы мгновенно, а список
     * прыгал бы вверх ещё до начала анимации.
     *
     */
    var collapseBusy by remember { mutableStateOf(false) }

    /*
     * Прогресс закрытия списка: 0 — строки на месте, 1 — все погасли.
     *
     * Объект ОДИН на всё окно, без пересоздания по «билету». Так сделано
     * намеренно: animateTo запускается из обычного обработчика нажатия,
     * и если бы Animatable создавался заново на каждый запуск, лямбда
     * держала бы ссылку на старый объект, а graphicsLayer читал бы новый —
     * анимация просто не была бы видна.
     */
    val exit = remember { Animatable(0f) }

    /** Какое событие ждём после удаления и на какую позицию вернуть список (-1 — не задана). */
    var pendingDeleteId by remember { mutableStateOf<Long?>(null) }
    var pendingDeleteAnchor by remember { mutableStateOf(-1) }
    // Идёт ли растворение от нажатия на логотип. Гасит повторные нажатия и не даёт
    // запустить вторую волну поверх незаконченной.
    var logoWaveBusy by remember { mutableStateOf(false) }
    // Задержка нужна только на первый проигрыш после возврата из настроек, потом сбрасывается.
    var pendingWaveDelay by remember { mutableStateOf(waveDelayMs) }
    // Фиксируем изменение параметра от AppNavigation. Волна должна ждать задержку только один раз,
    // а не при каждом последующем waveTicket, пока экран настроек не откроют снова.
    var observedWaveDelay by remember { mutableStateOf(waveDelayMs) }
    // Пока календарь открыт, список скрыт (appear = 0). Иначе при закрытии календаря
    // на один кадр мелькнул бы прежний список до того, как волна его сбросит.
    LaunchedEffect(calendarOpen) { if (calendarOpen) appear.snapTo(0f) }
    LaunchedEffect(eventDetailsId) {
        // Под окном деталей оставляем весь список видимым: диалог затемнит его сам.
        // После закрытия список сразу вернётся к обычной яркости без новой волны.
        if (eventDetailsId != null) appear.snapTo(1f)
    }
    /*
     * ОКНО «БАЗА СОБЫТИЙ»: список под ним ведёт себя так же, как под календарём
     * и настройками.
     *
     * Пока окно открыто — список скрыт (appear = 0), поэтому под окном не видно
     * прежнего содержимого. Когда окно закрывается — список накатывается волной.
     *
     * Считаем вместе два случая: само окно «База событий» (backupDialog) и экран
     * «Редактор базы», который из него открывается (databaseEditorOpen). Пока открыт
     * любой из них, список скрыт; волна идёт только после закрытия обоих.
     *
     * Отслеживаем ПЕРЕХОД «открыто -> закрыто», а не текущее значение: иначе волна
     * запускалась бы при первом построении экрана, когда окна никто не открывал.
     */
    /*
     * ПАУЗА ПЕРЕД ВОЛНОЙ ПОСЛЕ ЗАКРЫТИЯ КАЛЕНДАРЯ.
     *
     * Раньше календарь просто исчезал, и волна стартовала в тот же кадр. Список
     * успевал проявиться, пока окно календаря ещё доигрывало закрытие, — волны
     * не было видно вовсе.
     *
     * Теперь ловим переход «открыт -> закрыт» и запускаем волну с задержкой
     * CALENDAR_CLOSE_MS. За неё календарь успевает уйти с экрана, и список
     * проявляется уже на чистом фоне — так же, как после настроек.
     */
    var wasOverlayOpen by remember { mutableStateOf(false) }
    LaunchedEffect(backupDialog, databaseEditorOpen) {
        if (backupDialog || databaseEditorOpen) {
            wasOverlayOpen = true
            appear.snapTo(0f)
        } else if (wasOverlayOpen) {
            wasOverlayOpen = false
            // Окно закрылось: список накатывается волной, как после календаря.
            waveTicket++
        }
    }

    LaunchedEffect(uiState.loaded, isLoading, uiState.allEvents.isNotEmpty(), calendarOpen, databaseEditorOpen, backupDialog, waveTicket, waveDelayMs, waveGate, addingEvent, editingId) {
        // Волна идёт в двух случаях: после первой загрузки базы и заново после того,
        // как карточка правки полностью ушла с экрана. Второй случай ловит билет волны
        // waveTicket: он растёт при нажатии любой кнопки в карточке.
        // Список событий в ключах СОЗНАТЕЛЬНО не указан: он меняется по нескольку раз
        // на старте, и раньше каждая перемена обрывала уже начатую анимацию на середине.
        // Загружаемся по uiState.loaded, а не по отдельному isLoading StateFlow.
        // Оба отражают одну загрузку, но независимая подписка на isLoading могла переключиться
        // раньше кадра с первым списком: волна тогда заканчивалась на пустом списке.
        if (waveDelayMs != observedWaveDelay) {
            observedWaveDelay = waveDelayMs
            pendingWaveDelay = waveDelayMs
        }
        /*
         * ПОКА КАЛЕНДАРЬ ОТКРЫТ, СПИСОК СТОИТ СКРЫТЫМ.
         *
         * Раньше эффект при calendarOpen просто выходил, не трогая appear.
         * А appear оставался в 1f с прошлого показа — то есть список лежал
         * под календарём во всю яркость.
         *
         * Календарь закрывается с затуханием 200 мс. Всё это время он становится
         * прозрачнее, и сквозь него проступал готовый список. Потом эффект
         * сбрасывал appear в 0 и запускал волну — отсюда «список виден, пропадает,
         * накатывается волной».
         *
         * Теперь appear сбрасывается в 0 ещё при открытом календаре. К началу
         * закрытия список уже прозрачен, и видна только волна.
         */
        if (calendarOpen) {
            appear.snapTo(0f)
            return@LaunchedEffect
        }
        /*
         * ПОКА ОТКРЫТА КАРТОЧКА ПРАВКИ ИЛИ ДОБАВЛЕНИЯ, ВОЛНУ НЕ ЗАПУСКАЕМ.
         *
         * Иначе эффект при каждом перезапуске делает appear.snapTo(0f), ждёт первую строку
         * и снова гонит appear к 1f. На экране это «список появился и исчез» поверх плавного
         * затухания. Список в это время гасит только addFade, а возвращает его закрытие карточки.
         *
         * addingEvent и editingId стоят в ключах, поэтому после закрытия карточки эффект
         * перезапустится и обычная волна снова заработает.
         */
        if (addingEvent || editingId != null) return@LaunchedEffect
        // Ждём запись в базе — список в это время должен оставаться скрытым.
        if (waveGate) return@LaunchedEffect
        if (uiState.loaded && !isLoading && uiState.allEvents.isNotEmpty() && !calendarOpen && !databaseEditorOpen && !backupDialog) {
            appear.snapTo(0f)
            /*
             * Не запускаем таймер на пустом/ещё не измеренном списке. Ждём, пока LazyColumn
             * действительно разместит первую видимую карточку. Иначе анимация могла закончиться
             * до появления карточек из базы, после чего они рисовались сразу целиком.
             */
            val firstRowPlaced = withTimeoutOrNull(5_000L) {
                snapshotFlow { listState.layoutInfo.visibleItemsInfo.isNotEmpty() }
                    .first { it }
            } == true
            if (firstRowPlaced && shownEvents.isNotEmpty()) {
                val waitMs = pendingWaveDelay
                delay(waitMs + APPEAR_LEAD_IN_MS)
                pendingWaveDelay = 0L
                appear.animateTo(1f, tween(APPEAR_MS, easing = FastOutSlowInEasing))
            }
        }
    }

    // Карточка редактирования может быть вызвана из списка или календаря.
    // Для нового события используется та же EventCard, но отдельный начальный объект.
    // allEvents важно для событий из календаря: текущий фильтр главного списка
    // не должен мешать открыть редактирование.
    val editingEvent = uiState.allEvents.firstOrNull { it.id == editingId }
    val newEventDraft = remember(addingEvent) {
        if (addingEvent) Event(
            id = 0L,
            firstName = "",
            lastName = "",
            eventType = EventType.BIRTHDAY,
            day = today.dayOfMonth,
            month = today.monthValue,
            year = null
        ) else null
    }
    val activeEvent = editingEvent ?: newEventDraft
    // Карточка правки плавно затухает после закрытия: держим последнее значение на это время.
    val keptEditEvent = remember { mutableStateOf(activeEvent) }
    /*
     * ПРИЗНАК «ЭТО НОВОЕ СОБЫТИЕ» ТОЖЕ ДЕРЖИМ НА ВРЕМЯ ЗАТУХАНИЯ.
     *
     * Здесь была причина пустой карточки в чужой расцветке сразу после нажатия
     * «Сохранить» при добавлении события.
     *
     * Разбор по шагам. Карточка EventCard объявляет свои поля так:
     *     var firstValue by remember(event.id, isNew) { ... }
     * То есть при смене ЛЮБОГО из двух ключей поля создаются заново, пустыми.
     *
     * После сохранения нового события addingEvent становится false, и в разметке
     * карточки стояло isNew = addingEvent. Ключ менялся с (0, true) на (0, false):
     *   — поля сбрасывались к пустым, потому что у нового события в базе ещё нет
     *     имени, есть только пустой черновик;
     *   — заголовок менялся с «Новое событие» на «Редактирование»;
     *   — тип брался из пустого черновика (день рождения), а не из сохранённого
     *     события, — отсюда другая расцветка.
     * Всё это успевало мелькнуть за время затухания, пока карточка уезжает вниз.
     *
     * Теперь на время затухания берётся последнее значение флага — то же, с каким
     * карточку и заполняли. Ключ не меняется, содержимое остаётся на месте,
     * и карточка просто гаснет.
     */
    val keptEditIsNew = remember { mutableStateOf(addingEvent) }
    LaunchedEffect(activeEvent) {
        if (activeEvent != null) {
            keptEditEvent.value = activeEvent
            keptEditIsNew.value = addingEvent
        }
    }
    val displayEvent = activeEvent ?: keptEditEvent.value
    // Пока карточка жива — флаг живой; при затухании — замороженный.
    val displayIsNew = if (activeEvent != null) addingEvent else keptEditIsNew.value
    val editing = editingId != null || addingEvent

    /*
     * ПАУЗА ПЕРЕД ВОЛНОЙ ПОСЛЕ ЗАКРЫТИЯ КАЛЕНДАРЯ.
     *
     * Раньше календарь просто исчезал, и волна стартовала в тот же кадр. Список
     * успевал проявиться, пока окно календаря ещё доигрывало закрытие, — волны
     * не было видно вовсе.
     *
     * Теперь ловим переход «открыт -> закрыт» и запускаем волну с задержкой
     * CALENDAR_CLOSE_MS. За неё календарь успевает уйти с экрана, и список
     * проявляется уже на чистом фоне — так же, как после настроек.
     *
     * БЛОК СТОИТ ЗДЕСЬ, А НЕ ВЫШЕ, и это обязательно: он проверяет editing,
     * а в Kotlin имя видно только после строки, где оно объявлено. Выше по файлу
     * была ошибка сборки «Unresolved reference: editing».
     */
    var wasCalendarOpen by remember { mutableStateOf(false) }
    LaunchedEffect(calendarOpen) {
        if (calendarOpen) {
            wasCalendarOpen = true
        } else if (wasCalendarOpen) {
            wasCalendarOpen = false
            // В календарь вернулись ради правки — волну запустит закрытие карточки.
            if (!editing) {
                waveAnchor = 0
                pendingWaveDelay = CALENDAR_CLOSE_MS
                waveTicket++
            }
        }
    }

    /*
     * ИТОГ ДОБАВЛЕНИЯ ПРИХОДИТ ОТ БАЗЫ, А НЕ ОТ НАЖАТИЯ КНОПКИ.
     *
     * Карточка правки закрывается только тогда, когда запись действительно создалась.
     * Иначе порядок был такой: карточка уезжает вниз, список стоит скрытым (waveGate),
     * а запрос на запись всё ещё идёт — человек видел пустоту и рывок.
     *
     * При BLOCKED (предел в 10 событий) и FAILED карточка остаётся открытой с введёнными
     * данными: список возвращается волной на прежнее место, данные не теряются.
     */
    LaunchedEffect(addOutcome) {
        when (addOutcome) {
            AddOutcome.ADDED -> {
                addingEvent = false
                editingId = null
                viewModel.clearAddOutcome()
            }
            AddOutcome.BLOCKED, AddOutcome.FAILED -> {
                // Форма открыта. Список не показываем: человек продолжает заполнять карточку.
                waveGate = false
                viewModel.clearAddOutcome()
            }
            AddOutcome.NONE -> Unit
        }
    }

    LaunchedEffect(editingId, uiState.events) {
        if (editingId != null && editingEvent == null && !isLoading) editingId = null
    }
    // После закрытия формы, открытой из календаря, возвращаем тот же календарный месяц.
    LaunchedEffect(editing, addingEvent) {
        if (!editing && calendarReturn) { calendarReturn = false; calendarOpen = true }
    }
    /*
     * Карточка правки показывается анимацией только после того, как календарь ушёл с экрана.
     *
     * Когда правка открывается из календаря, карточка становится видимой ЗА календарём:
     * её появление проигрывалось, пока календарь ещё закрывал экран, и к моменту его ухода
     * карточка уже стояла на месте — открытие читалось как рывок. Теперь она не рисуется,
     * пока календарь открыт, и вход проигрывается после его ухода.
     *
     * Список событий при этом не мелькает: editing уже true, поэтому список не строится.
     */
    /*
     * КАРТОЧКА ПРАВКИ ПОЯВЛЯЕТСЯ В ТОМ ЖЕ КАДРЕ, ЧТО И ЗАКРЫТИЕ СОБЫТИЯ.
     *
     * Раньше здесь стоял LaunchedEffect(editing), который поднимал отдельный флаг
     * editRevealed. Эффект срабатывает ПОСЛЕ кадра, поэтому окно карточки правки
     * создавалось на кадр-два позже закрытия карточки события. В этот промежуток
     * на экране не было ни одного окна с затемнением — календарь на мгновение
     * светлел. Отсюда вспышка при нажатии «Изменить».
     *
     * Теперь флаг не нужен: условие берётся напрямую из editing. Окно карточки
     * правки создаётся в том же кадре, где убирается окно события. Одно затемнение
     * сменяется другим без промежутка — ровно так, как работает обратный переход
     * из правки в событие.
     */
    val editRevealed = editing

    /*
     * Возврат к списку по системной кнопке «назад»: «назад» на карточке должен вести себя
     * как «Отмена» — вернуть к списку, а не закрывать приложение.
     * Условие !calendarOpen нужно, чтобы обработчик не мешал календарю.
     */
    androidx.activity.compose.BackHandler(enabled = editing && !calendarOpen) {
        addingEvent = false
        editingId = null
        // «Назад» закрывает карточку так же, как крестик: список остаётся на фоне.
    }

    /*
     * СМЕНА СОРТИРОВКИ: прежний список растворяется в точки, затем новый появляется волной.
     *
     * Почему не просто «показать новый и запустить волну». Новый порядок приходит из ViewModel
     * и рисуется сразу. Если начать растворение в этот момент, растворяться будет УЖЕ новый
     * список — эффект ударит не по тому, что человек видит. Поэтому прежний порядок придерживаем
     * в shownEvents: на экране он, его и съедают точки. И только когда точки добрались до конца,
     * подменяем содержимое и запускаем волну появления.
     *
     * Этот же эффект держит shownEvents в согласии с данными при всех прочих изменениях
     * (поиск, добавление, правка, удаление): порядок там не меняется, поэтому подмена мгновенная.
     *
     * Ключ — ТОЛЬКО sortOrder. Если бы в ключах были и events, и sortOrder, то ViewModel,
     * пересчитав список, перезапускал бы эффект посреди растворения и показывал новый порядок сразу.
     * Актуальные данные берутся через rememberUpdatedState.
     */
    val latestEvents by rememberUpdatedState(uiState.events)
    LaunchedEffect(uiState.sortOrder) {
        if (shownOrder == uiState.sortOrder) return@LaunchedEffect
        shownOrder = uiState.sortOrder
        dissolving = true
        val previous = shownEvents
        if (previous.isEmpty()) {
            shownEvents = latestEvents
            dissolving = false
            waveAnchor = 0
            listState.scrollToItem(0)
            waveTicket++
            return@LaunchedEffect
        }
        // Список уже едет к конкретному событию после сохранения — перебивать растворением нельзя.
        if (uiState.scrollToEventId != null) {
            shownEvents = latestEvents
            dissolving = false
            return@LaunchedEffect
        }
        if (previous == latestEvents) {
            shownOrder = uiState.sortOrder
            dissolving = false
            waveAnchor = 0
            listState.scrollToItem(0)
            waveTicket++
            return@LaunchedEffect
        }
        // Растворяем именно старый shownEvents: список остаётся на экране до конца растворения.
        dissolve.snapTo(0f)
        dissolve.animateTo(1f, tween(DISSOLVE_MS, easing = LinearEasing))
        appear.snapTo(0f)
        shownEvents = latestEvents
        dissolve.snapTo(0f)
        dissolving = false
        waveAnchor = 0
        listState.scrollToItem(0)
        waveTicket++
    }

    /*
     * ВОЛНА ПОСЛЕ УДАЛЕНИЯ.
     *
     * Ждём, пока удалённая запись действительно исчезнет из списка, и пока список
     * сложится построчно. Затем подставляем новый набор и запускаем одну волну
     * от текущей позиции вниз.
     */
    LaunchedEffect(pendingDeleteId) {
        val id = pendingDeleteId ?: return@LaunchedEffect
        var attempts = 0
        while (attempts < 50) {
            if (uiState.events.none { it.id == id }) break
            delay(30)
            attempts++
        }
        val anchor = pendingDeleteAnchor
        pendingDeleteId = null
        pendingDeleteAnchor = -1

        /*
         * ХВОСТ УХОДИТ В ОТДЕЛЬНУЮ КОРУТИНУ — ТАК НАДЁЖНЕЕ.
         *
         * Строки выше меняют pendingDeleteId, а он стоит в ключах этого
         * LaunchedEffect. Compose перезапустит эффект, и всё, что ниже,
         * оказалось бы оборванным на середине. В scope экрана такой
         * опасности нет: корутина живёт, пока жив экран.
         */
        scope.launch {
            /*
             * ЖДЁМ, ПОКА СПИСОК СЛОЖИТСЯ ПОСТРОЧНО.
             *
             * Запись уже удалена из базы, но на экране ещё лежит старое
             * содержимое: collapseBusy держит shownEvents от подмены.
             * Как только последняя строка погаснет, ставим новый набор.
             *
             * Сторож на случай, если анимацию не запустили (удаление
             * пришло из другого места): не ждём дольше полутора секунд.
             */
            var waited = 0
            while (collapseBusy && waited < 1500) {
                delay(20)
                waited += 20
            }
            collapseBusy = false
            shownEvents = uiState.events
            listState.scrollToItem(0)

            if (uiState.events.isEmpty()) {
                waveGate = false
                return@launch
            }
            /*
             * СТРОКИ НЕ ПОДНИМАЕМ К НАЧАЛУ СПИСКА.
             *
             * Раньше здесь стоял scrollToItem(anchor): список принудительно
             * возвращался на ту же ПОЗИЦИЮ, но строки уже сдвинулись на одну
             * вверх — верхняя карточка менялась, и это читалось как рывок.
             *
             * Правильно: оставить прокрутку там, где она есть. LazyColumn
             * сам держит привязку по индексу, поэтому после исчезновения
             * строки список остаётся на том же месте, просто без удалённой
             * записи. Прокрутка нужна только если позиция неизвестна
             * (anchor < 0 — вызов не из списка).
             */
            pendingScrollId = null
            if (anchor < 0) listState.scrollToItem(0)
            waveAnchor = listState.firstVisibleItemIndex
            appear.snapTo(0f)
            waveTicket++
            waveGate = false
        }
    }

    /*
     * ЗАПУСК ЗАКРЫТИЯ СПИСКА.
     *
     * Вызывается из обработчика «Удалить» — и из карточки события, и из
     * карточки правки. Порядок важен: сначала поднимаем collapseBusy и
     * запускаем анимацию, чтобы строки начали гаснуть сразу после нажатия,
     * и уже следом уходит запрос в базу.
     *
     * Анимация идёт сама по себе: она не ждёт ответа базы. Если база
     * ответит медленнее, чем идёт закрытие, новый список подставит
     * эффект удаления — он ждёт появления записи в uiState.events.
     */
    fun startCollapse() {
        collapseBusy = true
        scope.launch {
            exit.snapTo(0f)
            exit.animateTo(1f, tween(ROW_EXIT_TOTAL_MS.toInt(), easing = LinearEasing))
            /*
             * Закрытие закончилось. Снимаем флаг — эффект удаления увидит
             * это и подставит новый список. Сам флаг снимаем здесь, а не
             * в эффекте: анимация не должна зависеть от того, успела ли
             * база ответить.
             */
            collapseBusy = false
        }
    }

    /*
     * Фильтр обновляет набор событий. Если изменился только набор данных, сохраняем прежнее
     * поведение. Если меняется поисковый запрос, строки скрыты до окончания паузы ввода
     * (см. searchWaveQuery в alpha карточки), чтобы новый результат не мелькнул без анимации.
     */
    LaunchedEffect(uiState.events, uiState.searchQuery, collapseBusy) {
        if (dissolving || shownOrder != uiState.sortOrder) return@LaunchedEffect

        /*
         * ПОКА СПИСОК СКЛАДЫВАЕТСЯ, НОВЫЙ НАБОР НЕ ПОДСТАВЛЯЕМ.
         *
         * Запись уже удалена из базы, но на экране она ещё гаснет вместе
         * с остальными строками. Подмена списка здесь оборвала бы анимацию
         * на середине. Новый набор подставит эффект удаления, когда
         * закрытие закончится.
         */
        if (collapseBusy) return@LaunchedEffect

        val wasEmpty = shownEvents.isEmpty()
        shownEvents = uiState.events

        // Не запускаем эту волну, пока поисковая строка ещё меняется.
        // Её запустит отдельный эффект после debounce.
        if (uiState.searchQuery == searchWaveQuery && wasEmpty && uiState.events.isNotEmpty()) {
            waveAnchor = 0
            appear.snapTo(0f)
            waveTicket++
        }
    }

    /*
     * Поиск: ждём 220 мс после последнего изменения текста. Каждое новое нажатие
     * отменяет предыдущую задержку. После паузы прокручиваем к началу и запускаем
     * существующую волну появления результатов.
     */
    LaunchedEffect(uiState.searchQuery) {
        val query = uiState.searchQuery
        if (query == searchWaveQuery) return@LaunchedEffect

        delay(SEARCH_WAVE_DEBOUNCE_MS)
        if (uiState.searchQuery != query) return@LaunchedEffect

        waveAnchor = 0
        if (!waveGate && uiState.scrollToEventId == null) {
            if (uiState.events.isNotEmpty()) {
                appear.snapTo(0f)
                listState.scrollToItem(0)
                searchWaveQuery = query
                waveTicket++
            } else {
                // Совпадений нет. Синхронизируем запрос, чтобы следующий ввод начал новый цикл.
                searchWaveQuery = query
                appear.snapTo(1f)
            }
        }
    }
    /*
     * Автопрокрутка к событию после сохранения в карточке — и при создании нового,
     * и при правке существующего.
     *
     * Почему с ожиданием. Кнопка сохранения сначала просит ViewModel записать событие
     * в базу, и запрос на прокрутку приходит РАНЬШЕ, чем список успевает обновиться:
     * в uiState.events нового события ещё нет. Раньше запрос в этот момент
     * безусловно стирался — прокрутка не происходила вообще, и казалось, что событие
     * не сохранилось. (Оно сохранялось: база его писала, но показывала старая позиция.)
     *
     * Теперь запрос живёт до победы: ждём появления события в списке и подчищаем
     * запрос только после удачной прокрутки. Есть потолок по времени — 1,5 с, — чтобы
     * запрос не висел вечно, если событие удалили в другом месте.
     */
    LaunchedEffect(uiState.scrollToEventId, uiState.events) {
        val id = uiState.scrollToEventId ?: return@LaunchedEffect

        /*
         * СОХРАНЕНИЕ ПРАВКИ: ПРОКРУТКА БЕЗ ВОЛНЫ.
         *
         * Прокрутку сделает отдельный эффект по pendingScrollId — он ждёт, пока
         * карточка догаснет. Здесь только снимаем запрос, чтобы не гасить список
         * и не запускать волну: список всё это время виден за карточкой.
         */
        if (scrollWithoutWave) {
            scrollWithoutWave = false
            viewModel.clearScrollToEventId()
            return@LaunchedEffect
        }

        var attempts = 0
        var index = -1
        while (attempts < 50) {
            index = uiState.events.indexOfFirst { it.id == id }
            if (index >= 0) break
            delay(30)
            attempts++
        }
        if (index < 0) {
            // Запись не появилась (предел в 10 событий или сбой базы): показываем список как есть.
            viewModel.clearScrollToEventId()
            waveGate = false
            waveAnchor = 0
            waveTicket++
            return@LaunchedEffect
        }

        /*
         * ПОРЯДОК ВАЖЕН.
         *
         * 1. Список без анимации встаёт так, чтобы новая запись оказалась у верхнего края.
         *    Всё, что было выше, уходит за кадр — волна пойдёт от новой записи вниз.
         * 2. Начало волны переносим на её позицию, чтобы верхние строки не ждали своей очереди.
         * 3. Волна запускается уже после установки позиции, поэтому рывка не видно.
         * 4. Снимаем waveGate последним: список показывается волной, а не рывком.
         */
        listState.scrollToItem(index)
        waveAnchor = index
        appear.snapTo(0f)
        waveTicket++
        waveGate = false
        viewModel.clearScrollToEventId()
    }
    /*
     * СТРАХОВКА ОТ ЗАВИСШЕГО СПИСКА.
     *
     * Если запись в базу не состоялась (сработал предел в 10 событий, окно оплаты, сбой
     * базы), прокрутки не будет и waveGate остался бы поднятым — список не показался бы
     * никогда. Ловим этот случай: запись уже не идёт, а просьбы о прокрутке нет.
     */
    LaunchedEffect(uiState.scrollToEventId, addInFlight) {
        if (waveGate && !addInFlight && uiState.scrollToEventId == null) {
            appear.snapTo(0f)
            waveGate = false
            waveAnchor = 0
            waveTicket++
        }
    }
    // Автопрокрутка к событию после возврата с экрана добавления или редактирования.
    LaunchedEffect(scrollToEventId, uiState.events) { val id = scrollToEventId ?: return@LaunchedEffect; val index = uiState.events.indexOfFirst { it.id == id }; if (index >= 0) { listState.animateScrollToItem(index); onScrollToEventHandled() } }

    /*
     * Прокрутка списка после того, как карточка правки закрылась.
     *
     * Порядок выдержан намеренно: сначала карточка гаснет (EDIT_EXIT_MS), затем список
     * раскладывается и волна делает первый шаг (APPEAR_LEAD_IN_MS), и только потом идёт
     * прокрутка. Если запустить её раньше, позиции элементов ещё старые: список
     * проматывается неточно, и нужная карточка остаётся за кадром.
     */
    LaunchedEffect(editing, waveTicket) {
        if (editing) return@LaunchedEffect
        if (pendingScrollId == null) return@LaunchedEffect
        delay(EDIT_EXIT_MS + APPEAR_LEAD_IN_MS + 80L)
        run {
            val id = pendingScrollId
            val index = uiState.events.indexOfFirst { it.id == id }
            if (index >= 0) listState.animateScrollToItem(index)
        }
        pendingScrollId = null
    }

    // Возврат из «Редактора базы» крестиком: снова открываем окно «База событий».
    LaunchedEffect(reopenBackupDialog) {
        if (reopenBackupDialog) {
            openBackupDialog()
            onBackupDialogReopened()
        }
    }

    /**
     * ГАСИТ СПИСОК ПЕРЕД ЗАГРУЗКОЙ БАЗЫ.
     *
     * Нажали «Объединить» или «Перезаписать» — список плавно уходит и остаётся скрытым
     * (waveGate) до прихода ответа от базы. Без этого между нажатием и волной на экране
     * на мгновение появлялся готовый список, и волна шла уже по нему.
     *
     * Затухание короткое, 220 мс, — столько же, сколько окно уезжает. Глаз не успевает
     * заметить пустоты: окно ещё закрывается, а списка под ним уже нет.
     */
    fun startImportWave() {
        importWavePending = true
        scope.launch {
            appear.animateTo(0f, tween(220, easing = LinearEasing))
            /*
             * Проверка обязательна: если ответ базы пришёл быстрее затухания, волна
             * уже запущена и список показан. Поднятый здесь waveGate погасил бы его
             * заново, и он висел бы скрытым до страховки.
             */
            if (importWavePending) waveGate = true
            /*
             * Страховка. Если ответ от базы почему-то не придёт, список не должен
             * остаться скрытым навсегда: через шесть секунд показываем его как есть.
             */
            delay(6_000L)
            if (waveGate) {
                importWavePending = false
                waveAnchor = 0
                appear.snapTo(0f)
                waveTicket++
                waveGate = false
            }
        }
    }

    val snackbar = remember { SnackbarHostState() }
    LaunchedEffect(uiState.backupMessage) {
        val message = uiState.backupMessage ?: return@LaunchedEffect
        /*
         * ВОЛНА ПОСЛЕ ЗАГРУЗКИ БАЗЫ.
         *
         * Сообщение от базы приходит тогда, когда записи уже вставлены, — значит, список
         * новый. Ждём ещё CALENDAR_CLOSE_MS, столько же, сколько после закрытия календаря:
         * за это время окно выбора режима успевает уехать, и волна идёт по чистому фону.
         *
         * Список при этом уже скрыт: его погасил обработчик нажатия «Объединить» или
         * «Перезаписать» (см. startImportWave). Без этого был виден рывок — готовый
         * список мелькал целиком, и только потом по нему проходила волна.
         *
         * Корутina запускается в scope экрана, а не внутри LaunchedEffect: ниже сообщение
         * очищается, эффект перезапускается, и его дочерние корутины оборвались бы
         * на середине анимации.
         */
        if (importWavePending) {
            importWavePending = false
            scope.launch {
                delay(CALENDAR_CLOSE_MS)
                if (uiState.events.isNotEmpty()) {
                    waveAnchor = 0
                    listState.scrollToItem(0)
                    appear.snapTo(0f)
                    waveTicket++
                }
                waveGate = false
            }
        }
        snackbar.showSnackbar(message)
        viewModel.clearBackupMessage()
    }
    /*
     * ЯРКИЙ ФОН ИЛИ ПРИГЛУШЁННЫЙ.
     *
     * Ярким фон бывает ровно в одном случае: база пуста и ничего не открыто — ни окна,
     * ни карточки правки, ни календаря, ни меню сортировки. Тогда фотография и есть
     * содержимое экрана, и её видно в полную силу.
     *
     * Во всех случаях, кроме подтверждённо пустой базы без открытых окон, фон приглушён.
     * Во время загрузки он тоже остаётся приглушённым: при непустой базе яркость не прыгает
     * ни при появлении route, ни при старте волны.
     */
    val noOverlayOpen =
        !editing && !calendarOpen && !menuExpanded && eventDetailsId == null &&
        !backupDialog && !saveNameDialog && pendingImportJson == null
    val backgroundBright = !isLoading && uiState.allEvents.isEmpty() && noOverlayOpen

    // Весь экран завёрнут в Box: окна и карточка рисуются поверх списка, а не подменяют его.
    Box(Modifier.fillMaxSize()) {

        // Фото рисует AppNavigation под всеми экранами. Здесь только передаём яркость наверх.
        LaunchedEffect(backgroundBright) { onBackgroundBrightChange(backgroundBright) }

        // Календарь открывается поверх экрана на всю ширину и высоту.
        if (calendarOpen) {
            CalendarOverlay(
                events = uiState.allEvents,
                shownYear = calendarYear,
                shownMonth = calendarMonth,
                onShownMonthChange = { year, month -> calendarYear = year; calendarMonth = month },
                onAddOnDate = startAddingOnDate,
                onDismiss = {
                    /*
                     * СБРОС ВОЛНЫ — СИНХРОННО, В ТОМ ЖЕ КАДРЕ.
                     *
                     * Календарь закрывается анимацией 200 мс: всё это время
                     * calendarOpen ещё true, и строки списка скрыты по alpha.
                     *
                     * Но onDismiss вызывается ПОСЛЕ анимации. В этот момент
                     * calendarOpen становится false, и alpha строк начинает
                     * зависеть от appear. А appear остался в 1f с прошлого показа:
                     * список мгновенно проступает во всю яркость, и только потом
                     * эффект сбрасывает его в 0 и запускает волну.
                     *
                     * appear создаётся как remember(waveTicket), поэтому рост
                     * waveTicket пересоздаёт его нулевым ПРЯМО В ЭТОМ ЖЕ проходе
                     * композиции. Промежутка со старым значением не остаётся.
                     *
                     * waveAnchor = 0 — волна начинается с первой строки.
                     */
                    waveAnchor = 0
                    waveTicket++
                    calendarOpen = false
                    calendarReturn = false
                },

                // onPrepareEdit приходит СРАЗУ по нажатию «Изменить», пока календарь ещё
                // закрывает экран: карточка собирается под календарём, а calendarReturn
                // запоминает, что после правок нужно вернуться в календарь.
                onPrepareEdit = { id ->
                    /*
                     * «ИЗМЕНИТЬ» — КАЛЕНДАРЬ НЕ ЗАКРЫВАЕМ.
                     *
                     * Карточка правки теперь отдельное окно и ляжет поверх календаря
                     * сама. calendarReturn запоминает, что после правки нужно вернуться
                     * в календарь, а не в список.
                     */
                    calendarReturn = true
                    editingId = id
                },
                /*
                 * ВЫЗЫВАТЬСЯ БОЛЬШЕ НЕ ДОЛЖНО.
                 *
                 * Раньше календарь закрывался именно здесь, по этому колбэку.
                 * Теперь карточка правки — отдельное окно и ложится поверх календаря,
                 * поэтому закрывать его не нужно.
                 *
                 * Параметр оставлен для совместимости: если он когда-нибудь вызовется,
                 * календарь всё равно останется на экране.
                 */
                onEditEvent = { },
                /*
                 * УДАЛЕНИЕ ИЗ КАРТОЧКИ СОБЫТИЯ В КАЛЕНДАРЕ.
                 *
                 * После удаления календарь остаётся открытым: человек продолжает
                 * смотреть месяц, а не выпадает в список. Волна списку не нужна —
                 * он под календарём и всё равно не виден.
                 */
                onDeleteEvent = { event -> viewModel.deleteEvent(event) }
            )
        }

        val detailsEvent = eventDetailsId?.let { id -> uiState.allEvents.firstOrNull { it.id == id } }
        /*
         * ФОН ПОД КАРТОЧКОЙ СОБЫТИЯ ИЗ КАЛЕНДАРЯ.
         *
         * Карточка события — тоже окно Dialog, поэтому она перекрывает и список,
         * и снимок календаря под ним. Снимок лежит ниже, в слое содержимого экрана,
         * и виден в просветах затемнения окна — фон читается как календарь.
         */
        if (detailsEvent != null) {
            EventDetailsDialog(
                date = eventDetailsDate(detailsEvent),
                events = listOf(detailsEvent),
                dark = MaterialTheme.colorScheme.background.luminance() < .5f,
                // Подложка начинает открываться на 45 мс раньше конца ухода карточки.
                /*
                 * ПОДЛОЖКА НАЧИНАЕТ ОТКРЫВАТЬСЯ ТОЛЬКО ПОСЛЕ УХОДА КАРТОЧКИ.
                 *
                 * Было 45L: затемнение списка начинало спадать за 45 мс до конца ухода
                 * карточки. Для самого списка это было незаметно, но снаружи список
                 * уже был виден — и волна появления стартовала раньше, чем карточка
                 * успевала уйти. На глаз это читалось как «волна прошла под карточкой».
                 *
                 * 0 — обычное закрытие: карточка уходит полностью, затем подложка
                 * плавно гаснет, и только потом начинается волна. Это то же поведение,
                 * что в календаре, поэтому окно ведёт себя одинаково в обоих местах.
                 */
                revealUnderlyingEarlyMs = 0L,
                // Фон уже затемнён снимком календаря — второе затемнение не нужно.
                /*
                 * ОДНА ПЛОТНОСТЬ НА ВСЕ КАРТОЧКИ В КАЛЕНДАРЕ.
                 *
                 * Карточка события и карточка правки должны затемнять календарь
                 * одинаково, иначе при переходах яркость прыгает. Значение
                 * CALENDAR_BACKDROP_DIM задано в CalendarScreen.kt.
                 *
                 * Правка из списка (не из календаря) остаётся на системном 0.32.
                 */
                windowDim = if (detailsFromCalendar) CALENDAR_BACKDROP_DIM else 0.32f,
                onEdit = { event ->
                    eventDetailsId = null
                    calendarReturn = detailsFromCalendar
                    // Открыли из списка через карточку события — после правки вернёмся в неё.
                    detailsReturn = !detailsFromCalendar
                    editingId = event.id
                },
                onClose = {
                    /*
                     * ЗАКРЫЛИ КАРТОЧКУ СОБЫТИЯ, ОТКРЫТУЮ ИЗ КАЛЕНДАРЯ, — ВОЗВРАЩАЕМСЯ В КАЛЕНДАРЬ.
                     *
                     * Так замыкается цепочка: календарь → событие → правка → событие → календарь.
                     * Снимок при этом больше не нужен: настоящее окно календаря откроется заново,
                     * показывая уже обновлённые данные. Если оставить снимок, он перекрыл бы
                     * календарь старым состоянием.
                     */
                    val backToCalendar = detailsFromCalendar
                    eventDetailsId = null
                    detailsFromCalendar = false
                    if (backToCalendar) {
                        /*
                         * СНИМОК НЕ ГАСИМ ЗДЕСЬ.
                         *
                         * calendarOpen = true только просит открыть окно календаря —
                         * оно появляется следующим кадром. Если погасить снимок в этом
                         * же кадре, между карточкой и календарём успевает мелькнуть
                         * список событий: он рисуется, гаснет, и только потом встаёт
                         * календарь. Снимок снимает эффект по calendarOpen, уже после
                         * того как окно календаря на экране.
                         */
                        calendarOpen = true
                    }
                },
                /*
                 * УДАЛЕНИЕ ПРЯМО ИЗ КАРТОЧКИ СОБЫТИЯ.
                 *
                 * Действие то же, что у кнопки в карточке правки: запоминаем позицию
                 * списка, скрываем его (waveGate) и запускаем волну уже после того,
                 * как записи не станет в базе. Логика волны описана в эффекте
                 * LaunchedEffect(pendingDeleteId).
                 */
                onDelete = { deleting ->
                    /*
                     * УДАЛЕНИЕ ИЗ КАРТОЧКИ СОБЫТИЯ, ОТКРЫТОЙ ИЗ КАЛЕНДАРЯ: ВОЗВРАЩАЕМСЯ В КАЛЕНДАРЬ.
                     * Там уже работает растворение метки удалённого дня.
                     */
                    val backToCalendar = detailsFromCalendar
                    eventDetailsId = null
                    detailsFromCalendar = false
                    if (backToCalendar) {
                        // Снимок снимает эффект по calendarOpen — после появления календаря.
                        calendarOpen = true
                    }
                    pendingDeleteAnchor = listState.firstVisibleItemIndex
                    pendingDeleteId = deleting.id
                    /*
                     * СНАЧАЛА ЗАКРЫВАЕМ СПИСОК, ПОТОМ УДАЛЯЕМ.
                     *
                     * Порядок важен: startCollapse поднимает collapseBusy,
                     * поэтому пришедший следом новый набор не подменит
                     * shownEvents и не оборвёт анимацию. Волну запустит
                     * эффект удаления, когда последняя строка погаснет.
                     */
                    startCollapse()
                    viewModel.deleteEvent(deleting)
                    editingId = null
                }
            )
        }

        Scaffold(
            containerColor = Color.Transparent,
            /*
             * ОФОРМЛЕНИЕ СООБЩЕНИЯ ВНИЗУ ЭКРАНА.
             *
             * Раньше здесь стоял SnackbarHost без своей разметки, и сообщение выглядело
             * как серая системная плашка Material: другой формы и другого цвета, чем всё
             * приложение. Теперь это карточка в стиле приложения — та же поверхность,
             * то же скругление 22 dp и та же тонкая рамка, что у карточек настроек.
             */
            snackbarHost = {
                SnackbarHost(snackbar) { data ->
                    Snackbar(
                        modifier = Modifier
                            .padding(horizontal = 14.dp, vertical = 10.dp)
                            .border(
                                BorderStroke(1.dp, MaterialTheme.colorScheme.outline.copy(alpha = .5f)),
                                RoundedCornerShape(22.dp)
                            ),
                        shape = RoundedCornerShape(22.dp),
                        containerColor = MaterialTheme.colorScheme.surface,
                        contentColor = MaterialTheme.colorScheme.onSurface
                    ) {
                        Row(verticalAlignment = Alignment.CenterVertically) {
                            Icon(
                                Icons.Default.CheckCircle,
                                contentDescription = null,
                                modifier = Modifier.size(20.dp),
                                tint = MaterialTheme.colorScheme.primary
                            )
                            Spacer(Modifier.width(10.dp))
                            Text(
                                data.visuals.message,
                                fontSize = 14.sp,
                                lineHeight = 19.sp,
                                color = MaterialTheme.colorScheme.onSurface
                            )
                        }
                    }
                }
            },
            topBar = { TopAppBar(title = { ShimmeringTitle(onClick = {
                // Нажатие на логотип: список растворяется точками снизу вверх, затем
                // появляется волной с первого события. Прокрутка к началу — мгновенная
                // и делается ПОКА СПИСОК СТЁРТ, поэтому рывка не видно.
                /*
                 * ЛОГОТИП РАБОТАЕТ ТОЛЬКО КОГДА СПИСОК ПРОКРУЧЕН.
                 *
                 * Смысл нажатия — «вернуться к началу списка и показать его заново».
                 * Когда список и так стоит на первой записи (или на второй), возвращаться
                 * некуда: человек видит рассыпание и ту же самую волну, то есть ничего
                 * не меняется, только тратится время.
                 *
                 * Поэтому первые две карточки — мёртвая зона: нажатие там игнорируется.
                 * Начиная с третьей строки жест снова работает.
                 */
                val logoUsable = listState.firstVisibleItemIndex >= LOGO_MIN_SCROLLED_ITEMS
                if (!editing && !dissolving && !logoWaveBusy && logoUsable) scope.launch {
                    logoWaveBusy = true
                    // Прежний список показываем целиком: растворение идёт по видимому содержимому.
                    appear.snapTo(1f)
                    dissolve.snapTo(0f)
                    dissolve.animateTo(1f, tween(DISSOLVE_MS, easing = LinearEasing))
                    // Точки съели список. Под ним уже ничего не видно, поэтому прокрутка
                    // к первой записи происходит мгновенно и незаметно.
                    listState.scrollToItem(0)
                    dissolve.snapTo(0f)
                    // Волну запускает тот же эффект, что и при загрузке: растёт билет волны.
                    // К началу списка уже прокручено выше, начало волны — первая строка.
                    waveAnchor = 0
                    waveTicket++
                    logoWaveBusy = false
                }
            }) }, actions = { IconButton(onClick = { if (!editing) startAdding() }, enabled = !editing) { Icon(Icons.Default.Add, stringResource(R.string.main_add)) }; IconButton(onClick = { if (!editing) { calendarYear = today.year; calendarMonth = today.monthValue; calendarOpen = true } }, enabled = !editing) { Icon(Icons.Default.CalendarMonth, stringResource(R.string.main_calendar)) }; IconButton(onClick = { if (!editing) openBackupDialog() }, enabled = !editing) { Icon(Icons.Default.Save, stringResource(R.string.main_backup)) }; IconButton(onClick = { if (!editing) onOpenSettings() }, enabled = !editing) { Icon(Icons.Default.Settings, stringResource(R.string.main_settings)) } }, colors = TopAppBarDefaults.topAppBarColors(containerColor = Color.Transparent)) }) { padding ->
            Column(Modifier.fillMaxSize().padding(padding).padding(horizontal = 12.dp)) {
                /*
                 * РАЗМЕРЫ ТЕКСТА БОЛЬШЕ НЕ УМЕНЬШАЮТСЯ ПРИ КРУПНОМ ШРИФТЕ.
                 *
                 * Здесь стояла компенсация: (15f * minOf(1f, 1f / scale)).sp. Она
                 * делала ровно обратное задуманному — при крупном шрифте в настройках
                 * текст становился МЕЛЬЧЕ, потому что множитель делил его на масштаб.
                 * Отсюда и странность: мелкий шрифт давал самый крупный текст в меню,
                 * крупный — самый мелкий.
                 *
                 * Теперь размер задан в sp и растёт вместе с настройкой естественным
                 * образом. Ширину меню не задаём: она облегает самый длинный вариант.
                 */
                val searchSize = 14.sp
                /*
                 * СТРОКА «СОРТИРОВКА / ФИЛЬТР» И ВЫБРАННЫЙ ВАРИАНТ — НА 2 sp МЕНЬШЕ, ЧЕМ БЫЛО.
                 *
                 * Было 15 sp: строка выглядела чуть крупнее остальных подписей главного экрана
                 * (поле поиска — 14 sp). Стало 13 sp. Значение задано в sp, поэтому уменьшение
                 * действует при всех размерах шрифта: «Мелко», «Средне», «Крупно».
                 *
                 * Одно значение используется в двух местах: подпись слева и текст выбранного
                 * варианта в кнопке справа. Поэтому размер у них всегда одинаковый.
                 */
                val sortSize = 13.sp
                /*
                 * РАЗМЕР КАК В КАРТОЧКАХ.
                 *
                 * В карточках тексты заданы в sp и растут вместе с настройкой — множитель
                 * приложения там действует на всех строках. Для Popup он не действует,
                 * поэтому умножаем сами.
                 *
                 * БЕЗ коэффициента 0,8. В EventCard стоит cardScale = 1 + (appScale - 1) * 0.8,
                 * и это правильно для карточки: она компактная, ей нельзя раздуваться.
                 * Но приложение к меню этот коэффициент не применяем — иначе на «Крупно»
                 * меню отставало бы от карточек ровно на эту разницу, и подписи в меню
                 * выглядели бы мельче, чем в списке. Человек просил ровно обратного.
                 *
                 * Базовые 15 sp — тот же кегль, что у подписи сортировки в шапке.
                 */
                /*
                 * РАЗМЕР ТЕКСТА В МЕНЮ = РАЗМЕР ТЕКСТА В КАРТОЧКЕ. ТОЧНО.
                 *
                 * Считать «на глаз» через умножение sp здесь нельзя: Popup может
                 * унаследовать плотность экрана, а может взять системную — заранее
                 * неизвестно. Поэтому плотность задаётся ЯВНО внутри меню, и результат
                 * от наследства не зависит.
                 *
                 * Берётся та же формула, что в EventCard.CardTypography:
                 *     cardScale = 1 + (appScale - 1) * 0.8
                 * и тот же кегль, что у строки даты/типа в карточке — 13 sp.
                 *
                 * Проверка на «Крупно»: appScale 1.40, cardScale 1.32, 13 × 1.32 = 17,16.
                 * В карточке ровно то же число, потому что там действует тот же cardScale.
                 */
                val menuScale = LocalAppFontScale.current
                val menuCardScale = 1f + (menuScale - 1f) * 0.8f
                val menuBaseDensity = LocalDensity.current
                val menuTextSize = 13.sp

                // Поиск и фильтр сворачиваются в режиме редактирования.
                AnimatedVisibility(visible = !editing, enter = fadeIn() + expandVertically(), exit = fadeOut() + shrinkVertically()) {
                    Column(Modifier.fillMaxWidth()) {
                        SearchField(
                            value = uiState.searchQuery,
                            onValueChange = viewModel::setSearchQuery,
                            placeholder = stringResource(R.string.main_search_hint),
                            textSize = searchSize
                        )
                        Spacer(Modifier.height(8.dp))
                        /*
                         * ПОДПИСЬ И КНОПКА ДЕЛЯТ СТРОКУ, А НЕ СПОРЯТ ЗА МЕСТО.
                         *
                         * Было: у подписи maxLines = 1 и softWrap = false, а кнопка стояла
                         * в контейнере с weight(1f). При крупном шрифте подписи не хватало
                         * ширины, и она обрезалась: «Сортировка / фильтр: До со…».
                         *
                         * Теперь подпись получает остаток ширины (weight(1f)) и может
                         * перенестись на вторую строку. Кнопка занимает ровно свою ширину
                         * по содержимому (wrapContentSize) и всегда остаётся справа целиком.
                         * При обычном шрифте всё влезает в одну строку — вид не меняется.
                         */
                        Row(Modifier.fillMaxWidth(), verticalAlignment = Alignment.CenterVertically) {
                            Row(
                                Modifier.weight(1f),
                                verticalAlignment = Alignment.CenterVertically
                            ) {
                                Text(
                                    stringResource(R.string.main_sort_prefix),
                                    modifier = Modifier.weight(1f, fill = false),
                                    color = MaterialTheme.colorScheme.onSurfaceVariant,
                                    fontSize = sortSize,
                                    /* Межстрочный интервал чуть больше кегля: при переносе
                                     * строки они не слипаются. */
                                    lineHeight = sortSize * 1.2f,
                                    maxLines = 2,
                                    softWrap = true
                                )
                                Spacer(Modifier.width(4.dp))
                            }
                            Box(Modifier.wrapContentSize(), contentAlignment = Alignment.CenterEnd) {
                                /*
                                 * ЯКОРЬ МЕНЮ — ИМЕННО КНОПКА СОРТИРОВКИ.
                                 *
                                 * Эта обёртка по размеру совпадает с кнопкой (wrapContentSize),
                                 * поэтому её правый край совпадает с правым краем подписи.
                                 * Раньше якорем был растянутый контейнер шириной во всю свободную
                                 * часть строки, и смещение считалось от неверной ширины — меню
                                 * уходило влево, в сторону от слова.
                                 */
                                Box(
                                    Modifier.wrapContentSize().onSizeChanged {
                                        sortAnchorWidth = with(sortDensity) { it.width.toDp() }
                                    }
                                ) {
                                    TextButton(
                                    onClick = {
                                        // Сначала убираем клавиатуру и фокус из поиска, иначе меню
                                        // позиционируется относительно строки, которую клавиатура сдвинула.
                                        sortFocusManager.clearFocus()
                                        sortKeyboard?.hide()
                                        scope.launch {
                                            delay(120)
                                            menuExpanded = true
                                        }
                                    },
                                    contentPadding = PaddingValues(horizontal = 2.dp, vertical = 0.dp),
                                ) { Text(sortOrderLabel(uiState.sortOrder), color = filterAccent(), fontSize = sortSize, lineHeight = sortSize, fontWeight = FontWeight.Medium, maxLines = 1, overflow = TextOverflow.Ellipsis); Icon(Icons.Default.ArrowDropDown, null, Modifier.size(17.dp)) }
                                DropdownMenu(
                                    expanded = menuExpanded,
                                    onDismissRequest = { menuExpanded = false },
                                    /*
                                     * ШИРИНА ПО САМОМУ ДЛИННОМУ ВАРИАНТУ, БЕЗ ЗАПАСА.
                                     *
                                     * Было widthIn(min = 170 dp × масштаб) — жёсткий минимум.
                                     * На крупном шрифте он давал широкое поле, в котором подписи
                                     * занимали треть, а остальное оставалось пустым.
                                     *
                                     * Теперь ширины не задаём вовсе: DropdownMenu сам облегает
                                     * содержимое по самому длинному пункту. Ни уже, ни шире не надо —
                                     * ровно по тексту.
                                     */
                                    modifier = Modifier
                                        .onSizeChanged {
                                            sortMenuWidth = with(sortDensity) { it.width.toDp() }
                                        },
                                    /*
                                     * Пока ширина меню не измерена, смещение нулевое: иначе
                                     * на первом кадре меню дёрнулось бы вправо на ширину подписи.
                                     */
                                    offset = DpOffset(
                                        x = if (sortMenuWidth > 0.dp) sortAnchorWidth - sortMenuWidth else 0.dp,
                                        y = 0.dp
                                    )
                                ) {
                                    /*
                                     * ПЛОТНОСТЬ КАРТОЧКИ ВНУТРИ МЕНЮ.
                                     *
                                     * CompositionLocalProvider работает и внутри Popup:
                                     * он перекрывает то, что пришло снаружи, каким бы оно
                                     * ни было. Поэтому текст меню получает ровно cardScale
                                     * и совпадает с текстом карточки при любом размере шрифта.
                                     */
                                    CompositionLocalProvider(
                                        LocalDensity provides Density(
                                            menuBaseDensity.density,
                                            menuCardScale
                                        )
                                    ) {
                                    SortOrder.entries.forEach { order ->
                                        val current = order == uiState.sortOrder
                                        // Разделитель с растворяющимися краями перед фильтрами.
                                        if (order == SortOrder.BIRTHDAYS) {
                                            Box(
                                                Modifier
                                                    .fillMaxWidth()
                                                    .padding(horizontal = 12.dp, vertical = 4.dp)
                                                    .height(2.dp)
                                                    .background(
                                                        Brush.horizontalGradient(
                                                            listOf(
                                                                Color.Transparent,
                                                                MaterialTheme.colorScheme.outline.copy(alpha = .6f),
                                                                Color.Transparent
                                                            )
                                                        )
                                                    )
                                            )
                                        }
                                        // Выбранный пункт отличаем жирным начертанием и цветом темы.
                                        // Значка слева нет ни у кого, поэтому все подписи выровнены
                                        // по одному левому краю и выбрать строку ничто не сдвигает.
                                        DropdownMenuItem(
                                            text = {
                                                /*
                                                 * ВЫРАВНИВАНИЕ ПО ПРАВОМУ КРАЮ.
                                                 *
                                                 * Все варианты прижаты вправо, к треугольнику-указателю
                                                 * над меню. Глаз читает их от одного края, и список
                                                 * выглядит собранным, а не разбросанным по широкому полю.
                                                 *
                                                 * fillMaxWidth() обязателен: без него Text облегает
                                                 * собственный текст, и textAlign не с чем работать —
                                                 * строка осталась бы прижатой влево.
                                                 */
                                                Text(
                                                    sortOrderLabel(order),
                                                    modifier = Modifier.fillMaxWidth(),
                                                    /* Размер с множителем приложения: Popup не наследует плотность. */
                                                    fontSize = menuTextSize,
                                                    lineHeight = menuTextSize * 1.15f,
                                                    maxLines = 1,
                                                    softWrap = false,
                                                    overflow = TextOverflow.Ellipsis,
                                                    textAlign = TextAlign.End,
                                                    color = if (current) filterAccent() else MaterialTheme.colorScheme.onSurface,
                                                    fontWeight = if (current) FontWeight.Bold else FontWeight.Normal
                                                )
                                            },
                                            onClick = { viewModel.setSortOrder(order); menuExpanded = false }
                                        )
                                    }
                                    }
                                }
                                }
                            }
                        }
                        Spacer(Modifier.height(20.dp))
                    }
                }

                /*
                 * ПОДСКАЗКА О СКРЫТЫХ СОБЫТИЯХ.
                 *
                 * Зачем. В бесплатной версии видно десять событий, остальные лежат в базе и ждут
                 * покупки. Без подсказки человек о них не знает: он видит список из десяти и считает,
                 * что это весь список. В «Редактор базы» заходят редко, а окно оплаты появляется только
                 * при попытке добавить одиннадцатое — то есть никогда, если человек не добавляет.
                 *
                 * ПОЧЕМУ ПОДСКАЗКА, А НЕ ОКНО ОПЛАТЫ ПРИ ЗАПУСКЕ. Окно поверх списка при каждом
                 * старте раздражает и собирает одну звезду в отзыве. Та же информация строкой
                 * над списком никого не блокирует, но не даёт забыть о скрытых записях.
                 *
                 * Стоит ВНЕ AnimatedVisibility поиска и вне LazyColumn: строка не должна
                 * исчезать вместе с полем поиска в режиме правки и не должна уезжать при прокрутке.
                 * Показывается только когда есть что скрывать: hiddenCount > 0.
                 */
                if (uiState.hiddenCount > 0) {
                    /*
                     * ═══════════════════════════════════════════════════════════
                     *  ПОДСКАЗКА О СКРЫТЫХ СОБЫТИЯХ
                     * ═══════════════════════════════════════════════════════════
                     *
                     * ПОЧЕМУ ЗДЕСЬ, А НЕ ОКНО ПРИ ЗАПУСКЕ. Окно поверх списка
                     * при каждом старте раздражает и собирает одну звезду
                     * в отзыве. Та же информация строкой над списком никого
                     * не блокирует, но не даёт забыть о скрытых записях.
                     *
                     * Стоит ВНЕ AnimatedVisibility поиска и вне LazyColumn:
                     * строка не исчезает вместе с полем поиска в режиме правки
                     * и не уезжает при прокрутке.
                     */

                    /*
                     * МАСШТАБ ШРИФТА — КАК В КАРТОЧКАХ СОБЫТИЙ.
                     *
                     * ВАЖНО. LocalDensity уже умножен на выбранный размер шрифта
                     * (см. Theme.kt: fontScale = systemDensity.fontScale * appFontScale).
                     * Поэтому sp в коде адаптивны САМИ, и умножать их на appScale
                     * второй раз нельзя — шрифт раздувается вдвое.
                     *
                     * Карточки событий делают иначе: они ОСЛАБЛЯЮТ рост до 80 %
                     * (см. CardTypography в EventCard.kt). Здесь тот же приём —
                     * иначе баннер рос бы быстрее карточек и выбивался из списка.
                     */
                    val bannerDensity = LocalDensity.current
                    val bannerScale = 1f + (LocalAppFontScale.current - 1f) * 0.8f

                    /*
                     * АНИМАЦИЯ.
                     *
                     * Две составляющие, обе заметные:
                     *  · текст плавно гаснет и разгорается (прозрачность 0.55 → 1.0);
                     *  · замок в кружке пульсирует размером (0.86 → 1.0).
                     *
                     * Цикл 1800 мс вместо прежних 3000: медленная пульсация
                     * глазом почти не читается, поэтому раньше «анимации не было».
                     */
                    val pulseTransition = rememberInfiniteTransition(label = "banner-pulse")
                    val pulseAlpha by pulseTransition.animateFloat(
                        initialValue = 0.55f,
                        targetValue = 1f,
                        animationSpec = infiniteRepeatable(
                            animation = tween(1800, easing = FastOutSlowInEasing),
                            repeatMode = RepeatMode.Reverse
                        ),
                        label = "banner-pulse-alpha"
                    )

                    Surface(
                        shape = RoundedCornerShape(18.dp),
                        color = MaterialTheme.colorScheme.surface,
                        tonalElevation = 6.dp,
                        border = BorderStroke(1.dp, MaterialTheme.colorScheme.outline.copy(alpha = .5f)),
                        modifier = Modifier
                            .fillMaxWidth()
                            .clickable { viewModel.showPaywall() }
                    ) {
                        CompositionLocalProvider(
                            LocalDensity provides Density(bannerDensity.density, bannerScale)
                        ) {
                            BoxWithConstraints(Modifier.fillMaxWidth()) {
                                /*
                                 * РАЗМЕР КРУЖКА — КАК В КАРТОЧКАХ.
                                 *
                                 * В EventCard: iconSize = if (small) 42.dp else 46.dp,
                                 * где small — ширина карточки меньше 350 dp.
                                 * Ниже то же условие, только считается по ширине баннера.
                                 */
                                val bannerSmall = maxWidth < 350.dp
                                val iconSize = if (bannerSmall) 42.dp else 46.dp

                                /*
                                 * ЦВЕТА — ИЗ EventCardStyle ДЛЯ ТИПА «ПРОЧЕЕ».
                                 *
                                 * iconBackground: тёмная тема #173F66, светлая #D7EAFC.
                                 * accent (замок):  тёмная #82C0FF, светлая #226EAE.
                                 *
                                 * Раньше стоял surfaceVariant: на тёмной теме он почти
                                 * совпадал с фоном карточки, и круга не было видно.
                                 */
                                val bannerDark = MaterialTheme.colorScheme.background.luminance() < .5f

                                /*
                                 * ОТСТУП 10 dp — КАК В КАРТОЧКЕ СОБЫТИЯ.
                                 *
                                 * В EventCard: Modifier.padding(horizontal = 10.dp, vertical = cardPadV).
                                 * Здесь стояло 14 dp, поэтому кружок баннера был сдвинут
                                 * вправо на 4 dp и не вставал ровно под кружком карточки.
                                 * Теперь левые края совпадают.
                                 */
                                Row(
                                    Modifier.padding(horizontal = 10.dp, vertical = 10.dp),
                                    verticalAlignment = Alignment.CenterVertically
                                ) {
                                    Box(
                                        Modifier
                                            .size(iconSize)
                                            .clip(CircleShape)
                                            .background(
                                                if (bannerDark) Color(0xFF173F66) else Color(0xFFD7EAFC)
                                            ),
                                        contentAlignment = Alignment.Center
                                    ) {
                                        Icon(
                                            Icons.Default.Lock,
                                            null,
                                            Modifier.size(iconSize * 0.42f),
                                            tint = if (bannerDark) Color(0xFF82C0FF) else Color(0xFF226EAE)
                                        )
                                    }
                                    Spacer(Modifier.width(9.dp))
                                    /*
                                     * НЕ БОЛЬШЕ ДВУХ СТРОК.
                                     *
                                     * maxLines = 2 и Ellipsis: на крупном шрифте текст
                                     * обрежется многоточием, а не растянет баннер на
                                     * пол-экрана. Полный текст виден в окне оплаты.
                                     *
                                     * Размер 13 sp — как имя в карточке события
                                     * (nameSize = if (small) 13.sp else 14.sp).
                                     */
                                    Text(
                                        stringResource(
                                            R.string.pay_banner_hidden,
                                            uiState.hiddenCount,
                                            pluralStringResource(
                                                R.plurals.events_count,
                                                uiState.hiddenCount,
                                                uiState.hiddenCount
                                            )
                                        ),
                                        Modifier
                                            .weight(1f)
                                            .graphicsLayer { alpha = pulseAlpha },
                                        fontSize = 13.sp,
                                        lineHeight = 15.sp,
                                        maxLines = 2,
                                        overflow = TextOverflow.Ellipsis,
                                        color = MaterialTheme.colorScheme.onSurface
                                    )
                                    Spacer(Modifier.width(8.dp))
                                    Icon(
                                        Icons.Default.ChevronRight,
                                        null,
                                        Modifier.size(20.dp),
                                        tint = MaterialTheme.colorScheme.primary
                                    )
                                }
                            }
                        }
                    }
                    Spacer(Modifier.height(12.dp))
                }
                
                /*
                 * СПИСОК ВСЕГДА НА ФОНЕ — И ПОД КАРТОЧКОЙ ПРАВКИ ТОЖЕ.
                 *
                 * Раньше список прятался, пока открыта карточка правки, и появлялся
                 * волной после её закрытия. Волна начиналась раньше, чем карточка
                 * догасала, поэтому список успевал мелькнуть и пропасть — а потом
                 * рисовался заново.
                 *
                 * Теперь прятать нечего: список стоит на месте, карточка просто
                 * проявляется поверх него и так же уходит. Ни мелькания, ни лишней
                 * волны. Заодно исчезает ощущение, что экран перерисовывается.
                 */
                when {
                    /*
                     * Пока база не отдала первую порцию, не рисуется ничего: индикатор
                     * загрузки жил бы считаные миллисекунды и выглядел как сбой отрисовки.
                     * Ветку нельзя удалить: без неё в момент загрузки на экране мигнула бы
                     * надпись пустого списка с кнопкой добавления.
                     */
                    isLoading -> Box(Modifier.fillMaxSize())
                    uiState.events.isEmpty() && uiState.searchQuery.isBlank() -> EmptyState(startAdding)
                    uiState.events.isEmpty() -> SearchEmptyState()
                    /*
                     * Список обёрнут в key(waveTicket).
                     *
                     * ПОЧЕМУ ЭТО НУЖНО. У строк ключ — id события. Когда меняется только ПОРЯДОК
                     * (сортировки по дате, по имени, по фамилии), состав строк тот же, и Compose
                     * переиспользует их же узлы, просто переставляя местами.
                     * Переиспользованная строка свою анимацию появления заново не проигрывает —
                     * поэтому волны не было видно. А фильтры меняют СОСТАВ списка: часть строк
                     * удаляется, часть создаётся заново, — вот на них волна и срабатывала.
                     *
                     * key(waveTicket) заставляет Compose создать строки заново на каждый билет волны,
                     * поэтому волна идёт одинаково при любом варианте сортировки.
                     * Прокрутка при этом не сбрасывается: listState объявлен выше, вне key.
                     */
                    else -> key(waveTicket) { LazyColumn(
                        modifier = Modifier
                            .fillMaxSize()
                            /*
                             * imePadding() ЗДЕСЬ УБРАН — ОН И БЫЛ ТОЙ ПОЛОСОЙ НАД КЛАВИАТУРОЙ.
                             *
                             * В манифесте у активности стоит windowSoftInputMode="adjustResize":
                             * система сама сжимает окно под клавиатуру. imePadding() добавлял
                             * сверху ещё один отступ ровно на высоту клавиатуры — отсюда пустая
                             * тёмная полоса между последней карточкой и клавиатурой.
                             */
                            /*
                             * Растворение накрывает весь список целиком, поэтому исчезают вместе
                             * и фон карточки, и текст: они лежат в одном слое.
                             */
                            .dissolveToDots(
                                progress = { dissolve.value },
                                /*
                                 * Какая часть поля списка занята карточками. Считается по разметке
                                 * списка в момент отрисовки: от верха первой видимой карточки до низа
                                 * последней. Чтение в слое отрисовки, а не в разметке, поэтому прокрутка
                                 * не вызывает лишних перестроений.
                                 */
                                contentFraction = {
                                    val info = listState.layoutInfo
                                    val items = info.visibleItemsInfo
                                    val viewport = (info.viewportEndOffset - info.viewportStartOffset).toFloat()
                                    if (items.isEmpty() || viewport <= 0f) 1f
                                    else {
                                        val top = items.first().offset.toFloat()
                                        val bottom = (items.last().offset + items.last().size).toFloat()
                                        ((bottom - top) / viewport).coerceIn(0.05f, 1f)
                                    }
                                }
                            ),
                        state = listState,
                        flingBehavior = cappedFlingBehavior(),
                        verticalArrangement = Arrangement.spacedBy(8.dp),
                        contentPadding = PaddingValues(bottom = 16.dp)
                    ) {
                        itemsIndexed(shownEvents, key = { _, event -> event.id }) { index, event ->
                            /*
                             * Своя задержка каждому элементу: карточки проявляются по очереди сверху вниз.
                             *
                             * Отсчёт идёт от waveAnchor, а не от нуля. После добавления и удаления
                             * волна начинается со строки, на которой стоит список: строки выше уже
                             * показаны, и без этой поправки новая запись появлялась бы без анимации —
                             * её очередь по счёту от начала списка давно прошла.
                             */
                            val delayMs = ((index - waveAnchor).coerceAtLeast(0).coerceAtMost(APPEAR_MAX_STEPS) * APPEAR_STEP_MS).toFloat()
                            EventCard(
                                event = event,
                                isEditing = false,
                                onEdit = { detailsFromCalendar = false; eventDetailsId = event.id },
                                onCancel = {},
                                onSave = { changed -> viewModel.saveInlineEvent(changed) },
                                onDelete = { deleting -> viewModel.deleteEvent(deleting) },
                                modifier = Modifier.graphicsLayer {
                                    val durationMs = APPEAR_MS.toFloat()
                                    val startMs = delayMs.coerceAtMost(durationMs - APPEAR_MIN_SPAN_MS)
                                    val progress = ((appear.value * durationMs - startMs) / APPEAR_MIN_SPAN_MS).coerceIn(0f, 1f)
                                    /*
                                     * waveGate гасит строки на время, пока список скрыт.
                                     * Без этого в кадре закрытия карточки, когда списку
                                     * разрешено рисоваться, но волна ещё не началась,
                                     * на мгновение мелькал старый список во всю яркость.
                                     */
                                    /*
                                     * СПИСОК НЕВИДИМ, ПОКА ОТКРЫТ КАЛЕНДАРЬ.
                                     *
                                     * Раньше видимость зависела только от appear и waveGate.
                                     * Календарь закрывается с затуханием 200 мс: calendarOpen
                                     * всё это время ещё true, а окно уже становится прозрачнее.
                                     * Сквозь него проступал список, лежащий под календарём.
                                     *
                                     * Теперь calendarOpen стоит первым в условии: пока календарь
                                     * на экране — хотя бы частично — строки списка имеют alpha 0.
                                     * Это не зависит от состояния анимации, поэтому срабатывает
                                     * всегда, независимо от того, успел ли сброситься appear.
                                     */
                                    /*
                                     * ЗАКРЫТИЕ ПРИ УДАЛЕНИИ.
                                     *
                                     * Пока collapseBusy поднят, строки гаснут и уезжают
                                     * вверх по очереди — та самая построчная анимация.
                                     * Очередь считается от индекса строки, поэтому первая
                                     * строка закрывается сразу, а нижние — с нарастающей
                                     * задержкой. Всё считается в одном graphicsLayer,
                                     * дополнительных перерисовок нет.
                                     *
                                     * exitProgress растёт от 0 до 1 за ROW_EXIT_TOTAL_MS.
                                     * Для строки i «своё» окно начинается через
                                     * i * ROW_EXIT_STEP_MS и длится ROW_EXIT_MS.
                                     */
                                    val exitStart = (index.coerceAtMost(ROW_EXIT_MAX_STEPS) *
                                        ROW_EXIT_STEP_MS).toFloat()
                                    val exitProgress = if (!collapseBusy) 0f else {
                                        val elapsed = exit.value * ROW_EXIT_TOTAL_MS
                                        ((elapsed - exitStart) / ROW_EXIT_MS).coerceIn(0f, 1f)
                                    }

                                    alpha = if (calendarOpen || waveGate || searchWaveQuery != uiState.searchQuery) 0f
                                            else progress * (1f - exitProgress) * addFade
                                    translationY = (1f - progress) * APPEAR_RISE.toPx() -
                                        exitProgress * ROW_EXIT_RISE.toPx() -
                                        (1f - addFade) * ROW_EXIT_RISE.toPx()
                                }
                            )
                        }
                    } }
                }
            }
        }

        /*
         * КАРТОЧКА ПРАВКИ — ОТДЕЛЬНЫМ СЛОЕМ ПОВЕРХ ЭКРАНА.
         *
         * Карточка закреплена у ВЕРХА экрана — сразу под панелью с заголовком.
         * Она лежит отдельным слоем поверх экрана, клавиатура — отдельным системным окном
         * ниже, и до верха экрана клавиатура не достаёт. Поэтому верхний край карточки
         * не двигается: ни клавиатура, ни её анимация на положение карточки не влияют.
         *
         * imePadding() здесь СОЗНАТЕЛЬНО не применяется. Этот отступ сжимает область
         * на высоту клавиатуры, и любая привязка к низу начинает ехать вверх вместе
         * с клавиатурой. Высоту клавиатуры мы только ЧИТАЕМ — ради ограничения высоты
         * карточки, чтобы её низ не ушёл под клавиатуру.
         *
         * Анимация входа: масштаб 0,86 → 1 и подъём на 40 dp. Фокус (а значит, и клавиатура)
         * запрашивается не сразу, а по флагу editSettled: сначала карточка полностью
         * появляется, и только потом снизу поднимается клавиатура.
         */
        val editVisible = editRevealed && activeEvent != null

        LaunchedEffect(editVisible) {
            if (editVisible) {
                editSettled = false
                editRendered = true
                editProgress.animateTo(1f, tween(EDIT_ENTER_MS, easing = EDIT_EASING))
                // Карточка полностью встала на место — только теперь открываем клавиатуру.
                editSettled = true
            } else {
                editSettled = false
                editProgress.animateTo(0f, tween(EDIT_EXIT_MS, easing = EDIT_EASING))
                editRendered = false
            }
        }

        /*
         * УСЛОВИЕ ПОКАЗА ОКНА — СРАЗУ, БЕЗ ОЖИДАНИЯ АНИМАЦИИ.
         *
         * Было: if (editRendered && ...). editRendered поднимался внутри LaunchedEffect
         * на кадр позже, поэтому между закрытием карточки события и появлением окна
         * правки оставался промежуток без затемнения — календарь светлел.
         *
         * Теперь окно создаётся в том же кадре, где взведён editing. Внутри оно
         * всё равно начинается с alpha = 0 и проявляется анимацией, но затемнение
         * окна действует с первого кадра — промежутка нет.
         *
         * editRendered оставлен только для анимации закрытия: пока идёт уход,
         * окно должно оставаться на экране.
         */
        if ((editRendered || editVisible) && displayEvent != null) {
            val editP = editProgress.value

            /*
             * КАРТОЧКА ПРАВКИ — ОТДЕЛЬНОЕ ОКНО Dialog.
             *
             * Зачем окно. Календарь и карточка события — тоже окна, и окна лежат
             * выше содержимого экрана. Пока карточка правки рисовалась в разметке
             * экрана, поверх открытого календаря её показать было нельзя: приходилось
             * закрывать календарь и подкладывать его снимок. Снимок давал расхождения
             * по яркости и мелькание списка.
             *
             * Теперь карточка правки — такое же окно, как остальные. Календарь за ней
             * живой, подложка не нужна, порядок слоёв задаёт сама система.
             *
             * Затемнение — системное затемнение окна, плотность задаётся ниже
             * (CALENDAR_BACKDROP_DIM). Внутри разметки своего затемнения нет:
             * иначе слои складывались бы и яркость прыгала.
             *
             * decorFitsSystemWindows оставлен включённым: окно само сжимается под
             * клавиатуру, поэтому расчёт высоты карточки опирается на уже сжатый
             * maxHeight, а не на догадки о высоте клавиатуры.
             */
            val cancelEdit: () -> Unit = {
                addingEvent = false
                val returnId = editingId
                editingId = null
                if ((calendarReturn || detailsReturn) && returnId != null) {
                    /*
                     * Отмена и «Сохранить» ведут себя одинаково: возвращают в карточку
                     * события, из которой правку открыли. Так путь «календарь → событие →
                     * правка → событие → календарь» остаётся цельным.
                     */
                    if (calendarReturn) {
                        calendarReturn = false
                        detailsFromCalendar = true
                    }
                    detailsReturn = false
                    eventDetailsId = returnId
                }
            }

            Dialog(
                onDismissRequest = cancelEdit,
                properties = DialogProperties(usePlatformDefaultWidth = false)
            ) {
                DialogFontScale {
                    /*
                     * ЗАТЕМНЕНИЕ ОКНА — ОДНА ПЛОТНОСТЬ, ПРИВЯЗАННАЯ К АНИМАЦИИ.
                     *
                     * Значение то же, что у карточки события в календаре
                     * (CALENDAR_BACKDROP_DIM), поэтому при переходе между карточками
                     * яркость фона не меняется.
                     *
                     * БЕЗ МНОЖИТЕЛЯ НА АНИМАЦИЮ.
                     *
                     * Было CALENDAR_BACKDROP_DIM * editP. Тогда затемнение начиналось
                     * с нуля и росло 460 мс, пока карточка правки появляется.
                     * В этот момент карточка события уже закрыта, её затемнение ушло,
                     * а новое ещё не набрало плотность — календарь светлел на мгновение.
                     *
                     * Теперь плотность ставится сразу полной: затемнение одно и то же
                     * до и после нажатия «Изменить», скачка нет.
                     */
                    val dialogWindow = (LocalView.current.parent as? DialogWindowProvider)?.window
                    SideEffect { dialogWindow?.setDimAmount(CALENDAR_BACKDROP_DIM) }
                    Box(Modifier.fillMaxSize()) {

            BoxWithConstraints(
                Modifier
                    .fillMaxSize()
                    .systemBarsPadding()
                    .padding(horizontal = 12.dp),
                contentAlignment = Alignment.TopCenter
            ) {
                val density = LocalDensity.current
                /*
                 * Высота клавиатуры и высота нижней системной панели — полосы с кнопками
                 * «назад», «домой» и «недавние».
                 *
                 * Обе величины измеряются от САМОГО НИЗА экрана, а слой карточки отступает
                 * от системных панелей (systemBarsPadding) и заканчивается над нижней
                 * панелью. Значит, в слой попадает не вся клавиатура, а только её часть
                 * сверх этой панели. Отсюда вычитание:
                 *
                 *     imeOverlap = высота клавиатуры − высота нижней панели
                 *
                 * Без этой поправки высота нижней панели (40–50 dp) вычиталась дважды,
                 * и между низом карточки и клавиатурой оставалась чёрная полоса —
                 * та самая, что закрывала кнопки сохранения.
                 */
                val imeHeightDp = with(density) { WindowInsets.ime.getBottom(density).toDp() }
                val navBottomDp = with(density) { WindowInsets.navigationBars.getBottom(density).toDp() }
                val imeOverlap = (imeHeightDp - navBottomDp).coerceIn(0.dp, maxHeight)

                val topGap = EDIT_TOP_GAP
                /*
                 * Сколько места реально осталось над клавиатурой.
                 *
                 * Прокрутка идёт ВНУТРИ карточки, а верхний край неподвижен, поэтому
                 * касаться клавиатуры нижним краем ей можно.
                 */
                val roomAboveKeyboard =
                    (maxHeight - topGap - imeOverlap).coerceAtLeast(160.dp)
                val cardMaxHeight = minOf(maxHeight * EDIT_MAX_HEIGHT_FRACTION, roomAboveKeyboard)
                Box(
                    Modifier
                        .fillMaxWidth()
                        .widthIn(max = 520.dp)
                        .padding(top = topGap)
                        /*
                         * height, а не heightIn(max): карточка занимает РОВНО всю область
                         * над клавиатурой, поэтому под её нижним краем не остаётся полосы.
                         */
                        .height(cardMaxHeight)
                        .graphicsLayer {
                            alpha = editP
                            val cardScale = EDIT_MIN_SCALE + (1f - EDIT_MIN_SCALE) * editP
                            scaleX = cardScale
                            scaleY = cardScale
                            translationY = (1f - editP) * EDIT_RISE.toPx()
                        }
                        .verticalScroll(editScroll)
                ) {
                    EventCard(
                        event = displayEvent,
                        isEditing = true,
                        onEdit = {},
                        onCancel = cancelEdit,
                        onSave = { changed ->
                            if (addingEvent) {
                                /*
                                 * СПИСОК ЖДЁТ, ПОКА НОВАЯ ЗАПИСЬ ПОЯВИТСЯ В БАЗЕ.
                                 *
                                 * waveGate поднимается ДО запроса в базу. Пока он поднят,
                                 * эффект волны молчит, и старый список не мелькает под
                                 * гаснущей карточкой. Опустит его эффект прокрутки — уже
                                 * после того, как запись найдётся в обновлённом списке,
                                 * позиция встанет на место и волна будет запущена.
                                 *
                                 * waveTicket здесь НЕ растёт: иначе волна стартовала бы
                                 * сразу, по списку без новой записи, — отсюда и были рывки.
                                 */
                                waveGate = true
                                viewModel.addInlineEvent(changed)
                                // addingEvent/editingId НЕ сбрасываем здесь: карточку закрывает
                                // эффект ниже, когда придёт подтверждение от базы (AddOutcome).
                            } else {
                                viewModel.saveInlineEvent(changed)
                                if (calendarReturn || detailsReturn) {
                                    /*
                                     * Возврат на карточку события — из календаря или из списка.
                                     * Почему не сразу в список: человек только что открыл
                                     * карточку события и нажал «Изменить». Возврат в список
                                     * означал бы, что карточку нужно открывать заново, чтобы
                                     * проверить результат правки.
                                     */
                                    if (calendarReturn) {
                                        calendarReturn = false
                                        detailsFromCalendar = true
                                    }
                                    /*
                                     * ВОЛНЫ НЕТ И ЗДЕСЬ.
                                     *
                                     * saveInlineEvent просит прокрутку к записи, а эффект
                                     * прокрутки гасил список и запускал волну — она шла
                                     * в фоне под карточкой события. Флаг говорит эффекту:
                                     * это сохранение, список трогать не надо.
                                     */
                                    scrollWithoutWave = true
                                    detailsReturn = false
                                    editingId = null
                                    addingEvent = false
                                    eventDetailsId = changed.id
                                } else {
                                    /*
                                     * СПИСОК ОСТАЁТСЯ НА СВОЁМ МЕСТЕ.
                                     *
                                     * Прокрутку к сохранённой записи убрали: она дёргала
                                     * список и выглядела как рывок после «Сохранить».
                                     * Человек закрыл карточку — и видит тот же список
                                     * в той же позиции, где оставил.
                                     *
                                     * scrollWithoutWave гасит запрос прокрутки, который
                                     * приходит из saveInlineEvent, чтобы эффект не запустил
                                     * волну.
                                     */
                                    scrollWithoutWave = true
                                    addingEvent = false
                                    editingId = null
                                }
                            }
                        },
                        onDelete = { deleting ->
                            /*
                             * ВОЛНА ПОСЛЕ УДАЛЕНИЯ — ПО ФАКТУ, А НЕ ПО НАЖАТИЮ.
                             *
                             * Запоминаем позицию списка до удаления и само событие. Волну
                             * запустит эффект удаления, когда записи уже не будет в списке.
                             * Здесь waveTicket не растёт: запись ещё в базе, и волна
                             * прошла бы по списку, где строка на месте.
                             */
                            pendingDeleteAnchor = listState.firstVisibleItemIndex
                            pendingDeleteId = deleting.id
                            // См. обработчик карточки события: сначала закрытие, потом запрос в базу.
                            startCollapse()
                            viewModel.deleteEvent(deleting)
                            editingId = null
                            detailsReturn = false
                            if (calendarReturn) {
                                // Открыто из календаря: после удаления возвращаемся в календарь.
                                calendarReturn = false
                                calendarOpen = true
                            }
                        },
                        isNew = displayIsNew,
                        presetDate = if (addingEvent) addDate else null,
                        shouldRequestFocus = editSettled
                    )
                }        // Box — карточка в окне
                }        // BoxWithConstraints
                    }    // Box — корень окна
                }        // DialogFontScale
            }            // Dialog — само окно карточки правки
        }                // if (editRendered && displayEvent != null)


        AppDialog(
            visible = uiState.paywallVisible,
            title = stringResource(R.string.pay_title),
            icon = Icons.Default.Star,
            onDismiss = { viewModel.hidePaywall() },
            actions = {
                AppDialogAction(
                    text = if (purchaseInProgress) stringResource(R.string.pay_wait)
                           else stringResource(R.string.pay_buy, PRICE_TEXT),
                    icon = Icons.Default.ShoppingCart,
                    filled = true,
                    enabled = !purchaseInProgress,
                    onClick = { viewModel.purchaseFullVersion() }
                )
                AppDialogAction(
                    text = stringResource(R.string.pay_later),
                    icon = Icons.Default.Close,
                    onClick = { viewModel.hidePaywall() }
                )
            }
        ) {
            /*
             * ТЕКСТЫ ОКНА ОПЛАТЫ.
             *
             * РАЗМЕР НЕ УМНОЖАЕТСЯ НА НАСТРОЙКУ ЗДЕСЬ.
             *
             * LocalDensity внутри окна уже содержит масштаб из настроек:
             * AppDialog берёт его из LocalAppDensity (см. Theme.kt, строка 411:
             * fontScale = systemDensity.fontScale * appFontScale). Поэтому 15 sp —
             * это 15 sp ВЫБРАННОГО размера.
             *
             * Раньше здесь стояло (15 * payScale).sp. Масштаб применялся дважды,
             * и шрифт выходил крупнее выбранного в Настройках в 1.35 раза.
             */
            Text(
                stringResource(R.string.pay_free_line, FREE_EVENT_LIMIT),
                Modifier.fillMaxWidth(),
                fontSize = 15.sp,
                lineHeight = 18.sp,
                fontWeight = FontWeight.SemiBold,
                textAlign = TextAlign.Center,
                color = MaterialTheme.colorScheme.onSurface
            )
            Spacer(Modifier.height(10.dp))
            Text(
                if (uiState.hiddenCount > 0)
                    stringResource(
                        R.string.pay_hidden,
                        uiState.hiddenCount,
                        pluralStringResource(R.plurals.events_count, uiState.hiddenCount, uiState.hiddenCount)
                    )
                else
                    stringResource(R.string.pay_full),
                Modifier.fillMaxWidth(),
                fontSize = 13.sp,
                lineHeight = 16.sp,
                textAlign = TextAlign.Center,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
            Spacer(Modifier.height(12.dp))
            /*
             * «ОПЛАТА РАЗОВАЯ. ПОДПИСКИ НЕТ» — ЦВЕТОМ АКЦЕНТА.
             *
             * Это главный довод против страха «а вдруг подписка». Раньше строка
             * была серой и терялась под текстом о скрытых событиях. Теперь она
             * цвета primary и с полужирным начертанием — видна сразу.
             */
            Text(
                stringResource(R.string.pay_once),
                Modifier.fillMaxWidth(),
                fontSize = 12.5.sp,
                lineHeight = 17.sp,
                fontWeight = FontWeight.SemiBold,
                textAlign = TextAlign.Center,
                color = MaterialTheme.colorScheme.primary
            )

            /*
             * ОШИБКА ПРЕДЫДУЩЕЙ ПОПЫТКИ.
             *
             * Показывается только когда есть что показать: в обычном состоянии
             * окно выглядит как раньше. Цвет — error, чтобы отличалось от
             * пояснений. Текст приходит готовым из MainViewModel, уже
             * на выбранном языке.
             *
             * Отступ сверху появляется вместе с самим текстом: пустого места
             * под несуществующей строкой не остаётся.
             */
            if (paywallError != null) {
                Spacer(Modifier.height(12.dp))
                Text(
                    paywallError.orEmpty(),
                    Modifier.fillMaxWidth(),
                    fontSize = 13.sp,
                    lineHeight = 17.sp,
                    fontWeight = FontWeight.Medium,
                    textAlign = TextAlign.Center,
                    color = MaterialTheme.colorScheme.error
                )
            }
        }

        // Окно базы: загрузить файл, сохранить файл или очистить базу.
        // Оформление общее для всех окон приложения — AppDialog.
        AppDialog(
            visible = backupDialog,
            title = stringResource(R.string.backup_title),
            icon = Icons.Default.Save,
            onDismiss = { backupDialog = false },
            actions = {
                AppDialogAction(
                    text = stringResource(R.string.backup_load),
                    icon = Icons.Default.FileDownload,
                    onClick = {
                        // Окно базы закрываем: системное окно выбора перекрывает экран целиком,
                        // и два окна одновременно выглядели бы как зависшее приложение.
                        // Если файл не выберут, обработчик выше вернёт это окно обратно.
                        backupDialog = false
                        importLauncher.launch(arrayOf("application/json"))
                    }
                )
                AppDialogAction(
                    text = stringResource(R.string.backup_save),
                    icon = Icons.Default.FileUpload,
                    onClick = {
                        /*
                         * Не сохраняем сразу, а спрашиваем название. Поле подставляется
                         * пустым: если человеку имя не нужно, он просто нажмёт «Сохранить»
                         * в следующем окне и получит файл с прежним именем по умолчанию.
                         */
                        backupName = ""
                        backupDialog = false
                        saveNameDialog = true
                    }
                )
                // Редактор базы: быстрое удаление многих событий сразу (например, чужих
                // родственников после загрузки общей базы друга) без карточек по одному.
                AppDialogAction(
                    text = stringResource(R.string.backup_editor),
                    icon = Icons.Default.List,
                    onClick = {
                        backupDialog = false
                        onOpenDatabaseEditor()
                    }
                )
                AppDialogAction(
                    text = stringResource(R.string.backup_close),
                    icon = Icons.Default.Close,
                    onClick = { backupDialog = false }
                )
            }
        ) {
            Text(
                stringResource(R.string.backup_text),
                Modifier.fillMaxWidth(),
                fontSize = 13.sp,
                lineHeight = 18.sp,
                textAlign = TextAlign.Center,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
            Spacer(Modifier.height(12.dp))
            /*
             * ЧИСЛО С СЛОВОМ — ЧЕРЕЗ plurals.
             *
             * Раньше здесь стояла готовая строка «В базе 5 событий», собранная из числа
             * и слова BackupManager.eventsWord. Это слово живёт в коде и по-английски
             * не склоняется. Теперь число подставляется в шаблон, а слово «событие»
             * берётся из plurals — в русском четыре формы, в английском две.
             */
            Text(
                if (backupCountSnapshot == 0) stringResource(R.string.backup_empty)
                else stringResource(
                    R.string.backup_count,
                    backupCountSnapshot,
                    pluralStringResource(R.plurals.events_count, backupCountSnapshot, backupCountSnapshot)
                ),
                Modifier.fillMaxWidth(),
                fontSize = 14.sp,
                textAlign = TextAlign.Center,
                color = MaterialTheme.colorScheme.onSurface
            )
            /*
             * ОТЛАДОЧНЫЙ ТУМБЛЕР: ВКЛЮЧИТЬ ИЛИ ВЫКЛЮЧИТЬ ЛИМИТ ВРУЧНУЮ.
             *
             * Зачем. В отладочной сборке лимит по умолчанию ВЫКЛЮЧЕН (см. ProState.isPro):
             * иначе любая проверка упиралась бы в десять событий и мешала разработке.
             * Но тогда не видно, как выглядят баннер, окно оплаты и скрытые события.
             *
             * Тумблер включает ограничение обратно. Экран перестраивается сразу:
             * список обрезается до десяти, сверху появляется баннер о скрытых записях,
             * а «+» на десятом событии открывает окно оплаты вместо карточки.
             *
             * ТОЛЬКО ДЛЯ ОТЛАДКИ. Весь блок обёрнут в if (BuildConfig.DEBUG): в релизной
             * сборке этих строк в разметке нет вовсе, и пользователь их не увидит.
             * Дополнительно setDebugLimit в релизе ничего не записывает — см. ProState.
             */
            if (BuildConfig.DEBUG) {
                Spacer(Modifier.height(14.dp))
                HorizontalDivider(color = MaterialTheme.colorScheme.outline.copy(alpha = .3f))
                Spacer(Modifier.height(10.dp))
                Row(
                    Modifier
                        .fillMaxWidth()
                        .clickable { viewModel.setDebugLimit(!debugLimitOn) }
                        .padding(vertical = 6.dp),
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Text(
                        stringResource(R.string.debug_limit_title),
                        Modifier.weight(1f),
                        fontSize = 14.sp,
                        color = MaterialTheme.colorScheme.onSurface
                    )
                    Spacer(Modifier.width(12.dp))
                    /*
                     * ПЕРЕКЛЮЧАТЕЛЬ БЕЗ РЫВКОВ.
                     *
                     * Раньше checked брался напрямую из debugLimitOn — значения
                     * из хранилища DataStore. Нажатие шло по кругу: запись на диск,
                     * чтение из потока, перерисовка. Переключатель «думал» десятки
                     * миллисекунд и дёргался.
                     *
                     * Теперь у него своё мгновенное состояние: бегунок встаёт ровно
                     * в момент нажатия, а запись в хранилище идёт следом и на вид
                     * уже не влияет. Стороннее изменение подхватывается эффектом.
                     */
                    var limitSwitch by remember { mutableStateOf(debugLimitOn) }
                    LaunchedEffect(debugLimitOn) { limitSwitch = debugLimitOn }
                    Switch(
                        checked = limitSwitch,
                        onCheckedChange = { on ->
                            limitSwitch = on
                            viewModel.setDebugLimit(on)
                        }
                    )
                }
            }
        }

        /*
         * Окно «Сохранить под своим названием».
         *
         * Зачем отдельное окно. Имя по умолчанию — Dnyushnik_backup_2026-02-14.json — со
         * временем теряется среди других файлов: непонятно, в какой копии что лежит.
         * Своё название решает это («Поликлиника», «Перед отпуском»).
         *
         * Пустое поле — тоже допустимый случай: сохранится файл с прежним именем
         * по умолчанию, поэтому кнопка сохранения здесь всегда активна.
         */
        AppDialog(
            visible = saveNameDialog,
            title = stringResource(R.string.save_title),
            icon = Icons.Default.Save,
            onDismiss = { saveNameDialog = false },
            actions = {
                AppDialogAction(
                    text = stringResource(R.string.set_save),
                    icon = Icons.Default.FileUpload,
                    filled = true,
                    onClick = {
                        saveNameDialog = false
                        viewModel.exportBackup(backupName)
                    }
                )
                AppDialogAction(
                    text = stringResource(R.string.set_cancel),
                    icon = Icons.Default.Close,
                    onClick = { saveNameDialog = false }
                )
            }
        ) {
            Text(
                stringResource(R.string.save_text),
                Modifier.fillMaxWidth(),
                fontSize = 13.sp,
                lineHeight = 18.sp,
                textAlign = TextAlign.Center,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
            Spacer(Modifier.height(12.dp))

            /*
             * Поле ввода названия.
             *
             * Отличается от поиска на главном экране: тот набран серым по серому фону,
             * а здесь поле должно сразу бросаться в глаза — это единственное место,
             * куда человеку нужно что-то написать. Поэтому заливка и рамка взяты
             * цветом темы (primary), а не нейтральным surfaceVariant, который сливался
             * с фоном окна.
             */
            var fieldFocused by remember { mutableStateOf(false) }
            val fieldShape = RoundedCornerShape(12.dp)
            Row(
                Modifier.fillMaxWidth().height(44.dp)
                    .clip(fieldShape)
                    .background(MaterialTheme.colorScheme.primary.copy(alpha = if (fieldFocused) .20f else .13f))
                    .border(
                        if (fieldFocused) 1.8.dp else 1.2.dp,
                        MaterialTheme.colorScheme.primary.copy(alpha = if (fieldFocused) 1f else .55f),
                        fieldShape
                    )
                    .padding(horizontal = 10.dp),
                verticalAlignment = Alignment.CenterVertically
            ) {
                Icon(Icons.Default.Edit, null, Modifier.size(18.dp), tint = MaterialTheme.colorScheme.primary)
                Spacer(Modifier.width(8.dp))
                Box(Modifier.weight(1f), contentAlignment = Alignment.CenterStart) {
                    if (backupName.isEmpty()) {
                        Text(
                            BackupManager.buildFileName(null).removeSuffix(".json"),
                            color = MaterialTheme.colorScheme.onSurfaceVariant.copy(alpha = .7f),
                            fontSize = 13.sp
                        )
                    }
                    BasicTextField(
                        value = backupName,
                        onValueChange = { backupName = it },
                        modifier = Modifier.fillMaxWidth().onFocusEvent { fieldFocused = it.isFocused },
                        singleLine = true,
                        keyboardOptions = KeyboardOptions(capitalization = androidx.compose.ui.text.input.KeyboardCapitalization.Sentences),
                        cursorBrush = SolidColor(MaterialTheme.colorScheme.primary),
                        textStyle = TextStyle(color = MaterialTheme.colorScheme.onSurface, fontSize = 13.sp, fontWeight = FontWeight.Medium)
                    )
                }
                if (backupName.isNotEmpty()) {
                    IconButton(onClick = { backupName = "" }, modifier = Modifier.size(28.dp)) {
                        Icon(Icons.Default.Close, stringResource(R.string.clear_field), Modifier.size(16.dp))
                    }
                }
            }

            Spacer(Modifier.height(10.dp))

            // Живой предпросмотр: ровно то имя, которое появится в «Загрузках».
            Text(
                stringResource(R.string.save_file_label),
                Modifier.fillMaxWidth(),
                fontSize = 12.sp,
                fontWeight = FontWeight.Medium,
                textAlign = TextAlign.Center,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
            Spacer(Modifier.height(2.dp))
            Text(
                viewModel.backupFileNamePreview(backupName),
                Modifier.fillMaxWidth(),
                fontSize = 13.sp,
                fontWeight = FontWeight.SemiBold,
                textAlign = TextAlign.Center,
                color = MaterialTheme.colorScheme.primary
            )
        }

        // Окно выбора режима загрузки. Появляется только когда в базе уже есть события.
        AppDialog(
            visible = pendingImportJson != null,
            title = stringResource(R.string.import_title),
            icon = Icons.Default.FileDownload,
            onDismiss = { pendingImportJson = null },
            actions = {
                AppDialogAction(
                    text = stringResource(R.string.import_merge),
                    icon = Icons.Default.MergeType,
                    filled = true,
                    onClick = {
                        startImportWave()
                        importJsonSnapshot?.let { viewModel.importBackup(it, ImportMode.MERGE) }
                        pendingImportJson = null
                    }
                )
                AppDialogAction(
                    text = stringResource(R.string.import_overwrite),
                    icon = Icons.Default.Autorenew,
                    danger = true,
                    onClick = {
                        startImportWave()
                        importJsonSnapshot?.let { viewModel.importBackup(it, ImportMode.OVERWRITE) }
                        pendingImportJson = null
                    }
                )
                AppDialogAction(
                    text = stringResource(R.string.import_cancel),
                    icon = Icons.Default.Close,
                    onClick = { pendingImportJson = null }
                )
            }
        ) {
            Text(
                stringResource(
                    R.string.import_count,
                    importCountSnapshot,
                    pluralStringResource(R.plurals.events_count, importCountSnapshot, importCountSnapshot)
                ),
                Modifier.fillMaxWidth(),
                fontSize = 14.sp,
                textAlign = TextAlign.Center,
                color = MaterialTheme.colorScheme.onSurface
            )
            Spacer(Modifier.height(14.dp))
            DialogChoice(
                title = stringResource(R.string.import_merge),
                text = stringResource(R.string.import_merge_text)
            )
            Spacer(Modifier.height(10.dp))
            DialogChoice(
                title = stringResource(R.string.import_overwrite),
                text = stringResource(R.string.import_overwrite_text)
            )
        }
    }
}

/**
 * Пояснение одного из вариантов выбора в окне.
 * Заголовок идёт в цвете темы и полужирным, пояснение — серым помельче.
 */
@Composable
private fun DialogChoice(title: String, text: String) {
    Column(Modifier.fillMaxWidth()) {
        Text(
            title,
            fontSize = 14.sp,
            fontWeight = FontWeight.SemiBold,
            color = MaterialTheme.colorScheme.primary
        )
        Spacer(Modifier.height(2.dp))
        Text(
            text,
            fontSize = 12.sp,
            lineHeight = 17.sp,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}

/**
 * Заголовок приложения с диагональным бликом.
 *
 *  • блик ложится ТОЛЬКО на буквы — за это отвечает offscreen-слой
 *    (CompositingStrategy.Offscreen) вместе с режимом наложения SrcAtop;
 *  • цвет блика подобран контрастно шрифту: в тёмной теме буквы белые и блик
 *    тёмно-серый, в светлой буквы чёрные и блик белый;
 *  • по краям полоса плавно растворяется, в середине горит в полную силу;
 *  • полоса узкая и наклонена по диагонали, идёт неспешно (1,2 с), затем 3 секунды
 *    ничего не происходит — и так по кругу.
 *
 * САМ ТЕКСТ ЗАГОЛОВКА БЕРЁТСЯ ИЗ РЕСУРСА app_name. В русском это «ДНЮШНИК»,
 * в английском — «Daynest». Название приложения переводится вместе со всем остальным.
 *
 * Нажатие на заголовок прокручивает список вверх.
 */
@Composable
private fun ShimmeringTitle(onClick: () -> Unit) {
    val transition = rememberInfiniteTransition(label = "title_shimmer")
    val light = MaterialTheme.colorScheme.background.luminance() > 0.5f
    val gleam = if (light) ShimmerGleamLight else ShimmerGleamDark

    val progress by transition.animateFloat(
        initialValue = 0f,
        targetValue = 1f,
        animationSpec = infiniteRepeatable(
            animation = keyframes {
                durationMillis = SHIMMER_SWEEP_MS + SHIMMER_PAUSE_MS
                0f at 0
                1f at SHIMMER_SWEEP_MS
                1f at SHIMMER_SWEEP_MS + SHIMMER_PAUSE_MS
            },
            repeatMode = RepeatMode.Restart
        ),
        label = "shimmer_progress"
    )

    Box(Modifier.clickable(onClick = onClick)) {
        Text(
            stringResource(R.string.app_title),
            Modifier
                .graphicsLayer(compositingStrategy = CompositingStrategy.Offscreen)
                .drawWithContent {
                    drawContent()
                    val sweep = size.width * 3f
                    val center = -sweep + progress * (size.width + 2 * sweep)
                    drawRect(
                        brush = Brush.linearGradient(
                            colors = listOf(Color.Transparent, gleam, Color.Transparent),
                            start = Offset(center - sweep / 2f, 0f),
                            end = Offset(center + sweep / 2f, size.height)
                        ),
                        blendMode = BlendMode.SrcAtop
                    )
                },
            color = MaterialTheme.colorScheme.onBackground,
            fontSize = 20.sp,
            fontWeight = FontWeight.Bold
        )
    }
}

/**
 * Фон приложения — фотография на весь экран.
 *
 * Картинка выбирается по теме: в светлой показывается bg_light, в тёмной bg_dark.
 * Тема определяется по яркости цвета фона — тем же способом, что и в блике заголовка
 * (ShimmeringTitle), поэтому оба места всегда согласованы: если тема переключилась,
 * переключатся и они вместе.
 *
 * Фотография растягивается на весь экран с обрезкой по краям (ContentScale.Crop):
 * пропорции картинок не совпадают с пропорциями экрана телефона, и без обрезки
 * по бокам остались бы пустые полосы.
 *
 * contentDescription = null — так помечают картинки, которые ничего не сообщают:
 * фон здесь настроение, а не смысл, и программа чтения с экрана его пропускает.
 */
@Composable
fun AppBackground(bright: Boolean) {
    val lightTheme = MaterialTheme.colorScheme.background.luminance() > 0.5f
    val isEnglish = LocalConfiguration.current.locales.get(0).language == "en"
    val previousIsEnglish = LocalLanguagePreviousIsEnglish.current
    val bornDuringSwitch = LocalLanguageAnimate.current
    val crossfadeNeeded = bornDuringSwitch && previousIsEnglish != isEnglish

    /*
     * Единая шкала кроссфейда: старое фото остаётся нижним слоем,
     * новое фото проявляется поверх него. Поэтому нет пустого кадра между ними.
     * При переходе с одного языка на тот же язык кроссфейд не запускается.
     */
    val languageProgress = remember {
        Animatable(if (crossfadeNeeded) 0f else 1f)
    }
    LaunchedEffect(crossfadeNeeded) {
        if (crossfadeNeeded) {
            languageProgress.animateTo(
                targetValue = 1f,
                animationSpec = tween(340, easing = FastOutSlowInEasing)
            )
        }
    }

    val targetPainter = if (lightTheme) {
        if (isEnglish) R.drawable.bg_light_en else R.drawable.bg_light
    } else {
        if (isEnglish) R.drawable.bg_dark_en else R.drawable.bg_dark
    }
    val previousPainter = if (lightTheme) {
        if (previousIsEnglish) R.drawable.bg_light_en else R.drawable.bg_light
    } else {
        if (previousIsEnglish) R.drawable.bg_dark_en else R.drawable.bg_dark
    }

    val darkBackgroundAlpha by animateFloatAsState(
        targetValue = if (bright) BACKGROUND_FULL else BACKGROUND_DIM,
        animationSpec = tween(BACKGROUND_FADE_MS, easing = FastOutSlowInEasing),
        label = "background_fade"
    )
    val overallAlpha = if (lightTheme) BACKGROUND_LIGHT_ALPHA else darkBackgroundAlpha

    /*
     * Групповая прозрачность сохраняет прежнюю яркость фона.
     * Внутри группы рисуем старый язык, затем накладываем новый с прогрессом 0..1.
     */
    Box(
        Modifier
            .fillMaxSize()
            .graphicsLayer { alpha = overallAlpha }
    ) {
        if (crossfadeNeeded) {
            Image(
                painter = painterResource(previousPainter),
                contentDescription = null,
                modifier = Modifier.fillMaxSize(),
                contentScale = ContentScale.Crop
            )
        }
        Image(
            painter = painterResource(targetPainter),
            contentDescription = null,
            modifier = Modifier
                .fillMaxSize()
                .alpha(if (crossfadeNeeded) languageProgress.value else 1f),
            contentScale = ContentScale.Crop
        )
    }
}

/** Пустое состояние: событий ещё нет. */
@Composable
private fun EmptyState(onAdd: () -> Unit) {
    Column(Modifier.fillMaxSize(), verticalArrangement = Arrangement.Center, horizontalAlignment = Alignment.CenterHorizontally) {
        /*
         * Подложка под надписью.
         *
         * Экран пустой базы — единственное место, где фон горит в полную силу. Надпись
         * ложится прямо на фотографию, а та пёстрая. Без подложки надпись читалась бы
         * местами, а местами пропадала. Подложка полупрозрачная: текст выделяет,
         * фотографию под собой не прячет.
         */
        Column(
            Modifier
                .clip(RoundedCornerShape(20.dp))
                .background(MaterialTheme.colorScheme.background.copy(alpha = .72f))
                .padding(horizontal = 24.dp, vertical = 20.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(stringResource(R.string.main_empty_title), color = MaterialTheme.colorScheme.onSurfaceVariant, fontSize = 16.sp)
            Spacer(Modifier.height(12.dp))
            OutlinedButton(onClick = onAdd) { Text(stringResource(R.string.main_empty_add)) }
        }
    }
}

/** Пустое состояние поиска: события есть, но ни одно не подошло. */
@Composable
private fun SearchEmptyState() {
    Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
        Text(stringResource(R.string.main_search_empty), color = MaterialTheme.colorScheme.onSurfaceVariant, fontSize = 15.sp)
    }
}

/** Поле поиска с подсказкой внутри. */
@Composable
private fun SearchField(value: String, onValueChange: (String) -> Unit, placeholder: String, textSize: androidx.compose.ui.unit.TextUnit) {
    var focused by remember { mutableStateOf(false) }
    val shape = RoundedCornerShape(12.dp)
    Row(
        Modifier.fillMaxWidth().height(44.dp)
            .clip(shape)
            .background(MaterialTheme.colorScheme.surfaceVariant.copy(alpha = .55f))
            .border(if (focused) 1.6.dp else 1.dp, if (focused) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.outline.copy(alpha = .35f), shape)
            .padding(horizontal = 10.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Icon(Icons.Default.Search, null, Modifier.size(18.dp), tint = MaterialTheme.colorScheme.onSurfaceVariant)
        Spacer(Modifier.width(8.dp))
        Box(Modifier.weight(1f), contentAlignment = Alignment.CenterStart) {
            if (value.isEmpty()) Text(placeholder, color = MaterialTheme.colorScheme.onSurfaceVariant, fontSize = textSize)
            BasicTextField(
                value = value,
                onValueChange = onValueChange,
                modifier = Modifier.fillMaxWidth().onFocusEvent { focused = it.isFocused },
                singleLine = true,
                cursorBrush = SolidColor(MaterialTheme.colorScheme.primary),
                textStyle = TextStyle(color = MaterialTheme.colorScheme.onSurface, fontSize = textSize, fontWeight = FontWeight.Medium)
            )
        }
        if (value.isNotEmpty()) IconButton(onClick = { onValueChange("") }, modifier = Modifier.size(28.dp)) { Icon(Icons.Default.Close, stringResource(R.string.clear_field), Modifier.size(16.dp)) }
    }
}

/** Дата в шапке окна деталей: ближайшее наступление ежегодного события. */
private fun eventDetailsDate(event: Event): LocalDate {
    val today = LocalDate.now()
    val year = if (event.oneOff && event.year != null) {
        event.year
    } else {
        val thisYearDate = safeEventDate(today.year, event.month, event.day)
        if (thisYearDate.isBefore(today)) today.year + 1 else today.year
    }
    return safeEventDate(year, event.month, event.day)
}

/** 29 февраля переносится на последний день февраля в невисокосном году. */
private fun safeEventDate(year: Int, month: Int, day: Int): LocalDate {
    val yearMonth = java.time.YearMonth.of(year, month)
    return yearMonth.atDay(day.coerceAtMost(yearMonth.lengthOfMonth()))
}

/**
 * Подпись для текущего порядка сортировки.
 *
 * Первые четыре пункта берут ключи sort_*, которые уже есть в resources: ими пользуется
 * и меню на главном экране, и редактор базы. Последние четыре — фильтры, для них ключи новые.
 *
 * Функция стала @Composable: строки берутся из ресурсов, а не из кода.
 */
@Composable
private fun sortOrderLabel(order: SortOrder): String = when (order) {
    SortOrder.DAYS_LEFT -> stringResource(R.string.sort_days_left)
    SortOrder.FIRST_NAME -> stringResource(R.string.sort_first_name)
    SortOrder.LAST_NAME -> stringResource(R.string.sort_last_name)
    SortOrder.DATE -> stringResource(R.string.sort_date)
    SortOrder.BIRTHDAYS -> stringResource(R.string.main_sort_birthdays)
    SortOrder.WEDDINGS -> stringResource(R.string.main_sort_weddings)
    SortOrder.MEMORIAL_DAYS -> stringResource(R.string.main_sort_memorial)
    SortOrder.OTHER_EVENTS -> stringResource(R.string.main_sort_other)
}

/** Максимальная начальная скорость свайпа главного списка (пикселей в секунду). Меньше = медленнее при сильном свайпе. */
private const val MAX_FLING_VELOCITY = 4000f

/**
 * Сколько карточек должно уйти за верхний край, чтобы нажатие на логотип сработало.
 *
 * 2 — «мёртвая зона» на первых двух строках: там список и так в начале, и анимация
 * ничего не меняла. Значение можно менять: 0 вернёт прежнее поведение.
 */
private const val LOGO_MIN_SCROLLED_ITEMS = 2

/**
 * Обычная инерция прокрутки, но начальная скорость свайпа ограничена MAX_FLING_VELOCITY.
 * Сильный свайп больше не разгоняет список до рывков; обычная инерция остаётся.
 */
@Composable
private fun cappedFlingBehavior(): FlingBehavior {
    val base = ScrollableDefaults.flingBehavior()
    return remember(base) {
        object : FlingBehavior {
            override suspend fun ScrollScope.performFling(initialVelocity: Float): Float {
                val limited = initialVelocity.coerceIn(-MAX_FLING_VELOCITY, MAX_FLING_VELOCITY)
                return with(base) { performFling(limited) }
            }
        }
    }
}
