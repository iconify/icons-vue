<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/v/vi-kdd8ro.css';
import '../../css/l/l93ebj7ob.css';
import '../../css/w/wb3c7x6fa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="vi-kdd8ro wm-k"/><path class="l93ebj7ob wm-a"/><path class="wb3c7x6fa wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:rotate-ccw" /></template>
