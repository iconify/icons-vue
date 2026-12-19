<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5aqhabcm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p5aqhabcm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-border-all" /></template>
