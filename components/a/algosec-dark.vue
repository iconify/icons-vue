<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iv1_l_a8p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="iv1_l_a8p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:algosec-dark" /></template>
