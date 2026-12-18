<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vlfp2swos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vlfp2swos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-bar-down" /></template>
