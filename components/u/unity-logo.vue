<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mt1yfc-0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mt1yfc-0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:unity-logo" /></template>
