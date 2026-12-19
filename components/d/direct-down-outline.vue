<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h7jo7sbaq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h7jo7sbaq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-down-outline" /></template>
