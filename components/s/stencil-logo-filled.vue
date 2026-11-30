<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e_3s0sb3z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e_3s0sb3z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:stencil-logo-filled" /></template>
