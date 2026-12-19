<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gz1nflbrr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gz1nflbrr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dashboard-2" /></template>
