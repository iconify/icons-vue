<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1qe07b5v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n1qe07b5v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:point-north-node" /></template>
