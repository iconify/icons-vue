<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/j74xz2bhl.css';
import '../../css/v/v95kumk1w.css';
import '../../css/i/ifhg5qbpq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="j74xz2bhl"/><path class="v95kumk1w"/><path class="ifhg5qbpq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:eraser-bold" /></template>
