<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/harkh5dbg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="harkh5dbg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:microphone-settings" /></template>
