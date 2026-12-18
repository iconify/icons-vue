<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/meys4t5_i.css';
import '../../css/l/le5x9_efg.css';
import '../../css/x/xjcrc87ow.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="meys4t5_i"/><path class="le5x9_efg"/><path class="xjcrc87ow"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:file-video" /></template>
