<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/ht6mngbrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ht6mngbrn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:planet-neptune" /></template>
