<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xt1-ktbuu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xt1-ktbuu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sourcehut-logo" /></template>
