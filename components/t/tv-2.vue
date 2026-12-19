<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vx614jb3g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vx614jb3g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tv-2" /></template>
