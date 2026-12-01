<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y60yhthzb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y60yhthzb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:chart-donut-3-filled" /></template>
