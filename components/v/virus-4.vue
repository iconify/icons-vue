<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fpfbf1ozn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fpfbf1ozn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:virus-4" /></template>
