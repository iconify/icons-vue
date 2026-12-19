<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e7zxtkycc.css';
import '../../css/r/rykw-9xrb.css';
import '../../css/s/s4f_cbbky.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e7zxtkycc"/><path class="rykw-9xrb"/><path class="s4f_cbbky"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:filter-edit-outline" /></template>
