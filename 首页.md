## 自定义日期格式

在 LunarBar 中使用 `自定义格式` 作为状态栏图标时，格式化字符串遵循标准的[日期格式模式](https://unicode.org/reports/tr35/tr35-dates.html#Date_Format_Patterns)，以下是一些例子：

| 日期格式 | 示例输出 |
|-----|-----|
| yyyy年M月d日 | 2025年6月4日 |
| M月d日 | 6月4日 |
| yyyy/MM/dd | 2025/06/04 |
| MM-dd | 06-04 |
| HH:mm | 14:30 |
| h:mm a | 2:30 下午 |
| yyyy年M月d日 HH:mm | 2025年6月4日 14:30 |
| M月d日 EEEE | 6月4日 星期三 |
| '今天是' M月d日 | 今天是 6月4日 |
| EEEE HH:mm | 星期三 14:30 |
| yyyy年M月d日 EEEE HH:mm | 2025年6月4日 星期三 14:30 |

对于更多使用方法，请参考上述提到的[官方文档](https://unicode.org/reports/tr35/tr35-dates.html#Date_Format_Patterns)。
