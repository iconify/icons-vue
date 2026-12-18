<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/enkhqobha.css';
import '../../css/m/mzxol-ozf.css';
import '../../css/l/lkk_5tb-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="enkhqobha"/><path class="mzxol-ozf"/><path class="lkk_5tb-m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:table" /></template>
