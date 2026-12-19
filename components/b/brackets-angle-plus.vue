<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s8kp4hb9f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s8kp4hb9f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-angle-plus" /></template>
