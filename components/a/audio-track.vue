<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s_zwijhoh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s_zwijhoh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:audio-track" /></template>
