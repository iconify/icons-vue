<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yr89zub2p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yr89zub2p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:webpack-logo-filled" /></template>
