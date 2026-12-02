# مكتبة lmfit للغة APL

ملاءمة المنحنيات. كلمات عربية للغة APL تلف حزمة Python الحقيقية `lmfit`.

## التثبيت

```
عمار مكتبة تحميل lmfit
```

أو من داخل مشروعك:

```apl
استورد lmfit
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `lmfit`، فلازم تكون متسطبة:

```
pip install lmfit
```

## الكلمات اللي بتضيفها

**242 عنصراً عربياً** (الدوال: 225، الثوابت: 17).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `إل_إم_فيت_باراميتير_إنشاء_بارامس` | `lmfit.parameter.create_params` | دالة |
| `إل_إم_فيت_باراميتير_استيفال_ويث_ونسيرتينتيس` | `lmfit.parameter.asteval_with_uncertainties` | دالة |
| `إل_إم_فيت_باراميتير_باراميتير` | `lmfit.parameter.Parameter` | دالة |
| `إل_إم_فيت_باراميتير_باراميتير_سكال_جرادينت` | `lmfit.parameter.Parameter.scale_gradient` | دالة |
| `إل_إم_فيت_باراميتير_باراميتير_سيتوب_باوندس` | `lmfit.parameter.Parameter.setup_bounds` | دالة |
| `إل_إم_فيت_باراميتير_باراميتير_ضبط` | `lmfit.parameter.Parameter.set` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس` | `lmfit.parameter.Parameters` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_أضف` | `lmfit.parameter.Parameters.add` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_أضف_كثير` | `lmfit.parameter.Parameters.add_many` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_إنشاء_وفارس` | `lmfit.parameter.Parameters.create_uvars` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_انسخ` | `lmfit.parameter.Parameters.copy` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_بريتي_برينت` | `lmfit.parameter.Parameters.pretty_print` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_بريتي_ريبر` | `lmfit.parameter.Parameters.pretty_repr` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_حدّث` | `lmfit.parameter.Parameters.update` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_حدّث_كونسترينتس` | `lmfit.parameter.Parameters.update_constraints` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_حمّل` | `lmfit.parameter.Parameters.load` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_دومبس` | `lmfit.parameter.Parameters.dumps` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_ضبط` | `lmfit.parameter.Parameters.set` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_فالويسديكت` | `lmfit.parameter.Parameters.valuesdict` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_فرّغ` | `lmfit.parameter.Parameters.dump` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_لودس` | `lmfit.parameter.Parameters.loads` | دالة |
| `إل_إم_فيت_باراميتير_باراميتيرس_يفال` | `lmfit.parameter.Parameters.eval` | دالة |
| `إل_إم_فيت_باراميتير_تشيك_است_يرورس` | `lmfit.parameter.check_ast_errors` | دالة |
| `إل_إم_فيت_باراميتير_وريتير` | `lmfit.parameter.Writer` | دالة |
| `إل_إم_فيت_باراميتير_وريتير_اكتب` | `lmfit.parameter.Writer.write` | دالة |
| `إل_إم_فيت_برينتفونكس_الفانوميريك_رتّب` | `lmfit.printfuncs.alphanumeric_sort` | دالة |
| `إل_إم_فيت_برينتفونكس_بارامس_هتمل_تابل` | `lmfit.printfuncs.params_html_table` | دالة |
| `إل_إم_فيت_برينتفونكس_ترو` | `lmfit.printfuncs.trow` | دالة |
| `إل_إم_فيت_برينتفونكس_جفورمات` | `lmfit.printfuncs.gformat` | دالة |
| `إل_إم_فيت_برينتفونكس_جيتفلوت_اتر` | `lmfit.printfuncs.getfloat_attr` | دالة |
| `إل_إم_فيت_برينتفونكس_ركول` | `lmfit.printfuncs.rcol` | دالة |
| `إل_إم_فيت_برينتفونكس_ريبورت_سي` | `lmfit.printfuncs.report_ci` | دالة |
| `إل_إم_فيت_برينتفونكس_ريبورت_فيت` | `lmfit.printfuncs.report_fit` | دالة |
| `إل_إم_فيت_برينتفونكس_سي_ريبورت` | `lmfit.printfuncs.ci_report` | دالة |
| `إل_إم_فيت_برينتفونكس_فيت_ريبورت` | `lmfit.printfuncs.fit_report` | دالة |
| `إل_إم_فيت_برينتفونكس_فيتريبورت_هتمل_تابل` | `lmfit.printfuncs.fitreport_html_table` | دالة |
| `إل_إم_فيت_برينتفونكس_كوريل_تابل` | `lmfit.printfuncs.correl_table` | دالة |
| `إل_إم_فيت_برينتفونكس_لكول` | `lmfit.printfuncs.lcol` | دالة |
| `إل_إم_فيت_جسونوتيلس_جد_يمبورتير` | `lmfit.jsonutils.find_importer` | دالة |
| `إل_إم_فيت_جسونوتيلس_ديكود_4_جس` | `lmfit.jsonutils.decode4js` | دالة |
| `إل_إم_فيت_جسونوتيلس_يمبورت_فروم` | `lmfit.jsonutils.import_from` | دالة |
| `إل_إم_فيت_جسونوتيلس_ينكود_4_جس` | `lmfit.jsonutils.encode4js` | دالة |
| `إل_إم_فيت_كونفيدينك_انسخ_فالس` | `lmfit.confidence.copy_vals` | دالة |
| `إل_إم_فيت_كونفيدينك_ريستور_فالس` | `lmfit.confidence.restore_vals` | دالة |
| `إل_إم_فيت_كونفيدينك_طبّق_تراك_إلى_ناميس` | `lmfit.confidence.map_trace_to_names` | دالة |
| `إل_إم_فيت_كونفيدينك_ف_كومبار` | `lmfit.confidence.f_compare` | دالة |
| `إل_إم_فيت_كونفيدينك_كونف_ينتيرفال` | `lmfit.confidence.conf_interval` | دالة |
| `إل_إم_فيت_كونفيدينك_كونف_ينتيرفال_2_د` | `lmfit.confidence.conf_interval2d` | دالة |
| `إل_إم_فيت_كونفيدينك_كونفيدينك_ينتيرفال` | `lmfit.confidence.ConfidenceInterval` | دالة |
| `إل_إم_فيت_كونفيدينك_كونفيدينك_ينتيرفال_جد_حد` | `lmfit.confidence.ConfidenceInterval.find_limit` | دالة |
| `إل_إم_فيت_كونفيدينك_كونفيدينك_ينتيرفال_ريسيت_فالس` | `lmfit.confidence.ConfidenceInterval.reset_vals` | دالة |
| `إل_إم_فيت_كونفيدينك_كونفيدينك_ينتيرفال_كالك_بروب` | `lmfit.confidence.ConfidenceInterval.calc_prob` | دالة |
| `إل_إم_فيت_كونفيدينك_كونفيدينك_ينتيرفال_كالك_سي` | `lmfit.confidence.ConfidenceInterval.calc_ci` | دالة |
| `إل_إم_فيت_كونفيدينك_كونفيدينك_ينتيرفال_كالك_كل_سي` | `lmfit.confidence.ConfidenceInterval.calc_all_ci` | دالة |
| `إل_إم_فيت_لينيشابيس_أسّي` | `lmfit.lineshapes.exponential` | دالة |
| `إل_إم_فيت_لينيشابيس_بارابوليك` | `lmfit.lineshapes.parabolic` | دالة |
| `إل_إم_فيت_لينيشابيس_بريت_ويجنير` | `lmfit.lineshapes.breit_wigner` | دالة |
| `إل_إم_فيت_لينيشابيس_بفويجت` | `lmfit.lineshapes.pvoigt` | دالة |
| `إل_إم_فيت_لينيشابيس_بوس` | `lmfit.lineshapes.bose` | دالة |
| `إل_إم_فيت_لينيشابيس_بويرلاو` | `lmfit.lineshapes.powerlaw` | دالة |
| `إل_إم_فيت_لينيشابيس_بيرسون_4` | `lmfit.lineshapes.pearson4` | دالة |
| `إل_إم_فيت_لينيشابيس_بيرسون_7` | `lmfit.lineshapes.pearson7` | دالة |
| `إل_إم_فيت_لينيشابيس_ثيرمال_ديستريبوتيون` | `lmfit.lineshapes.thermal_distribution` | دالة |
| `إل_إم_فيت_لينيشابيس_جاوسيان` | `lmfit.lineshapes.gaussian` | دالة |
| `إل_إم_فيت_لينيشابيس_جاوسيان_2_د` | `lmfit.lineshapes.gaussian2d` | دالة |
| `إل_إم_فيت_لينيشابيس_دامبيد_وسيلاتور` | `lmfit.lineshapes.damped_oscillator` | دالة |
| `إل_إم_فيت_لينيشابيس_دهو` | `lmfit.lineshapes.dho` | دالة |
| `إل_إم_فيت_لينيشابيس_دونياتش` | `lmfit.lineshapes.doniach` | دالة |
| `إل_إم_فيت_لينيشابيس_ريكتانجل` | `lmfit.lineshapes.rectangle` | دالة |
| `إل_إم_فيت_لينيشابيس_ستودينتس_ت` | `lmfit.lineshapes.students_t` | دالة |
| `إل_إم_فيت_لينيشابيس_ستيب` | `lmfit.lineshapes.step` | دالة |
| `إل_إم_فيت_لينيشابيس_سكيويد_جاوسيان` | `lmfit.lineshapes.skewed_gaussian` | دالة |
| `إل_إم_فيت_لينيشابيس_سكيويد_فويجت` | `lmfit.lineshapes.skewed_voigt` | دالة |
| `إل_إم_فيت_لينيشابيس_سين` | `lmfit.lineshapes.sine` | دالة |
| `إل_إم_فيت_لينيشابيس_فويجت` | `lmfit.lineshapes.voigt` | دالة |
| `إل_إم_فيت_لينيشابيس_فيرمي` | `lmfit.lineshapes.fermi` | دالة |
| `إل_إم_فيت_لينيشابيس_قسّم_لورينتزيان` | `lmfit.lineshapes.split_lorentzian` | دالة |
| `إل_إم_فيت_لينيشابيس_لوجنورمال` | `lmfit.lineshapes.lognormal` | دالة |
| `إل_إم_فيت_لينيشابيس_لوجيستيك` | `lmfit.lineshapes.logistic` | دالة |
| `إل_إم_فيت_لينيشابيس_لورينتزيان` | `lmfit.lineshapes.lorentzian` | دالة |
| `إل_إم_فيت_لينيشابيس_لينير` | `lmfit.lineshapes.linear` | دالة |
| `إل_إم_فيت_لينيشابيس_موفات` | `lmfit.lineshapes.moffat` | دالة |
| `إل_إم_فيت_لينيشابيس_نوت_زيرو` | `lmfit.lineshapes.not_zero` | دالة |
| `إل_إم_فيت_لينيشابيس_يكسبجاوسيان` | `lmfit.lineshapes.expgaussian` | دالة |
| `إل_إم_فيت_لينيشابيس_يكسبسين` | `lmfit.lineshapes.expsine` | دالة |
| `إل_إم_فيت_موديل_بروباجات_ير` | `lmfit.model.propagate_err` | دالة |
| `إل_إم_فيت_موديل_جلب_ريدوسير` | `lmfit.model.get_reducer` | دالة |
| `إل_إم_فيت_موديل_حمّل_موديل` | `lmfit.model.load_model` | دالة |
| `إل_إم_فيت_موديل_حمّل_موديلريسولت` | `lmfit.model.load_modelresult` | دالة |
| `إل_إم_فيت_موديل_ساف_موديل` | `lmfit.model.save_model` | دالة |
| `إل_إم_فيت_موديل_ساف_موديلريسولت` | `lmfit.model.save_modelresult` | دالة |
| `إل_إم_فيت_موديل_كومبوسيت_موديل` | `lmfit.model.CompositeModel` | دالة |
| `إل_إم_فيت_موديل_كومبوسيت_موديل_بوست_فيت` | `lmfit.model.CompositeModel.post_fit` | دالة |
| `إل_إم_فيت_موديل_كومبوسيت_موديل_يفال` | `lmfit.model.CompositeModel.eval` | دالة |
| `إل_إم_فيت_موديل_كومبوسيت_موديل_يفال_كومبونينتس` | `lmfit.model.CompositeModel.eval_components` | دالة |
| `إل_إم_فيت_موديل_كويرك_اريليك` | `lmfit.model.coerce_arraylike` | دالة |
| `إل_إم_فيت_موديل_موديل` | `lmfit.model.Model` | دالة |
| `إل_إم_فيت_موديل_موديل_انسخ` | `lmfit.model.Model.copy` | دالة |
| `إل_إم_فيت_موديل_موديل_برينت_بارام_هينتس` | `lmfit.model.Model.print_param_hints` | دالة |
| `إل_إم_فيت_موديل_موديل_بوست_فيت` | `lmfit.model.Model.post_fit` | دالة |
| `إل_إم_فيت_موديل_موديل_جويس` | `lmfit.model.Model.guess` | دالة |
| `إل_إم_فيت_موديل_موديل_حمّل` | `lmfit.model.Model.load` | دالة |
| `إل_إم_فيت_موديل_موديل_دومبس` | `lmfit.model.Model.dumps` | دالة |
| `إل_إم_فيت_موديل_موديل_ضبط_بارام_هينت` | `lmfit.model.Model.set_param_hint` | دالة |
| `إل_إم_فيت_موديل_موديل_فرّغ` | `lmfit.model.Model.dump` | دالة |
| `إل_إم_فيت_موديل_موديل_فيت` | `lmfit.model.Model.fit` | دالة |
| `إل_إم_فيت_موديل_موديل_لودس` | `lmfit.model.Model.loads` | دالة |
| `إل_إم_فيت_موديل_موديل_ماك_بارامس` | `lmfit.model.Model.make_params` | دالة |
| `إل_إم_فيت_موديل_موديل_ماك_فونكارجس` | `lmfit.model.Model.make_funcargs` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة` | `lmfit.model.ModelResult` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_بلوت` | `lmfit.model.ModelResult.plot` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_بلوت_ريسيدوالس` | `lmfit.model.ModelResult.plot_residuals` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_بلوت_فيت` | `lmfit.model.ModelResult.plot_fit` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_حمّل` | `lmfit.model.ModelResult.load` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_دومبس` | `lmfit.model.ModelResult.dumps` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_سوماري` | `lmfit.model.ModelResult.summary` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_سي_ريبورت` | `lmfit.model.ModelResult.ci_report` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_فرّغ` | `lmfit.model.ModelResult.dump` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_فيت` | `lmfit.model.ModelResult.fit` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_فيت_ريبورت` | `lmfit.model.ModelResult.fit_report` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_كونف_ينتيرفال` | `lmfit.model.ModelResult.conf_interval` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_لودس` | `lmfit.model.ModelResult.loads` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_يفال` | `lmfit.model.ModelResult.eval` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_يفال_كومبونينتس` | `lmfit.model.ModelResult.eval_components` | دالة |
| `إل_إم_فيت_موديل_موديل_نتيجة_يفال_ونسيرتينتي` | `lmfit.model.ModelResult.eval_uncertainty` | دالة |
| `إل_إم_فيت_موديل_موديل_يفال` | `lmfit.model.Model.eval` | دالة |
| `إل_إم_فيت_موديل_موديل_يفال_كومبونينتس` | `lmfit.model.Model.eval_components` | دالة |
| `إل_إم_فيت_موديلس_أسّي_جاوسيان_موديل` | `lmfit.models.ExponentialGaussianModel` | دالة |
| `إل_إم_فيت_موديلس_أسّي_جاوسيان_موديل_جويس` | `lmfit.models.ExponentialGaussianModel.guess` | دالة |
| `إل_إم_فيت_موديلس_أسّي_موديل` | `lmfit.models.ExponentialModel` | دالة |
| `إل_إم_فيت_موديلس_أسّي_موديل_جويس` | `lmfit.models.ExponentialModel.guess` | دالة |
| `إل_إم_فيت_موديلس_بريت_ويجنير_موديل` | `lmfit.models.BreitWignerModel` | دالة |
| `إل_إم_فيت_موديلس_بريت_ويجنير_موديل_جويس` | `lmfit.models.BreitWignerModel.guess` | دالة |
| `إل_إم_فيت_موديلس_بسيودو_فويجت_موديل` | `lmfit.models.PseudoVoigtModel` | دالة |
| `إل_إم_فيت_موديلس_بسيودو_فويجت_موديل_جويس` | `lmfit.models.PseudoVoigtModel.guess` | دالة |
| `إل_إم_فيت_موديلس_بوس_موديل` | `lmfit.models.BoseModel` | دالة |
| `إل_إم_فيت_موديلس_بوس_موديل_جويس` | `lmfit.models.BoseModel.guess` | دالة |
| `إل_إم_فيت_موديلس_بوير_لاو_موديل` | `lmfit.models.PowerLawModel` | دالة |
| `إل_إم_فيت_موديلس_بوير_لاو_موديل_جويس` | `lmfit.models.PowerLawModel.guess` | دالة |
| `إل_إم_فيت_موديلس_بيرسون_4_موديل` | `lmfit.models.Pearson4Model` | دالة |
| `إل_إم_فيت_موديلس_بيرسون_4_موديل_جويس` | `lmfit.models.Pearson4Model.guess` | دالة |
| `إل_إم_فيت_موديلس_بيرسون_7_موديل` | `lmfit.models.Pearson7Model` | دالة |
| `إل_إم_فيت_موديلس_بيرسون_7_موديل_جويس` | `lmfit.models.Pearson7Model.guess` | دالة |
| `إل_إم_فيت_موديلس_ثيرمال_ديستريبوتيون_موديل` | `lmfit.models.ThermalDistributionModel` | دالة |
| `إل_إم_فيت_موديلس_ثيرمال_ديستريبوتيون_موديل_جويس` | `lmfit.models.ThermalDistributionModel.guess` | دالة |
| `إل_إم_فيت_موديلس_جاوسيان_2_د_موديل` | `lmfit.models.Gaussian2dModel` | دالة |
| `إل_إم_فيت_موديلس_جاوسيان_2_د_موديل_جويس` | `lmfit.models.Gaussian2dModel.guess` | دالة |
| `إل_إم_فيت_موديلس_جاوسيان_موديل` | `lmfit.models.GaussianModel` | دالة |
| `إل_إم_فيت_موديلس_جاوسيان_موديل_جويس` | `lmfit.models.GaussianModel.guess` | دالة |
| `إل_إم_فيت_موديلس_جويس_ثيرمال` | `lmfit.models.guess_thermal` | دالة |
| `إل_إم_فيت_موديلس_جويس_فروم_بيك` | `lmfit.models.guess_from_peak` | دالة |
| `إل_إم_فيت_موديلس_جويس_فروم_بيك_2_د` | `lmfit.models.guess_from_peak2d` | دالة |
| `إل_إم_فيت_موديلس_حدّث_بارام_فالس` | `lmfit.models.update_param_vals` | دالة |
| `إل_إم_فيت_موديلس_دامبيد_هارمونيك_وسيلاتور_موديل` | `lmfit.models.DampedHarmonicOscillatorModel` | دالة |
| `إل_إم_فيت_موديلس_دامبيد_هارمونيك_وسيلاتور_موديل_جويس` | `lmfit.models.DampedHarmonicOscillatorModel.guess` | دالة |
| `إل_إم_فيت_موديلس_دامبيد_وسيلاتور_موديل` | `lmfit.models.DampedOscillatorModel` | دالة |
| `إل_إم_فيت_موديلس_دامبيد_وسيلاتور_موديل_جويس` | `lmfit.models.DampedOscillatorModel.guess` | دالة |
| `إل_إم_فيت_موديلس_دونياتش_موديل` | `lmfit.models.DoniachModel` | دالة |
| `إل_إم_فيت_موديلس_دونياتش_موديل_جويس` | `lmfit.models.DoniachModel.guess` | دالة |
| `إل_إم_فيت_موديلس_ديمينسيونال_خطأ` | `lmfit.models.DimensionalError` | دالة |
| `إل_إم_فيت_موديلس_ريكتانجل_موديل` | `lmfit.models.RectangleModel` | دالة |
| `إل_إم_فيت_موديلس_ريكتانجل_موديل_جويس` | `lmfit.models.RectangleModel.guess` | دالة |
| `إل_إم_فيت_موديلس_سبلين_موديل` | `lmfit.models.SplineModel` | دالة |
| `إل_إم_فيت_موديلس_سبلين_موديل_جويس` | `lmfit.models.SplineModel.guess` | دالة |
| `إل_إم_فيت_موديلس_ستودينتس_T_موديل` | `lmfit.models.StudentsTModel` | دالة |
| `إل_إم_فيت_موديلس_ستودينتس_T_موديل_جويس` | `lmfit.models.StudentsTModel.guess` | دالة |
| `إل_إم_فيت_موديلس_ستيب_موديل` | `lmfit.models.StepModel` | دالة |
| `إل_إم_فيت_موديلس_ستيب_موديل_جويس` | `lmfit.models.StepModel.guess` | دالة |
| `إل_إم_فيت_موديلس_سكيويد_جاوسيان_موديل` | `lmfit.models.SkewedGaussianModel` | دالة |
| `إل_إم_فيت_موديلس_سكيويد_جاوسيان_موديل_جويس` | `lmfit.models.SkewedGaussianModel.guess` | دالة |
| `إل_إم_فيت_موديلس_سكيويد_فويجت_موديل` | `lmfit.models.SkewedVoigtModel` | دالة |
| `إل_إم_فيت_موديلس_سكيويد_فويجت_موديل_جويس` | `lmfit.models.SkewedVoigtModel.guess` | دالة |
| `إل_إم_فيت_موديلس_سين_موديل` | `lmfit.models.SineModel` | دالة |
| `إل_إم_فيت_موديلس_سين_موديل_جويس` | `lmfit.models.SineModel.guess` | دالة |
| `إل_إم_فيت_موديلس_فوهم_يكسبر` | `lmfit.models.fwhm_expr` | دالة |
| `إل_إم_فيت_موديلس_فويجت_موديل` | `lmfit.models.VoigtModel` | دالة |
| `إل_إم_فيت_موديلس_فويجت_موديل_جويس` | `lmfit.models.VoigtModel.guess` | دالة |
| `إل_إم_فيت_موديلس_فيرمي_موديل` | `lmfit.models.FermiModel` | دالة |
| `إل_إم_فيت_موديلس_فيرمي_موديل_جويس` | `lmfit.models.FermiModel.guess` | دالة |
| `إل_إم_فيت_موديلس_قسّم_لورينتزيان_موديل` | `lmfit.models.SplitLorentzianModel` | دالة |
| `إل_إم_فيت_موديلس_قسّم_لورينتزيان_موديل_جويس` | `lmfit.models.SplitLorentzianModel.guess` | دالة |
| `إل_إم_فيت_موديلس_كثير_حدود_موديل` | `lmfit.models.PolynomialModel` | دالة |
| `إل_إم_فيت_موديلس_كثير_حدود_موديل_جويس` | `lmfit.models.PolynomialModel.guess` | دالة |
| `إل_إم_فيت_موديلس_كوادراتيك_موديل` | `lmfit.models.QuadraticModel` | دالة |
| `إل_إم_فيت_موديلس_كوادراتيك_موديل_جويس` | `lmfit.models.QuadraticModel.guess` | دالة |
| `إل_إم_فيت_موديلس_كومبليكس_كونستانت_موديل` | `lmfit.models.ComplexConstantModel` | دالة |
| `إل_إم_فيت_موديلس_كومبليكس_كونستانت_موديل_جويس` | `lmfit.models.ComplexConstantModel.guess` | دالة |
| `إل_إم_فيت_موديلس_كونستانت_موديل` | `lmfit.models.ConstantModel` | دالة |
| `إل_إم_فيت_موديلس_كونستانت_موديل_جويس` | `lmfit.models.ConstantModel.guess` | دالة |
| `إل_إم_فيت_موديلس_لوجنورمال_موديل` | `lmfit.models.LognormalModel` | دالة |
| `إل_إم_فيت_موديلس_لوجنورمال_موديل_جويس` | `lmfit.models.LognormalModel.guess` | دالة |
| `إل_إم_فيت_موديلس_لورينتزيان_موديل` | `lmfit.models.LorentzianModel` | دالة |
| `إل_إم_فيت_موديلس_لورينتزيان_موديل_جويس` | `lmfit.models.LorentzianModel.guess` | دالة |
| `إل_إم_فيت_موديلس_لينير_موديل` | `lmfit.models.LinearModel` | دالة |
| `إل_إم_فيت_موديلس_لينير_موديل_جويس` | `lmfit.models.LinearModel.guess` | دالة |
| `إل_إم_فيت_موديلس_موفات_موديل` | `lmfit.models.MoffatModel` | دالة |
| `إل_إم_فيت_موديلس_موفات_موديل_جويس` | `lmfit.models.MoffatModel.guess` | دالة |
| `إل_إم_فيت_موديلس_هيغت_يكسبر` | `lmfit.models.height_expr` | دالة |
| `إل_إم_فيت_موديلس_يكسبريسيون_موديل` | `lmfit.models.ExpressionModel` | دالة |
| `إل_إم_فيت_مينيميزير_ابورت_فيت_استثناء` | `lmfit.minimizer.AbortFitException` | دالة |
| `إل_إم_فيت_مينيميزير_ثيسفونكنام` | `lmfit.minimizer.thisfuncname` | دالة |
| `إل_إم_فيت_مينيميزير_ريدوك_تشيسكوار` | `lmfit.minimizer.reduce_chisquare` | دالة |
| `إل_إم_فيت_مينيميزير_ريدوك_كاوتشيلوجبدف` | `lmfit.minimizer.reduce_cauchylogpdf` | دالة |
| `إل_إم_فيت_مينيميزير_ريدوك_نيجينتروبي` | `lmfit.minimizer.reduce_negentropy` | دالة |
| `إل_إم_فيت_مينيميزير_كانديدات` | `lmfit.minimizer.Candidate` | دالة |
| `إل_إم_فيت_مينيميزير_كويرك_عشري_64` | `lmfit.minimizer.coerce_float64` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميز` | `lmfit.minimizer.minimize` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير` | `lmfit.minimizer.Minimizer` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_استثناء` | `lmfit.minimizer.MinimizerException` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_امبجو` | `lmfit.minimizer.Minimizer.ampgo` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_باسينهوبينج` | `lmfit.minimizer.Minimizer.basinhopping` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_بروت` | `lmfit.minimizer.Minimizer.brute` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_بريبار_فيت` | `lmfit.minimizer.Minimizer.prepare_fit` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_بينالتي` | `lmfit.minimizer.Minimizer.penalty` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_دوال_انيلينج` | `lmfit.minimizer.Minimizer.dual_annealing` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_سكالار_مينيميز` | `lmfit.minimizer.Minimizer.scalar_minimize` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_شجو` | `lmfit.minimizer.Minimizer.shgo` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_ضبط_أقصى_نفيف` | `lmfit.minimizer.Minimizer.set_max_nfev` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_ليست_سكواريس` | `lmfit.minimizer.Minimizer.least_squares` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_ليستسق` | `lmfit.minimizer.Minimizer.leastsq` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_مينيميز` | `lmfit.minimizer.Minimizer.minimize` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_نتيجة` | `lmfit.minimizer.MinimizerResult` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_نتيجة_شو_كانديداتيس` | `lmfit.minimizer.MinimizerResult.show_candidates` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_ونبريبار_فيت` | `lmfit.minimizer.Minimizer.unprepare_fit` | دالة |
| `إل_إم_فيت_مينيميزير_مينيميزير_يمسي` | `lmfit.minimizer.Minimizer.emcee` | دالة |
| `إل_إم_فيت_برينتفونكس_HAS_نومديفتولس` | `lmfit.printfuncs.HAS_NUMDIFFTOOLS` | ثابت |
| `إل_إم_فيت_جسونوتيلس_HAS_DILL` | `lmfit.jsonutils.HAS_DILL` | ثابت |
| `إل_إم_فيت_فيرسيون_TYPE_تشيكينج` | `lmfit.version.TYPE_CHECKING` | ثابت |
| `إل_إم_فيت_كونفيدينك_CONF_ERR_GEN` | `lmfit.confidence.CONF_ERR_GEN` | ثابت |
| `إل_إم_فيت_كونفيدينك_CONF_ERR_NVARS` | `lmfit.confidence.CONF_ERR_NVARS` | ثابت |
| `إل_إم_فيت_كونفيدينك_CONF_ERR_ستدير` | `lmfit.confidence.CONF_ERR_STDERR` | ثابت |
| `إل_إم_فيت_موديلس_سبلين_موديل_DIM_ERR` | `lmfit.models.SplineModel.DIM_ERR` | ثابت |
| `إل_إم_فيت_موديلس_سبلين_موديل_MAX_KNOTS` | `lmfit.models.SplineModel.MAX_KNOTS` | ثابت |
| `إل_إم_فيت_موديلس_سبلين_موديل_نكنوتس_MAX_ERR` | `lmfit.models.SplineModel.NKNOTS_MAX_ERR` | ثابت |
| `إل_إم_فيت_موديلس_سبلين_موديل_نكنوتس_نداري_ERR` | `lmfit.models.SplineModel.NKNOTS_NDARRY_ERR` | ثابت |
| `إل_إم_فيت_موديلس_كثير_حدود_موديل_MAX_ديجري` | `lmfit.models.PolynomialModel.MAX_DEGREE` | ثابت |
| `إل_إم_فيت_موديلس_كثير_حدود_موديل_ديجري_ERR` | `lmfit.models.PolynomialModel.DEGREE_ERR` | ثابت |
| `إل_إم_فيت_موديلس_كومون_GUESS_DOC` | `lmfit.models.COMMON_GUESS_DOC` | ثابت |
| `إل_إم_فيت_موديلس_كومون_INIT_DOC` | `lmfit.models.COMMON_INIT_DOC` | ثابت |
| `إل_إم_فيت_مينيميزير_HAS_EMCEE` | `lmfit.minimizer.HAS_EMCEE` | ثابت |
| `إل_إم_فيت_مينيميزير_HAS_بانداس` | `lmfit.minimizer.HAS_PANDAS` | ثابت |
| `إل_إم_فيت_مينيميزير_HAS_نومديفتولس` | `lmfit.minimizer.HAS_NUMDIFFTOOLS` | ثابت |
