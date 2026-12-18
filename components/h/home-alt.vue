<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mun2a1scg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mun2a1scg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-alt" /></template>
