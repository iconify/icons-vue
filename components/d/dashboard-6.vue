<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/futh3r-ac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="futh3r-ac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dashboard-6" /></template>
