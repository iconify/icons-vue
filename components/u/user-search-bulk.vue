<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/z09_jkr6y.css';
import '../../css/r/roeckn8rd.css';
import '../../css/g/g4f7pz42g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="z09_jkr6y"/><path class="roeckn8rd"/><path class="g4f7pz42g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-search-bulk" /></template>
