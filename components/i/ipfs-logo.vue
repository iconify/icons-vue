<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/np5oo6bvi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="np5oo6bvi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ipfs-logo" /></template>
