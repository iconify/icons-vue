<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/roy9y0qct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="roy9y0qct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-rhombus" /></template>
