<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e6n274bxf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e6n274bxf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:typescript-logo-filled" /></template>
