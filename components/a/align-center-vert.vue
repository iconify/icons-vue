<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iul38mbcp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iul38mbcp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-center-vert" /></template>
