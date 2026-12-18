<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5b2pm0an.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p5b2pm0an"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:flag-solid" /></template>
