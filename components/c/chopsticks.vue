<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aueunob4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aueunob4i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chopsticks" /></template>
