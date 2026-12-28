<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fplg8fkuz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fplg8fkuz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:ice-skate" /></template>
