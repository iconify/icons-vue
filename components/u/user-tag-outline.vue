<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/eo1caabyd.css';
import '../../css/s/sjtkm0bla.css';
import '../../css/v/vcxdrjsgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="eo1caabyd"/><path class="sjtkm0bla"/><path class="vcxdrjsgc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-tag-outline" /></template>
