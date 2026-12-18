<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wulo37bef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wulo37bef"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-edit-swoosh-solid" /></template>
