<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/flx4ohb_i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="flx4ohb_i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:d3-logo" /></template>
