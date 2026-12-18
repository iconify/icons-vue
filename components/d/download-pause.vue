<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uoi7w6vhp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uoi7w6vhp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:download-pause" /></template>
