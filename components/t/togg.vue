<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/k/kvj9ics9c.css';
import '../../css/w/wv6syfbxz.css';
import '../../css/m/mpnb1lbmh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":165,"height":40};
const content = `<g class="ft5dv1b6b"><path class="kvj9ics9c"/><path class="wv6syfbxz"/><path class="mpnb1lbmh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:togg" /></template>
