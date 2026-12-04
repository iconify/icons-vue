<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lxktvfb8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lxktvfb8x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:orca-slicer" /></template>
