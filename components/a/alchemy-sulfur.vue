<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gv998hbll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gv998hbll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:alchemy-sulfur" /></template>
