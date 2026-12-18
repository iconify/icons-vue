<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/es2wxm_kd.css';
import '../../css/e/e7vdw55sl.css';
import '../../css/i/iccwyqbam.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="es2wxm_kd"/><path class="e7vdw55sl"/><path class="iccwyqbam"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:receipt-minus" /></template>
