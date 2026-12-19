<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ag448szuj.css';
import '../../css/y/yzbsfw6-n.css';
import '../../css/r/rik_3dbyz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ag448szuj"/><path class="yzbsfw6-n"/><path class="rik_3dbyz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:key-outline" /></template>
