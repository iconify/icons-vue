<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vv6bxvbmx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vv6bxvbmx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ice-axe" /></template>
