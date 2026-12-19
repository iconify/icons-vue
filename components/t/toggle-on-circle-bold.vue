<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u9-l5irdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u9-l5irdf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:toggle-on-circle-bold" /></template>
