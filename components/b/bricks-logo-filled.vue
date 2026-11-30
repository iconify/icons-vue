<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ymh2czk6o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ymh2czk6o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bricks-logo-filled" /></template>
