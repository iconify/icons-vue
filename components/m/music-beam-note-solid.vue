<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ka027hb4j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ka027hb4j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:music-beam-note-solid" /></template>
