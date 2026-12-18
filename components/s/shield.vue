<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y1ut8hiii.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y1ut8hiii"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:shield" /></template>
