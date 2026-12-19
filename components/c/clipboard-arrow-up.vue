<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tyr9odbbh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tyr9odbbh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clipboard-arrow-up" /></template>
