<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dnmolbcoo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dnmolbcoo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:heart-minus" /></template>
