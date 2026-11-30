<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vqoi4pbcw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vqoi4pbcw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:kuma-logo" /></template>
