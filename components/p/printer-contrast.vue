<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bd8rbm5_g.css';
import '../../css/b/bqks6_cii.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bd8rbm5_g"/><path class="bqks6_cii"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:printer-contrast" /></template>
