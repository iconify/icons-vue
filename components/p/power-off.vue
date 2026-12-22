<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/z/zxw7o5bvh.css';
import '../../css/i/ig-9luy6i.css';
import '../../css/q/qk-h9mbfh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="zxw7o5bvh"/><path class="ig-9luy6i"/><path class="qk-h9mbfh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:power-off" /></template>
