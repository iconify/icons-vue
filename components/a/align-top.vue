<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zmbk_8d3l.css';
import '../../css/x/xzu7r314a.css';
import '../../css/x/xcoxr1bib.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zmbk_8d3l"/><path class="xzu7r314a"/><path class="xcoxr1bib"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:align-top" /></template>
