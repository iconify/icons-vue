<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/s/s63ipxbgh.css';
import '../../css/y/yajfr6bdi.css';
import '../../css/r/r41o6_bmd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="s63ipxbgh"/><path class="yajfr6bdi"/><path class="r41o6_bmd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:accessibility" /></template>
