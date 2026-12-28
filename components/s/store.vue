<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wa-1vbbae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wa-1vbbae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:store" /></template>
