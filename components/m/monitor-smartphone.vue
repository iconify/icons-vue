<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xp73k1bjo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xp73k1bjo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:monitor-smartphone" /></template>
