<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n3k547_xt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n3k547_xt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hexlet-logo" /></template>
