<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w3_gw7b_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w3_gw7b_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:decimal-decrease-solid" /></template>
