<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xwdqa2ffs.css';
import '../../css/t/tn70hje1g.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/b/bo8yq1pne.css';
import '../../css/e/ewxm_jbng.css';
import '../../css/f/fpradxb4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xwdqa2ffs"/><path class="tn70hje1g"/><g class="n52mgrb1s"><path class="bo8yq1pne"/><path class="ewxm_jbng"/></g><path class="fpradxb4i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shuffle-twotone" /></template>
