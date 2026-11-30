<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wy30_ptbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wy30_ptbi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gradle-logo" /></template>
