<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lo6o1u9ru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lo6o1u9ru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:trapezoid" /></template>
