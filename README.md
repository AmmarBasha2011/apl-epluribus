Last updated: 2026-12-07

# مكتبة epluribus للغة APL

مكتبة epluribus للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `epluribus`.

## التثبيت

```
عمار مكتبة تحميل epluribus
```

أو من داخل مشروعك:

```apl
استورد epluribus
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `epluribus`، فلازم تكون متسطبة:

```
pip install epluribus
```

## الكلمات اللي بتضيفها

**213 عنصراً عربياً** (الدوال: 202، الثوابت: 11).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `يبلوريبوس_إحصاءات_بوتستراب` | `epluribus.stats.bootstrap` | دالة |
| `يبلوريبوس_إحصاءات_بوتستراب_ديف` | `epluribus.stats.bootstrap_diff` | دالة |
| `يبلوريبوس_إحصاءات_نيوكومب_ديف` | `epluribus.stats.newcombe_diff` | دالة |
| `يبلوريبوس_إحصاءات_ويلسون` | `epluribus.stats.wilson` | دالة |
| `يبلوريبوس_إحصاءات_ينتروبي` | `epluribus.stats.entropy` | دالة |
| `يبلوريبوس_إحصاءات_ينتيرفال` | `epluribus.stats.Interval` | دالة |
| `يبلوريبوس_ديسبلي_حسب_جمّع` | `epluribus.display.ByGroup` | دالة |
| `يبلوريبوس_ديسبلي_حسب_جمّع_راو` | `epluribus.display.ByGroup.raw` | دالة |
| `يبلوريبوس_ديسبلي_حسب_جمّع_روس` | `epluribus.display.ByGroup.rows` | دالة |
| `يبلوريبوس_ديسبلي_ديفيرينسيس` | `epluribus.display.Differences` | دالة |
| `يبلوريبوس_ديسبلي_سوماري` | `epluribus.display.Summary` | دالة |
| `يبلوريبوس_ديسبلي_سوماري_روس` | `epluribus.display.Summary.rows` | دالة |
| `يبلوريبوس_ديسبلي_شاريس` | `epluribus.display.Shares` | دالة |
| `يبلوريبوس_ديسبلي_شاريس_إلى_بانداس` | `epluribus.display.Shares.to_pandas` | دالة |
| `يبلوريبوس_ديسبلي_شاريس_روس` | `epluribus.display.Shares.rows` | دالة |
| `يبلوريبوس_ديسبلي_فمت` | `epluribus.display.fmt` | دالة |
| `يبلوريبوس_ديسبلي_معلومات` | `epluribus.display.Info` | دالة |
| `يبلوريبوس_ديسبلي_معلومات_روس` | `epluribus.display.Info.rows` | دالة |
| `يبلوريبوس_ديسبلي_نص_تابل` | `epluribus.display.text_table` | دالة |
| `يبلوريبوس_ديسبلي_هتمل_تابل` | `epluribus.display.html_table` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ديسك_ذاكرة_مؤقتة` | `epluribus.cache.DiskCache` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ديسك_ذاكرة_مؤقتة_امسح` | `epluribus.cache.DiskCache.clear` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ديسك_ذاكرة_مؤقتة_جلب` | `epluribus.cache.DiskCache.get` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ديسك_ذاكرة_مؤقتة_ضبط` | `epluribus.cache.DiskCache.set` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ذاكرة_مؤقتة` | `epluribus.cache.Cache` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_جلب` | `epluribus.cache.Cache.get` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ضبط` | `epluribus.cache.Cache.set` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ميموري_ذاكرة_مؤقتة` | `epluribus.cache.MemoryCache` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ميموري_ذاكرة_مؤقتة_امسح` | `epluribus.cache.MemoryCache.clear` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ميموري_ذاكرة_مؤقتة_جلب` | `epluribus.cache.MemoryCache.get` | دالة |
| `يبلوريبوس_ذاكرة_مؤقتة_ميموري_ذاكرة_مؤقتة_ضبط` | `epluribus.cache.MemoryCache.set` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض` | `epluribus.results.FieldView` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_أرقام` | `epluribus.results.FieldView.numbers` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_أول_تشويسيس` | `epluribus.results.FieldView.first_choices` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_اري` | `epluribus.results.FieldView.array` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_بالوتس` | `epluribus.results.FieldView.ballots` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_بيرويس` | `epluribus.results.FieldView.pairwise` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_ديف` | `epluribus.results.FieldView.diff` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_ستد` | `epluribus.results.FieldView.std` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_سوماري` | `epluribus.results.FieldView.summary` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_عينة` | `epluribus.results.FieldView.sample` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_فريق` | `epluribus.results.FieldView.freq` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_قيم` | `epluribus.results.FieldView.values` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_كاونتس` | `epluribus.results.FieldView.counts` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_كوانتيليس` | `epluribus.results.FieldView.quantiles` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_متوسط` | `epluribus.results.FieldView.mean` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_متوسط_سكوريس` | `epluribus.results.FieldView.mean_scores` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_متوسط_سيليكتيد` | `epluribus.results.FieldView.mean_selected` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_معدل` | `epluribus.results.FieldView.rate` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_نمط` | `epluribus.results.FieldView.mode` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_وسيط` | `epluribus.results.FieldView.median` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_وين_شاريس` | `epluribus.results.FieldView.win_shares` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_يليكت` | `epluribus.results.FieldView.elect` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_يليكت_كل` | `epluribus.results.FieldView.elect_all` | دالة |
| `يبلوريبوس_ريسولتس_فيلد_عرض_ينتروبي` | `epluribus.results.FieldView.entropy` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع` | `epluribus.results.Grouped` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_جلب` | `epluribus.results.Grouped.get` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_حجم` | `epluribus.results.Grouped.size` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_طبّق` | `epluribus.results.Grouped.map` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد` | `epluribus.results.GroupedField` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_أول_تشويسيس` | `epluribus.results.GroupedField.first_choices` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_بيرويس` | `epluribus.results.GroupedField.pairwise` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_ديف` | `epluribus.results.GroupedField.diff` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_ستد` | `epluribus.results.GroupedField.std` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_سوماري` | `epluribus.results.GroupedField.summary` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_عينة` | `epluribus.results.GroupedField.sample` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_فريق` | `epluribus.results.GroupedField.freq` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_قيم` | `epluribus.results.GroupedField.values` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_كاونتس` | `epluribus.results.GroupedField.counts` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_كوانتيليس` | `epluribus.results.GroupedField.quantiles` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_متوسط` | `epluribus.results.GroupedField.mean` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_متوسط_سكوريس` | `epluribus.results.GroupedField.mean_scores` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_متوسط_سيليكتيد` | `epluribus.results.GroupedField.mean_selected` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_معدل` | `epluribus.results.GroupedField.rate` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_نمط` | `epluribus.results.GroupedField.mode` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_وسيط` | `epluribus.results.GroupedField.median` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_وين_شاريس` | `epluribus.results.GroupedField.win_shares` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_يليكت` | `epluribus.results.GroupedField.elect` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_يليكت_كل` | `epluribus.results.GroupedField.elect_all` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_فيلد_ينتروبي` | `epluribus.results.GroupedField.entropy` | دالة |
| `يبلوريبوس_ريسولتس_مجمّع_وساج` | `epluribus.results.Grouped.usage` | دالة |
| `يبلوريبوس_ريسولتس_نتيجة_ضبط` | `epluribus.results.ResultSet` | دالة |
| `يبلوريبوس_ريسولتس_نتيجة_ضبط_إلى_بانداس` | `epluribus.results.ResultSet.to_pandas` | دالة |
| `يبلوريبوس_ريسولتس_نتيجة_ضبط_إلى_روس` | `epluribus.results.ResultSet.to_rows` | دالة |
| `يبلوريبوس_ريسولتس_نتيجة_ضبط_اريس` | `epluribus.results.ResultSet.arrays` | دالة |
| `يبلوريبوس_ريسولتس_نتيجة_ضبط_جمّع_حسب` | `epluribus.results.ResultSet.group_by` | دالة |
| `يبلوريبوس_ريسولتس_نتيجة_ضبط_سوماري` | `epluribus.results.ResultSet.summary` | دالة |
| `يبلوريبوس_ريسولتس_نتيجة_ضبط_صفّي` | `epluribus.results.ResultSet.filter` | دالة |
| `يبلوريبوس_ريسولتس_نتيجة_ضبط_فيلد` | `epluribus.results.ResultSet.field` | دالة |
| `يبلوريبوس_ريسولتس_نتيجة_ضبط_وساج` | `epluribus.results.ResultSet.usage` | دالة |
| `يبلوريبوس_ريكوردس_ريسبونس_ميتا` | `epluribus.records.ResponseMeta` | دالة |
| `يبلوريبوس_ريكوردس_ريسبونس_ميتا_إلى_قاموس` | `epluribus.records.ResponseMeta.to_dict` | دالة |
| `يبلوريبوس_ريكوردس_ريسبونس_ميتا_فروم_قاموس` | `epluribus.records.ResponseMeta.from_dict` | دالة |
| `يبلوريبوس_ريكوردس_ريكورد` | `epluribus.records.Record` | دالة |
| `يبلوريبوس_ريكوردس_ريكورد_جلب` | `epluribus.records.Record.get` | دالة |
| `يبلوريبوس_ريكوردس_ريكورد_فلات` | `epluribus.records.Record.flat` | دالة |
| `يبلوريبوس_ريكوردس_وساج` | `epluribus.records.Usage` | دالة |
| `يبلوريبوس_سامبلير_ارون` | `epluribus.sampler.arun` | دالة |
| `يبلوريبوس_سامبلير_بلان` | `epluribus.sampler.plan` | دالة |
| `يبلوريبوس_سامبلير_بلانيد_استدعاء` | `epluribus.sampler.PlannedCall` | دالة |
| `يبلوريبوس_سامبلير_تاسك` | `epluribus.sampler.Task` | دالة |
| `يبلوريبوس_سامبلير_تاسك_ريندير` | `epluribus.sampler.Task.render` | دالة |
| `يبلوريبوس_سامبلير_ذاكرة_مؤقتة_مفتاح` | `epluribus.sampler.cache_key` | دالة |
| `يبلوريبوس_سامبلير_شغّل` | `epluribus.sampler.run` | دالة |
| `يبلوريبوس_سامبلير_ميكس` | `epluribus.sampler.Mix` | دالة |
| `يبلوريبوس_سامبلير_ميكس_دراو` | `epluribus.sampler.Mix.draw` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_اوتكوم` | `epluribus.voting.outcome.Outcome` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_اوتكوم_تيتل` | `epluribus.voting.outcome.Outcome.title` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_اوتكوم_روس` | `epluribus.voting.outcome.Outcome.rows` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_بيرويس` | `epluribus.voting.outcome.Pairwise` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_بيرويس_إلى_بانداس` | `epluribus.voting.outcome.Pairwise.to_pandas` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_بيرويس_بيتس` | `epluribus.voting.outcome.Pairwise.beats` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_بيرويس_توب_سيكليس` | `epluribus.voting.outcome.Pairwise.top_cycles` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_بيرويس_روس` | `epluribus.voting.outcome.Pairwise.rows` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_بيرويس_سيكليس` | `epluribus.voting.outcome.Pairwise.cycles` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_بيرويس_وينس` | `epluribus.voting.outcome.Pairwise.wins` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_شو` | `epluribus.voting.outcome.show` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_نوم` | `epluribus.voting.outcome.num` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_وين_شاريس` | `epluribus.voting.outcome.WinShares` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_وين_شاريس_روس` | `epluribus.voting.outcome.WinShares.rows` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_يليكتيون` | `epluribus.voting.outcome.Election` | دالة |
| `يبلوريبوس_فوتينج_اوتكوم_يليكتيون_روس` | `epluribus.voting.outcome.Election.rows` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بالوت_خطأ` | `epluribus.voting.profile.ballot_error` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل` | `epluribus.voting.profile.Profile` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_أول_بريفيرينسيس` | `epluribus.voting.profile.Profile.first_preferences` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_اس_ابروفال` | `epluribus.voting.profile.Profile.as_approval` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_اس_رانكينج` | `epluribus.voting.profile.Profile.as_ranking` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_بيرويس_كاونتس` | `epluribus.voting.profile.Profile.pairwise_counts` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_خيار` | `epluribus.voting.profile.Profile.option` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_ريسامبل` | `epluribus.voting.profile.Profile.resample` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_ريستريكت` | `epluribus.voting.profile.Profile.restrict` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_ريماب` | `epluribus.voting.profile.Profile.remap` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_عناصر` | `epluribus.voting.profile.Profile.items` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_فروم_بالوتس` | `epluribus.voting.profile.Profile.from_ballots` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_كاونتس` | `epluribus.voting.profile.Profile.counts` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_بروفيل_يليكت` | `epluribus.voting.profile.Profile.elect` | دالة |
| `يبلوريبوس_فوتينج_بروفيل_نورماليز` | `epluribus.voting.profile.normalize` | دالة |
| `يبلوريبوس_فوتينج_روليس_ابروفال` | `epluribus.voting.rules.approval` | دالة |
| `يبلوريبوس_فوتينج_روليس_بلوراليتي` | `epluribus.voting.rules.plurality` | دالة |
| `يبلوريبوس_فوتينج_روليس_بوردا` | `epluribus.voting.rules.borda` | دالة |
| `يبلوريبوس_فوتينج_روليس_بيرويس` | `epluribus.voting.rules.pairwise` | دالة |
| `يبلوريبوس_فوتينج_روليس_توب_تو` | `epluribus.voting.rules.top_two` | دالة |
| `يبلوريبوس_فوتينج_روليس_جلب_رول` | `epluribus.voting.rules.get_rule` | دالة |
| `يبلوريبوس_فوتينج_روليس_رول` | `epluribus.voting.rules.Rule` | دالة |
| `يبلوريبوس_فوتينج_روليس_روليس_فور` | `epluribus.voting.rules.rules_for` | دالة |
| `يبلوريبوس_فوتينج_روليس_ستار` | `epluribus.voting.rules.star` | دالة |
| `يبلوريبوس_فوتينج_روليس_ستشولز` | `epluribus.voting.rules.schulze` | دالة |
| `يبلوريبوس_فوتينج_روليس_سكور` | `epluribus.voting.rules.score` | دالة |
| `يبلوريبوس_فوتينج_روليس_كوبيلاند` | `epluribus.voting.rules.copeland` | دالة |
| `يبلوريبوس_فوتينج_روليس_كوندورسيت` | `epluribus.voting.rules.condorcet` | دالة |
| `يبلوريبوس_فوتينج_روليس_ماجوريتي` | `epluribus.voting.rules.majority` | دالة |
| `يبلوريبوس_فوتينج_روليس_وين_شاريس` | `epluribus.voting.rules.win_shares` | دالة |
| `يبلوريبوس_فوتينج_روليس_يرف` | `epluribus.voting.rules.irv` | دالة |
| `يبلوريبوس_فوتينج_روليس_يليكت` | `epluribus.voting.rules.elect` | دالة |
| `يبلوريبوس_فوتينج_روليس_يليكت_كل` | `epluribus.voting.rules.elect_all` | دالة |
| `يبلوريبوس_فيلدس_ترتيبي` | `epluribus.fields.Ordinal` | دالة |
| `يبلوريبوس_فيلدس_رانكينج` | `epluribus.fields.Ranking` | دالة |
| `يبلوريبوس_فيلدس_رانكينج_خيارات` | `epluribus.fields.ranking_options` | دالة |
| `يبلوريبوس_فيلدس_ستشيما_سبيكس` | `epluribus.fields.schema_specs` | دالة |
| `يبلوريبوس_فيلدس_سكوريس` | `epluribus.fields.Scores` | دالة |
| `يبلوريبوس_فيلدس_فيلد_سبيك` | `epluribus.fields.FieldSpec` | دالة |
| `يبلوريبوس_فيلدس_فيلد_سبيك_رانك` | `epluribus.fields.FieldSpec.rank` | دالة |
| `يبلوريبوس_فيلدس_كاتيجوريكال` | `epluribus.fields.Categorical` | دالة |
| `يبلوريبوس_فيلدس_كيند` | `epluribus.fields.Kind` | دالة |
| `يبلوريبوس_فيلدس_نص` | `epluribus.fields.Text` | دالة |
| `يبلوريبوس_فيلدس_نوميريك` | `epluribus.fields.Numeric` | دالة |
| `يبلوريبوس_فيلدس_ونوراب_وبتيونال` | `epluribus.fields.unwrap_optional` | دالة |
| `يبلوريبوس_فيلدس_ينفير_سبيك` | `epluribus.fields.infer_spec` | دالة |
| `يبلوريبوس_كلينتس_أساس_جينيراتيون` | `epluribus.clients.base.Generation` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت` | `epluribus.clients.base.Client` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_اجينيرات` | `epluribus.clients.base.Client.agenerate` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_انتظار_ريدي` | `epluribus.clients.base.Client.wait_ready` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_باوس` | `epluribus.clients.base.Client.pause` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_بداية_شغّل` | `epluribus.clients.base.Client.begin_run` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_تشيك` | `epluribus.clients.base.Client.check` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_ذاكرة_مؤقتة_يدينتيتي` | `epluribus.clients.base.Client.cache_identity` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_سيتينجس` | `epluribus.clients.base.Client.settings` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_فاليدات` | `epluribus.clients.base.Client.validate` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_كوست` | `epluribus.clients.base.Client.cost` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_لوب_لوكال` | `epluribus.clients.base.Client.loop_local` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_ليميتير` | `epluribus.clients.base.Client.limiter` | دالة |
| `يبلوريبوس_كلينتس_أساس_كلينت_نهاية_شغّل` | `epluribus.clients.base.Client.end_run` | دالة |
| `يبلوريبوس_كلينتس_انثروبيك_انثروبيك_كلينت` | `epluribus.clients.anthropic.AnthropicClient` | دالة |
| `يبلوريبوس_كلينتس_انثروبيك_انثروبيك_كلينت_اجينيرات` | `epluribus.clients.anthropic.AnthropicClient.agenerate` | دالة |
| `يبلوريبوس_كلينتس_انثروبيك_انثروبيك_كلينت_تشيك` | `epluribus.clients.anthropic.AnthropicClient.check` | دالة |
| `يبلوريبوس_كلينتس_انثروبيك_انثروبيك_كلينت_ريكويست` | `epluribus.clients.anthropic.AnthropicClient.request` | دالة |
| `يبلوريبوس_كلينتس_انثروبيك_انثروبيك_كلينت_سيتينجس` | `epluribus.clients.anthropic.AnthropicClient.settings` | دالة |
| `يبلوريبوس_كلينتس_فاك_فاك_كلينت` | `epluribus.clients.fake.FakeClient` | دالة |
| `يبلوريبوس_كلينتس_فاك_فاك_كلينت_اجينيرات` | `epluribus.clients.fake.FakeClient.agenerate` | دالة |
| `يبلوريبوس_كلينتس_فاك_فاك_كلينت_ذاكرة_مؤقتة_يدينتيتي` | `epluribus.clients.fake.FakeClient.cache_identity` | دالة |
| `يبلوريبوس_كلينتس_وبيني_افتح_AI_كلينت` | `epluribus.clients.openai.OpenAIClient` | دالة |
| `يبلوريبوس_كلينتس_وبيني_افتح_AI_كلينت_اجينيرات` | `epluribus.clients.openai.OpenAIClient.agenerate` | دالة |
| `يبلوريبوس_كلينتس_وبيني_افتح_AI_كلينت_تشيك` | `epluribus.clients.openai.OpenAIClient.check` | دالة |
| `يبلوريبوس_كلينتس_وبيني_افتح_AI_كلينت_ريكويست` | `epluribus.clients.openai.OpenAIClient.request` | دالة |
| `يبلوريبوس_كلينتس_وبيني_افتح_AI_كلينت_سيتينجس` | `epluribus.clients.openai.OpenAIClient.settings` | دالة |
| `يبلوريبوس_يرورس_استدعاء_خطأ` | `epluribus.errors.CallError` | دالة |
| `يبلوريبوس_يرورس_بروفيدير_خطأ` | `epluribus.errors.ProviderError` | دالة |
| `يبلوريبوس_يرورس_ترونكاتيد_خطأ` | `epluribus.errors.TruncatedError` | دالة |
| `يبلوريبوس_يرورس_ريفوسال_خطأ` | `epluribus.errors.RefusalError` | دالة |
| `يبلوريبوس_يرورس_كيند_خطأ` | `epluribus.errors.KindError` | دالة |
| `يبلوريبوس_يرورس_يبلوريبوس_خطأ` | `epluribus.errors.EpluribusError` | دالة |
| `يبلوريبوس_يرورس_ينفاليد_اوتبوت_خطأ` | `epluribus.errors.InvalidOutputError` | دالة |
| `يبلوريبوس_سامبلير_MAX_RETRY_WAIT` | `epluribus.sampler.MAX_RETRY_WAIT` | ثابت |
| `يبلوريبوس_فوتينج_روليس_EPS` | `epluribus.voting.rules.EPS` | ثابت |
| `يبلوريبوس_فيلدس_MAX_INT_ليفيلس` | `epluribus.fields.MAX_INT_LEVELS` | ثابت |
| `يبلوريبوس_فيلدس_كيند_MULTI_سيليكت` | `epluribus.fields.Kind.MULTI_SELECT` | ثابت |
| `يبلوريبوس_فيلدس_كيند_TEXT` | `epluribus.fields.Kind.TEXT` | ثابت |
| `يبلوريبوس_فيلدس_كيند_بولين` | `epluribus.fields.Kind.BOOLEAN` | ثابت |
| `يبلوريبوس_فيلدس_كيند_ترتيبي` | `epluribus.fields.Kind.ORDINAL` | ثابت |
| `يبلوريبوس_فيلدس_كيند_رانكينج` | `epluribus.fields.Kind.RANKING` | ثابت |
| `يبلوريبوس_فيلدس_كيند_سكوريس` | `epluribus.fields.Kind.SCORES` | ثابت |
| `يبلوريبوس_فيلدس_كيند_كاتيجوريكال` | `epluribus.fields.Kind.CATEGORICAL` | ثابت |
| `يبلوريبوس_فيلدس_كيند_نوميريك` | `epluribus.fields.Kind.NUMERIC` | ثابت |
