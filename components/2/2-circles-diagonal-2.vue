<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cdxf_p5wx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cdxf_p5wx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-circles-diagonal-2" /></template>
