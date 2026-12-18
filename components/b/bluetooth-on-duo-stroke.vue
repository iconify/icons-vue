<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jxxussbdq.css';
import '../../css/m/m-ju5__ft.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jxxussbdq"/><path class="m-ju5__ft"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bluetooth-on-duo-stroke" /></template>
