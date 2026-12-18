<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/trhj08bxu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="trhj08bxu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:download-check" /></template>
