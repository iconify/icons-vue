<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yacttq6vz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yacttq6vz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:trigram-lake" /></template>
