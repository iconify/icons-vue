<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dk949rbjw.css';
import '../../css/e/edjo-zvpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dk949rbjw"/><path class="edjo-zvpd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:camera-duo-solid" /></template>
