<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/plb531jgb.css';
import '../../css/t/t--419wbt.css';
import '../../css/u/u70anxb1u.css';
import '../../css/d/dd4jqlbvr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="plb531jgb"/><path class="t--419wbt"/><path class="u70anxb1u"/><path class="dd4jqlbvr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-status-twotone" /></template>
