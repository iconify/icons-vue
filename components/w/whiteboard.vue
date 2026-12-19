<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yhn0rkb4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yhn0rkb4h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:whiteboard" /></template>
