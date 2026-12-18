<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g9m8vrtby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g9m8vrtby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hexagon" /></template>
