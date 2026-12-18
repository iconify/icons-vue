<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e0x09pyhz.css';
import '../../css/t/ttv1qwbjn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e0x09pyhz"/><path class="ttv1qwbjn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:paint-brush-solid" /></template>
