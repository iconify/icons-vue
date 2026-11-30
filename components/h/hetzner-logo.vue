<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lg5657--d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lg5657--d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hetzner-logo" /></template>
