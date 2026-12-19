<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yh1d3cbti.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yh1d3cbti"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-open-quote" /></template>
