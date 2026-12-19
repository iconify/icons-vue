<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x2k1fdbyx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x2k1fdbyx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-audio" /></template>
