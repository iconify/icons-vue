<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i8uhqrbsm.css';
import '../../css/g/ggvefzh4f.css';
import '../../css/e/e2ljskbcq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i8uhqrbsm"/><path class="ggvefzh4f"/><path class="e2ljskbcq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:arrow-down-right-circle" /></template>
