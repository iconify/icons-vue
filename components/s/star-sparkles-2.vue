<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w4zpyjbwl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w4zpyjbwl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-sparkles-2" /></template>
