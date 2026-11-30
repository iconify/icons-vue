<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m0m5gstyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m0m5gstyl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:electron-logo" /></template>
