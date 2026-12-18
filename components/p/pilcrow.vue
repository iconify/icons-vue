<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/swdhm088x.css';
import '../../css/s/s36s730xf.css';
import '../../css/c/c8qz4oc-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="swdhm088x"/><path class="s36s730xf"/><path class="c8qz4oc-t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:pilcrow" /></template>
