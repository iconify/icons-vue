<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dsgiclbbz.css';
import '../../css/o/od9ozxo2q.css';
import '../../css/c/c0gypbb3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dsgiclbbz"/><path class="od9ozxo2q"/><path class="c0gypbb3b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-text" /></template>
