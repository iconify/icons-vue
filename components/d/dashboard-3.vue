<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/di62xn8mh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="di62xn8mh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dashboard-3" /></template>
