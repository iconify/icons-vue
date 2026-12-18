<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-_z7y6rb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-_z7y6rb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-pie-user" /></template>
