<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/adm5quhcn.css';
import '../../css/x/xmncanb-m.css';
import '../../css/c/c_qic1b0e.css';
import '../../css/k/khuueqoit.css';
import '../../css/r/rytnqh4-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="adm5quhcn"/><path class="xmncanb-m"/><path class="c_qic1b0e"/><path class="khuueqoit"/><path class="rytnqh4-o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:cube-ai" /></template>
