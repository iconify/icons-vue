<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mk8vndbev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mk8vndbev"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:d3-logo-filled" /></template>
