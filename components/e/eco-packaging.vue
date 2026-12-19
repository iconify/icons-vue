<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nw_nsmbsy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nw_nsmbsy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:eco-packaging" /></template>
