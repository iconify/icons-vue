<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nbelesbbi.css';
import '../../css/a/ap9jvhbgy.css';
import '../../css/x/xcbmac9yd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nbelesbbi"/><path class="ap9jvhbgy"/><path class="xcbmac9yd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:heart-add" /></template>
