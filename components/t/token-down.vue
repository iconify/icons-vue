<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g-eyrzvrd.css';
import '../../css/n/nyuufxbnp.css';
import '../../css/f/fo8libcom.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g-eyrzvrd"/><path class="nyuufxbnp"/><path class="fo8libcom"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:token-down" /></template>
