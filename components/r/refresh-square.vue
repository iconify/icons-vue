<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jicth_b3m.css';
import '../../css/e/eutnf5xsx.css';
import '../../css/g/ggrystbjk.css';
import '../../css/f/fowo-6w1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jicth_b3m"/><path class="eutnf5xsx"/><path class="ggrystbjk"/><path class="fowo-6w1j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:refresh-square" /></template>
