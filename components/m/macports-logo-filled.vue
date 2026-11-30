<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gtz07l72y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gtz07l72y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:macports-logo-filled" /></template>
