<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cdpf40b0c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cdpf40b0c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:livekit-logo-filled" /></template>
