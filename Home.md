## Stanford NLP tools for Chinese

### Segmenter
* Download the Stanford Word Segmenter current release (3.5.2 at time of writing, May 2015): [link](http://nlp.stanford.edu/software/segmenter.shtml).
* Decompress the zip file, once downloaded.
* Move `stanford-segmenter-yyyy-mm-dd` directory to desired location in your file-system.
* Change to the `stanford-segmenter-yyyy-mm-dd` directory.
* See `README-Chinese.txt`
* Example usage: `$ bash segment.sh ctb test.simp.utf8 UTF-8 0`
* Input: `面对新世纪，世界各国人民的共同愿望是：继续发展人类以往创造的一切文明成果，克服20世纪困扰着人类的战争和贫困问题，推进和平与发展的崇高事业，创造一个美好的世界。`
* Output: `面对 新 世纪 ， 世界 各 国 人民 的 共同 愿望 是 ： 继续 发展 人类 以往 创造 的 一切 文明 成果 ， 克服 20 世纪 困扰 着 人类 的 战争 和 贫困 问题 ， 推进 和平 与 发展 的 崇高 事业 ， 创造 一 个 美好 的 世界 。`