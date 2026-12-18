<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yaw96pkok.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yaw96pkok"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:inkwell" /></template>
