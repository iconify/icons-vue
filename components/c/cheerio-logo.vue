<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqjbo2mcc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wqjbo2mcc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cheerio-logo" /></template>
