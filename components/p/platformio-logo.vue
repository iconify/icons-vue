<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rp9ctjb9r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rp9ctjb9r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:platformio-logo" /></template>
