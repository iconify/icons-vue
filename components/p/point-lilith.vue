<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mb73urgnk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mb73urgnk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:point-lilith" /></template>
