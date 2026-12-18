<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/snzj9z7kz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="snzj9z7kz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:escalator" /></template>
