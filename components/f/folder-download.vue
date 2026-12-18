<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/immijxb7d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="immijxb7d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:folder-download" /></template>
