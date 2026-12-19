<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_o-wm3wc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_o-wm3wc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rotate-horiz-ccw" /></template>
