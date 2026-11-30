<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uggk25bei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uggk25bei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:diamond" /></template>
