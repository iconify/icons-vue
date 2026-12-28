<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/j/j6nfb4bmx.css';
import '../../css/m/mqcgobmpb.css';
import '../../css/b/bwcyzdb2t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<g class="d2kvgvbvc"><path class="j6nfb4bmx"/><path class="mqcgobmpb"/><path class="bwcyzdb2t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ci-1x1" /></template>
