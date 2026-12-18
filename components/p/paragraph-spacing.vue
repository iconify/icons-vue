<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hrj-_jxvv.css';
import '../../css/p/pga01nzer.css';
import '../../css/u/uy5h9v1dx.css';
import '../../css/o/o_tljfouu.css';
import '../../css/s/sm007vb_d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hrj-_jxvv"/><path class="pga01nzer"/><path class="uy5h9v1dx"/><path class="o_tljfouu"/><path class="sm007vb_d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:paragraph-spacing" /></template>
