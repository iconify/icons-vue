<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eu_snzblq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eu_snzblq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:navigation-vert" /></template>
