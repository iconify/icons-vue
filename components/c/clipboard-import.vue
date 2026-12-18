<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxxtk056v.css';
import '../../css/z/zkkmjm0ev.css';
import '../../css/y/y0btbbciq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hxxtk056v"/><path class="zkkmjm0ev"/><path class="y0btbbciq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:clipboard-import" /></template>
