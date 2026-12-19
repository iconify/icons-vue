<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fyp23ijqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fyp23ijqg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-arrow-down" /></template>
