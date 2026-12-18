<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sp224abvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sp224abvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:treble-clef" /></template>
