<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wne8336rl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wne8336rl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:carets-from-axis-dashed-vertical" /></template>
