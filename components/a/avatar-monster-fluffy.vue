<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/iyb5aabnf.css';
import '../../css/d/d3q715bqr.css';
import '../../css/b/bmn6hlbkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="iyb5aabnf"/><path class="d3q715bqr wm-a"/><path class="bmn6hlbkz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:avatar-monster-fluffy" /></template>
