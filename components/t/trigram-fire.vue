<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pu6vh9brx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pu6vh9brx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:trigram-fire" /></template>
