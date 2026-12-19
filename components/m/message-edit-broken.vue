<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p1dxnpbmk.css';
import '../../css/i/i-z8p5bcr.css';
import '../../css/r/rpb8_6bzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p1dxnpbmk"/><path class="i-z8p5bcr"/><path class="rpb8_6bzw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-edit-broken" /></template>
