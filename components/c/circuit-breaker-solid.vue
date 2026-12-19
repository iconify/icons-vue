<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e5c23_8pi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e5c23_8pi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:circuit-breaker-solid" /></template>
