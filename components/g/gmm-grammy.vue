<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/in-e4h-er.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":458,"height":218};
const content = `<path class="in-e4h-er"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:gmm-grammy" /></template>
