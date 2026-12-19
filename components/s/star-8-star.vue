<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mrqo1e4cf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mrqo1e4cf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-8-star" /></template>
