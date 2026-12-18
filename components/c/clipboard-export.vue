<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k5t4u-boh.css';
import '../../css/e/eb1vgebrr.css';
import '../../css/y/y0btbbciq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k5t4u-boh"/><path class="eb1vgebrr"/><path class="y0btbbciq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:clipboard-export" /></template>
