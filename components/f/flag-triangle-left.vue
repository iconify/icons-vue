<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i5ka12e3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i5ka12e3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flag-triangle-left" /></template>
