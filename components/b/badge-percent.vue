<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/y/ycc6adqyh.css';
import '../../css/s/siuuzia-n.css';
import '../../css/j/jzmp5df2a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ycc6adqyh"/><path class="siuuzia-n"/><path class="jzmp5df2a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:badge-percent" /></template>
