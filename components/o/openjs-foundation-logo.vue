<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qpx7hwblc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qpx7hwblc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openjs-foundation-logo" /></template>
