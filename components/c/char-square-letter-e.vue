<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2_0yu6qp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f2_0yu6qp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-e" /></template>
