<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cg_j_mb8s.css';
import '../../css/j/j42hk6c0u.css';
import '../../css/k/kpbn9-vxt.css';
import '../../css/o/oboa994cp.css';
import '../../css/n/n8zrb-iun.css';
import '../../css/l/ld8_akb0h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cg_j_mb8s"/><path class="j42hk6c0u"/><path class="kpbn9-vxt"/><path class="oboa994cp"/><path class="n8zrb-iun"/><path class="ld8_akb0h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:calendar-remove" /></template>
