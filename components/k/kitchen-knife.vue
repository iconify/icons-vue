<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/recbemb3t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="recbemb3t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:kitchen-knife" /></template>
