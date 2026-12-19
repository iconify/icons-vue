<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wm633_z8b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm633_z8b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hand-swipe-right" /></template>
