<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w159-wbsl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w159-wbsl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:video-link" /></template>
