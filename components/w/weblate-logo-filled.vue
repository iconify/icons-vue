<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tp_j6erhb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tp_j6erhb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:weblate-logo-filled" /></template>
