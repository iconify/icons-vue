<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yoz90_bob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yoz90_bob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:planet-pluto" /></template>
