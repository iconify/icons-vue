<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/q/q-29elbhe.css';
import '../../css/z/zuk9fr36c.css';
import '../../css/e/eer90nb-s.css';
import '../../css/f/fufcgfblt.css';
import '../../css/f/fq76m7epm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="q-29elbhe wm-shadow"/><path class="wm-shadow zuk9fr36c"/><path class="eer90nb-s"/><path class="fufcgfblt"/><path class="fq76m7epm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:chart-donut" /></template>
