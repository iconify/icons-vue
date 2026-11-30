<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b4_7g7bku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b4_7g7bku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:biome-logo-filled" /></template>
