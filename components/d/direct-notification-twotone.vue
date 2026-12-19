<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i04rsq5nr.css';
import '../../css/p/plb531jgb.css';
import '../../css/d/dd4jqlbvr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i04rsq5nr"/><path class="plb531jgb"/><path class="dd4jqlbvr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-notification-twotone" /></template>
