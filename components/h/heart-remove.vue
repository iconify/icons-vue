<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nsllv48lk.css';
import '../../css/m/mc5hajjvc.css';
import '../../css/h/hhfolg36z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nsllv48lk"/><path class="mc5hajjvc"/><path class="hhfolg36z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:heart-remove" /></template>
