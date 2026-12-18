<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/oxf02o85z.css';
import '../../css/t/t1b0mcevi.css';
import '../../css/p/pm1ax2bjn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oxf02o85z"/><path class="t1b0mcevi"/><path class="pm1ax2bjn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:close-circle" /></template>
