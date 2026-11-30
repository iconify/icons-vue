<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dy2pmvb6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dy2pmvb6a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:devto-logo-filled" /></template>
