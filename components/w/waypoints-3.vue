<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nz25e3biv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nz25e3biv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:waypoints-3" /></template>
