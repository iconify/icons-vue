<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u_kijoazh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u_kijoazh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gear-2" /></template>
