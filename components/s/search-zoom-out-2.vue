<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hrgjjjcsx.css';
import '../../css/s/sch-0lb-w.css';
import '../../css/g/gj5j6cbpo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hrgjjjcsx"/><path class="sch-0lb-w"/><path class="gj5j6cbpo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:search-zoom-out-2" /></template>
