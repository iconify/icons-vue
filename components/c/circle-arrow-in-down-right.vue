<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/me8s-7v1w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="me8s-7v1w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-in-down-right" /></template>
