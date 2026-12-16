<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/znw85yglz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="znw85yglz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:lunar-node-solid" /></template>
