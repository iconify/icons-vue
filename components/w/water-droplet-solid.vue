<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h0_c9ib6q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="h0_c9ib6q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:water-droplet-solid" /></template>
