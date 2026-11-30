<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w3gdl8bru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w3gdl8bru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:warp-logo-filled" /></template>
