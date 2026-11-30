<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pv94g48di.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pv94g48di"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:portswigger-logo-filled" /></template>
