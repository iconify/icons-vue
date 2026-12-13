<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e-dh55b4a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e-dh55b4a primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:netflix-duotone" /></template>
