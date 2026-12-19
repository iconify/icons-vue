<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxuoq2znr.css';
import '../../css/w/wr5op1b0a.css';
import '../../css/e/e1725xbag.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hxuoq2znr"/><path class="wr5op1b0a"/><path class="e1725xbag"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:text-italic" /></template>
