<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fww30ob0b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fww30ob0b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-aries" /></template>
