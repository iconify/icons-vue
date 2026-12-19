<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yyd5pxe0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yyd5pxe0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-js" /></template>
