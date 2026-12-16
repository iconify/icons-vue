<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mjhx_yb_c.css';
import '../../css/a/a06t6bcqt.css';
import '../../css/g/g_pn4-6ho.css';
import '../../css/g/g5elwd1ah.css';
import '../../css/t/t5tsr7bxz.css';
import '../../css/g/gb12accwj.css';
import '../../css/x/xyiekiy5a.css';
import '../../css/s/ski2ib2yt.css';
import '../../css/g/g_21etk3v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="mjhx_yb_c"/><path class="a06t6bcqt"/><path class="g_pn4-6ho"/><path class="g5elwd1ah"/><path class="t5tsr7bxz"/><path class="gb12accwj"/><path class="xyiekiy5a"/><path class="ski2ib2yt"/><path class="g_21etk3v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="gcp:threat-intelligence" /></template>
