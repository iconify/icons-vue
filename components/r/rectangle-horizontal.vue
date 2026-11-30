<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ffg-0yn9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ffg-0yn9a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rectangle-horizontal" /></template>
