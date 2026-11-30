<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d9takxbfi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d9takxbfi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cesium-logo-filled" /></template>
