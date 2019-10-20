# 问题背景
> 在处理网页分析-锚文本分析的时候遇到这样一个问题：网页库中数据规模近600亿, 每个网页平均出链大概有100个， 总共出链约6000亿规模。我的任务是要给出网页库中的存在网页的置信度靠前的锚文本。这里有一个问题， 如果基于6000亿的链接关系进行锚文本分析，最终算出来的结果中会有许多网页是不在网页库中的（我们网页库还没有录入），这样是极其浪费计算资源的。如果能把不在网页库中的link提前过滤掉那么对算力资源的节约很有帮助。
# 问题规模
> 6000亿链接，600亿库中网页，包含有锚文本的链接（并且链接在网页库）中的规模约20%（120亿），因此需要从6000亿中过滤掉大部分不在网页库中的链接。
# 解决方法
## Spark方案
> 利用spark算子join内联的方式进行过滤， 假设6000亿的RDD rdd1(urlid, other), 网页库600亿网页的rdd2(urlid, other)， 通过rdd2.join(rdd1)的方式可以过滤掉不在网页库中的网页。 
### 存在问题
> join算子会引入shuffle， 我们的数据量规模太大， shuffle严重， 造成程序挂掉。
## MapReduce方案
> 为了解决shuffle问题， 同时完成过滤任务，将spark程序改写为mapreduce程序。解决思路：
- 首先：将600亿的网页进行处理存储到hdfs(csv格式)字段分别为格式为(urlid, url), 文件路径记为file1; 600亿网页出链打平（6000亿结果）存储到hdfs（csv格式），字段为(urlid, anchor, url), 文件路径记为file2; 其中urlid均为url进行long型转换的结果。
- 其次：在map阶段我们对来自file1的， 我们给其打上标签"1"; 来自file2的， 我们给其打上标签"2";
- 最后：在reduce阶段，我们对相同key的结果进行处理， 我们判断如果同一个key的结果中，既含有标签"1"又含有标签"2"则对结果进行保留， 如果只含有标签"2"则把对应结果抛弃。
### 代码
`
package xxx;

import org.apache.hadoop.io.LongWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Mapper;
import org.apache.hadoop.mapreduce.Reducer;
import org.apache.hadoop.mapreduce.lib.output.MultipleOutputs;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.IOException;
import java.io.UnsupportedEncodingException;
import java.math.BigDecimal;
import java.security.SecureRandom;
import java.util.ArrayList;
import java.util.Collections;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Iterator;
import java.util.List;
import java.util.Locale;
import java.util.Map;

/**
 * AnchorTextAnalyzer class for anchot text analyzer
 *
 * @author wangyizhong1@huawei.com
 * @since 2019-08-21
 */
public class AnchorTextAnalyzer {
    private static final Logger logger = LoggerFactory.getLogger(AnchorTextAnalyzer.class);
    private static final byte OUTTER_SEP = 0x02;
    private static final int TOPN = 5;
    private static final int GINI_IM_NUMBER = 100;
    private static final double GINI_INIT_VALUE = 1.00000000001;
    private static final int ZH_MIN_LENGTH = 6;
    private static final int OTHER_MIN_LENGTH = 3;
    private static final int MIN_ANCHOR = 4;
    private static final String TAG_SEP = "\t";
    private static final int INDEX_SECOND = 2;
    private static final int INDEX_THREE = 3;
    private static final int INDEX_FORTH = 4;
    private static final int INDEX_FIFTH = 5;
    private static final String BLANK = " ";
    private static final int MAP_INIT_SIZE = 100;
    private static String innerSeparator;
    private static String outterSeparator;

    static {
        try {
            innerSeparator = new String(new byte[]{0x01}, "UTF-8");
            outterSeparator = new String(new byte[]{OUTTER_SEP}, "UTF-8");
        } catch (UnsupportedEncodingException ex) {
            logger.error("init innerSeparator and outterSeparator fail!!!");
        }
    }

    private static int topN = TOPN;
    private static int giniImNum = GINI_IM_NUMBER;
    private static int minAnchor = MIN_ANCHOR;
    private static String secondFilter = "off";

    private static String baseOutputPath = "";

    /**
     * Mapper
     *
     * @since 2019-08-21
     */
    public static class AnchorTextAnalyzerMapper extends Mapper<LongWritable, Text, LongWritable, Text> {
        @Override
        public void map(LongWritable key, Text value, Context context) throws IOException, InterruptedException {
            String line = value.toString();
            String[] lists = line.split(TAG_SEP);
            long mapKey = Long.parseLong(lists[0]);
            String mapValue = "";
            if (lists.length == INDEX_FORTH) {
                String anchor = lists[1];
                String sourceUrlId = lists[INDEX_SECOND];
                String domainId = lists[INDEX_THREE];
                mapValue = anchor + innerSeparator + sourceUrlId + innerSeparator + domainId + outterSeparator + "2";
            } else if (lists.length == INDEX_SECOND) {
                mapValue = line + outterSeparator + "1";
            } else {
                mapValue = "";
            }
            context.write(new LongWritable(mapKey), new Text(mapValue));
        }
    }

    /**
     * Reducer
     *
     * @since 2019-08-21
     */
    public static class AnchorTextAnalyzerReducer extends Reducer<LongWritable, Text, LongWritable, Text> {
        private MultipleOutputs<LongWritable, Text> mos;
        private String prefix;

        /**
         * self define tuple2
         *
         * @param <TYPEA> type TYPEA
         * @param <TYPEB> type TYPEB
         * @since 2019-08-21
         */
        private static class Tuple2<TYPEA, TYPEB> {
            TYPEA first;
            TYPEB second;

            /**
             * Tuple2
             *
             * @param paramA paramA
             * @param paramB paramB
             */
            Tuple2(TYPEA paramA, TYPEB paramB) {
                first = paramA;
                second = paramB;
            }

            public TYPEA getFirst() {
                return first;
            }

            public TYPEB getSecond() {
                return second;
            }
        }

        /**
         * setup
         *
         * @param context context
         */
        @Override
        public void setup(Context context) {
            mos = new MultipleOutputs<>(context);
            prefix = getTimeStamp();
        }

        /**
         * cleanup
         *
         * @param context context
         * @throws IOException IOException
         * @throws InterruptedException InterruptedException
         */
        @Override
        public void cleanup(Context context) throws IOException, InterruptedException {
            mos.close();
        }

        /**
         * reduce
         *
         * @param key key
         * @param iterator iterator
         * @param context context
         * @throws IOException io-exception
         * @throws InterruptedException interrupted-exception
         */
        @Override
        public void reduce(LongWritable key, Iterable<Text> iterator, Context context)
            throws IOException, InterruptedException {
            // anchor, <domainId, count>
            minAnchor = Integer.parseInt(context.getConfiguration().get("minAnchor"));
            baseOutputPath = context.getConfiguration().get("baseOutputPath");
            secondFilter = context.getConfiguration().get("secondFilter");
            HashMap<String, HashMap<Long, Long>> maps = new HashMap<>(MAP_INIT_SIZE);
            // anchor, count
            HashMap<String, Long> anchorCounts = new HashMap<>(MAP_INIT_SIZE);
            boolean isBoth = false;
            for (Text line : iterator) {
                String[] tmpLists = line.toString().split(outterSeparator);
                if (tmpLists.length == INDEX_SECOND) {
                    String tag = tmpLists[1];
                    if ("1".equals(tag)) {
                        isBoth = true;
                    } else {
                        try {
                            String[] innerLists = tmpLists[0].split(innerSeparator);
                            String anchor = innerLists[0];
                            long domainId = Long.parseLong(innerLists[INDEX_SECOND]);
                            if (maps.containsKey(anchor)) {
                                HashMap<Long, Long> siteCounts = maps.get(anchor);
                                long sitecnt = siteCounts.containsKey(domainId) ? siteCounts.get(domainId) + 1 : 1L;
                                siteCounts.put(domainId, sitecnt);
                                maps.put(anchor, siteCounts);
                            } else {
                                HashMap<Long, Long> siteCounts = new HashMap<>(MAP_INIT_SIZE);
                                siteCounts.put(domainId, 1L);
                                maps.put(anchor, siteCounts);
                            }
                            long cnt = anchorCounts.containsKey(anchor) ? anchorCounts.get(anchor) + 1L : 1L;
                            anchorCounts.put(anchor, cnt);
                        } catch (NumberFormatException e) {
                            continue;
                        }
                    }
                }
            }
            if (isBoth) {
                if (anchorCounts.size() > 0) {
                    saveSiteCountAndRatio(key, maps, anchorCounts);
                }
                writeAnchorResult(key, context, maps, anchorCounts);
            }
        }

        private void writeAnchorResult(
            LongWritable key,
            Context context,
            HashMap<String, HashMap<Long, Long>> maps,
            HashMap<String, Long> anchorCounts) throws InterruptedException, IOException {
            ArrayList<Tuple2<String, Double>> result = caculateAnchorWeight(maps, anchorCounts);
            if (result.size() > 0) {
                Collections.sort(result, (t1, t2) -> t2.getSecond().compareTo(t1.getSecond()));
                // get topN result
                List<Tuple2<String, Double>> tmpList = result.subList(0, Math.min(topN, result.size()));
                double maxV = 0.0;
                for (Tuple2<String, Double> elem : tmpList) {
                    if (elem.getSecond() > maxV) {
                        maxV = elem.getSecond();
                    }
                }
                StringBuilder sb = new StringBuilder();
                for (int index = 0; index < tmpList.size(); index++) {
                    Tuple2<String, Double> tuple2 = tmpList.get(index);
                    if (index != tmpList.size() - 1) {
                        sb.append(tuple2.getFirst());
                        sb.append(innerSeparator);
                        sb.append(tuple2.getSecond() / maxV);
                        sb.append(innerSeparator);
                        sb.append("3");
                        sb.append(outterSeparator);
                    } else {
                        sb.append(tuple2.getFirst());
                        sb.append(innerSeparator);
                        sb.append(tuple2.getSecond() / maxV);
                        sb.append(innerSeparator);
                        sb.append("3");
                    }
                }
                if (sb.toString().length() > 0) {
                    mos.write(key, new Text(sb.toString()), baseOutputPath + "/scoreResult/" + prefix);
                }
            }
        }

        private String getTimeStamp() {
            return Long.toString(System.currentTimeMillis());
        }

        private void saveSiteCountAndRatio(
            LongWritable key,
            HashMap<String, HashMap<Long, Long>> map,
            HashMap<String, Long> anchorCount) throws InterruptedException, IOException {
            long totalCnt = 0L;
            Iterator<Map.Entry<String, Long>> anchorIter = anchorCount.entrySet().iterator();
            while (anchorIter.hasNext()) {
                Map.Entry<String, Long> entry = anchorIter.next();
                totalCnt += entry.getValue();
            }
            HashSet<Long> siteSet = new HashSet<>();
            Iterator<Map.Entry<String, HashMap<Long, Long>>> idIterator = map.entrySet().iterator();
            while (idIterator.hasNext()) {
                Map.Entry<String, HashMap<Long, Long>> entries = idIterator.next();
                HashMap<Long, Long> siteValues = entries.getValue();
                Iterator<Map.Entry<Long, Long>> iterator = siteValues.entrySet().iterator();
                while (iterator.hasNext()) {
                    Map.Entry<Long, Long> entry1 = iterator.next();
                    siteSet.add(entry1.getKey());
                }
            }
            int siteNum = 0;
            siteNum = siteSet.size();
            double value = siteNum * 1.0 / totalCnt;
            String text = siteNum + TAG_SEP + totalCnt + TAG_SEP
                + String.format(Locale.ENGLISH, "%.3f", value);
            mos.write(key, new Text(text), baseOutputPath + "/siteSave/" + prefix);
        }

        private ArrayList<Tuple2<String, Double>> caculateAnchorWeight(
            HashMap<String, HashMap<Long, Long>> map,
            HashMap<String, Long> anchorCount) {
            ArrayList<Tuple2<String, Double>> result = new ArrayList<>();
            Iterator<Map.Entry<String, HashMap<Long, Long>>> iter = map.entrySet().iterator();
            while (iter.hasNext()) {
                Map.Entry<String, HashMap<Long, Long>> entries = iter.next();
                String anchor = entries.getKey();
                if (!anchorCount.containsKey(anchor)) {
                    continue;
                }
                if ("on".equals(secondFilter) && secondFilter(anchorCount.get(anchor), anchor)) {
                    continue;
                }
                HashMap<Long, Long> siteCounts = entries.getValue();
                double giniImpurityScore = GINI_INIT_VALUE;
                BigDecimal anchorCnt = new BigDecimal(anchorCount.get(anchor));
                BigDecimal doubleOne = new BigDecimal(1.0);
                double totalCnt = anchorCnt.multiply(doubleOne).doubleValue();
                if (siteCounts.entrySet().size() > giniImNum) {
                    giniImpurityScore -= 1.0 / siteCounts.entrySet().size();
                } else {
                    Iterator<Map.Entry<Long, Long>> iterator = siteCounts.entrySet().iterator();
                    while (iterator.hasNext()) {
                        Map.Entry<Long, Long> entry1 = iterator.next();
                        long siteCnt = entry1.getValue();
                        double score = siteCnt / totalCnt;
                        giniImpurityScore -= score * score;
                    }
                }
                double weight = 1.0 * totalCnt * giniImpurityScore;
                result.add(new Tuple2<>(anchor, weight));
            }
            return result;
        }

        /**
         * isChinese
         *
         * @param sigChar char
         * @return true|false
         */
        public static boolean isChinese(char sigChar) {
            Character.UnicodeBlock ub = Character.UnicodeBlock.of(sigChar);
            boolean isChinese = false;
            isChinese = isChinese || ub == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS;
            isChinese = isChinese || ub == Character.UnicodeBlock.CJK_COMPATIBILITY_IDEOGRAPHS;
            isChinese = isChinese || ub == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS_EXTENSION_A;
            isChinese = isChinese || ub == Character.UnicodeBlock.GENERAL_PUNCTUATION;
            isChinese = isChinese || ub == Character.UnicodeBlock.CJK_SYMBOLS_AND_PUNCTUATION;
            isChinese = isChinese || ub == Character.UnicodeBlock.HALFWIDTH_AND_FULLWIDTH_FORMS;
            return isChinese;
        }

        /**
         * filter by totalCnt and length of anchor
         *
         * @param totalCnt total count
         * @param anchor anchor text
         * @return true|false
         */
        public boolean secondFilter(long totalCnt, String anchor) {
            int chMinLength = ZH_MIN_LENGTH;
            int otherMinLength = OTHER_MIN_LENGTH;
            if (totalCnt > minAnchor) {
                return false;
            }
            boolean isFilter = false;
            char[] charArrays = anchor.toCharArray();
            SecureRandom rand = new SecureRandom();
            int chZh = 0;
            for (int index = 0; index < INDEX_FIFTH; index++) {
                int randIndex = rand.nextInt(charArrays.length);
                if (isChinese(charArrays[randIndex])) {
                    chZh += 1;
                }
            }
            boolean isCh = false;
            if (chZh >= INDEX_SECOND) {
                isCh = true;
            }
            if (isCh) {
                if (anchor.length() <= chMinLength) {
                    isFilter = true;
                }
            } else {
                if (anchor.split(BLANK).length <= otherMinLength) {
                    isFilter = true;
                }
            }
            return isFilter;
        }
    }
}
`