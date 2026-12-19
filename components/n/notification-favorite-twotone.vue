<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/plb531jgb.css';
import '../../css/d/dd4jqlbvr.css';
import '../../css/g/giynaibux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="plb531jgb"/><path class="dd4jqlbvr"/><path class="giynaibux"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-favorite-twotone" /></template>
