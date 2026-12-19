<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/awqo4viqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="awqo4viqj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:camera-time" /></template>
