<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/snjlzhces.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="snjlzhces"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:waypoints" /></template>
