<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i_4mxjihf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i_4mxjihf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receive-square-2-bold" /></template>
