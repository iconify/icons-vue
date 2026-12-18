<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pblb92rhk.css';
import '../../css/u/ubqsawvge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pblb92rhk"/><path class="ubqsawvge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:keyboard-wireless-duo-stroke" /></template>
