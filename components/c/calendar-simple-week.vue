<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dii5ujixt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dii5ujixt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-simple-week" /></template>
