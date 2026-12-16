<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrey3-8ty.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vrey3-8ty"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:map-pin-house-solid" /></template>
