<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o1d4x5bfu.css';
import '../../css/t/tb_k7aqfg.css';
import '../../css/t/thdvuq_bc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path pathLength="100" class="o1d4x5bfu"/><path class="tb_k7aqfg"/><path class="thdvuq_bc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:database-broken" /></template>
