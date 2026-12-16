<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/r/r7o0iibvn.css';
import '../../css/x/xh2knkjiw.css';
import '../../css/x/xy2nh8bhq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="r7o0iibvn wm-shadow"/><path class="wm-shadow xh2knkjiw"/><path class="xy2nh8bhq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:bitcoin" /></template>
