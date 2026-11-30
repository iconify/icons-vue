<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mtvjfji3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mtvjfji3i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vscodium-logo-filled" /></template>
