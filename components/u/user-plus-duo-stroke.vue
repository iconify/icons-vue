<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n4noo8bcv.css';
import '../../css/w/wa64k_bga.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n4noo8bcv"/><path class="wa64k_bga"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-plus-duo-stroke" /></template>
