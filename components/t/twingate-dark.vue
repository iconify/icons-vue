<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ibv4iro3w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":12,"height":20};
const content = `<path clip-rule="evenodd" class="ibv4iro3w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:twingate-dark" /></template>
