<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w9g4i_r5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w9g4i_r5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mouse-dot-corner-right" /></template>
