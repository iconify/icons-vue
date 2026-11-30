<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cyg6gtbls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cyg6gtbls"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wgpu-logo-filled" /></template>
