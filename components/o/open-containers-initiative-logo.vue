<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q8n---52w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q8n---52w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:open-containers-initiative-logo" /></template>
