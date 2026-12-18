<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mtwh9t4ll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mtwh9t4ll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:infinity" /></template>
