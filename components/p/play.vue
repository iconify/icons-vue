<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ndnb5354d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ndnb5354d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:play" /></template>
