<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sb8imz8rs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sb8imz8rs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:chevrons-from-axis-dashed-horizontal" /></template>
