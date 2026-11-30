<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dahgawr4d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dahgawr4d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:andela-logo-filled" /></template>
