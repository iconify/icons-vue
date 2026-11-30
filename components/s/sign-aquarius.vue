<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/orpds5miz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="orpds5miz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-aquarius" /></template>
