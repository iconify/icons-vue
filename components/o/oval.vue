<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pos9w1c9m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pos9w1c9m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:oval" /></template>
