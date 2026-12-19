<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ehko6zlkw.css';
import '../../css/y/yv2hw1b-i.css';
import '../../css/s/syvq9ibwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ehko6zlkw"/><path class="yv2hw1b-i"/><path class="syvq9ibwu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:star-slash-bold" /></template>
