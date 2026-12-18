<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vqxp28b3z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vqxp28b3z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:mic-on" /></template>
